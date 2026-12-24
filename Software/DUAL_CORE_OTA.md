# 云端测控扩展与多通道防变砖双核 OTA 架构规范

本文档定义 `ESP32-S3`（网络业务面）与 `STM32F103ZET6`（实时控制面）在云端遥测补传、Modbus TCP 兼容及双核协同防变砖 OTA 升级中的系统设计规范。

## 1. 云端测控、Modbus TCP 与断网缓存补传

### 1.1 多协议云端与本地接入
- **ThingsBoard Cloud（已实装于基线）**：通过 `mqtts://mqtt.thingsboard.cloud:8883`（TLS）上报 `v1/devices/me/telemetry` 遥测，并响应 `v1/devices/me/rpc/request/+` 实现远程继电器、脉冲、DAC 与配置控制（详见 [`NETWORK.md`](NETWORK.md)）。
- **Modbus TCP 兼容**：ESP32-S3 监听标准 TCP `502` 端口，解析 MBAP 头与 PDU（`0x03 / 0x06 / 0x10`），直接复用 `Software/MODBUS.md` 定义的统一寄存器映射：读操作直接命中本地互斥保护的 `s_telemetry` 缓存快照，写操作转化为带 `request_id` 的板间 `COMMAND` 帧并等待 `COMMAND_ACK` 后返回标准 Modbus TCP 响应。

### 1.2 断网环形缓存与断点补传
- 当 WiFi 或 MQTT Broker 断开时，ESP32-S3 将带时间戳（SNTP / 单调相对时标）的关键遥测与报警事件按固定记录长度写入片内 PSRAM / NVS 环形缓冲区（满时按 FIFO 覆盖最旧普通遥测，优先保留故障/报警事件）。
- 网络重连成功后，后台补传任务按限速批次（防止突发流量冲垮 Broker 或阻塞实时指令）顺序补发历史记录至 `v1/devices/me/telemetry`（携带 `ts` 字段），同步推进读指针完成持久化确认。

## 2. 双核防变砖 OTA 协同架构

```mermaid
sequenceDiagram
    participant Cloud as ThingsBoard / OTA Server
    participant ESP as ESP32-S3 (ota_0 / ota_1)
    participant BL as STM32 Bootloader
    participant App as STM32 App (Slot A / Staging)

    Cloud->>ESP: 下发双核升级清单 (manifest + SHA-256)
    alt 升级 ESP32-S3 自身固件
        ESP->>ESP: 写入非活动分区 (ota_1) + SHA-256 校验
        ESP->>ESP: esp_ota_set_boot_partition() 重启
        ESP->>ESP: 启动自检通过 -> esp_ota_mark_app_valid_cancel_rollback()
    end
    alt 升级 STM32 实时固件
        ESP->>ESP: 下载并校验 STM32 .bin 到片内缓存/分区
        ESP->>App: 发送 ENTER_BOOTLOADER 命令 (带 ACK)
        App->>BL: 置位升级标志并软复位进入 Bootloader
        ESP->>BL: 类 ISO-TP 多帧分包下发 (UART / CAN)
        BL->>BL: 写入 Staging / App 区 + CRC32 / SHA-256 校验
        BL->>BL: 写入 BootMeta (pending + boot_attempts=3) 并跳转 App
        App->>BL: 新固件完成外设与看门狗自检后清除 pending 确认生效
        Note over BL,App: 若连续 3 次启动失败/看门狗复位，Bootloader 自动回滚上一稳定镜像
    end
```

## 3. STM32F103ZET6（512 KB Flash）分区表规划

| 分区名称 | 起始地址 | 大小 | 页数（2 KB/页） | 职责说明 |
| :--- | :---: | :---: | :---: | :--- |
| **Bootloader** | `0x08000000` | `32 KB` | 16 | 启动校验、类 ISO-TP 传输接收、SHA-256/CRC32 验签、状态机回滚 |
| **BootMeta** | `0x08008000` | `4 KB` | 2 | 双页 A/B 备份升级元数据（版本号、镜像长度、SHA-256、状态标志、剩余尝试次数） |
| **App Active** | `0x08009000` | `236 KB` | 118 | 当前运行的主应用固件（中断向量表重定位 `SCB->VTOR = 0x08009000`） |
| **App Staging / Backup** | `0x08044000` | `240 KB` | 120 | 下载暂存区 / 上一稳定版本回滚备份镜像 |

## 4. 类 ISO-TP 多帧分包协议（兼容 UART 与 CAN）

为统一支持板间高速 UART 与工业现场 CAN 总线（单帧 8 字节载荷限制）双通道升级，传输层参考 **ISO 15765-2 (ISO-TP)** 思想设计轻量化分包与流控机制：

- **帧类型**：
  - `SF`（单帧）：用于升级握手、查询 Bootloader 版本、校验结果与提交指令；
  - `FF`（首帧）：声明总固件字节数、块序号、目标通道与整包 `SHA-256` 摘要；
  - `CF`（连续帧）：携带递增 4-bit 序列号（`SN = 0..15` 循环）与切片载荷，每传输一个 Block（如 `2 KB` 对齐 STM32F103HD 单页 Flash）附带页级 `CRC32`；
  - `FC`（流控帧）：接收端每写完一页 Flash 后回复 `CTS / WAIT / ABORT` 与当前确认块号，支持断线后基于块号的**断点续传**与超时重传。

## 5. 完整性校验与防变砖启动自检回滚

1. **双重完整性校验**：每页写入阶段使用 `CRC32` 快速检错并支持单页重传；整包传输结束后由 Bootloader 计算全镜像 `SHA-256` 与清单摘要比对，不通过则拒绝切换。
2. **安全切换与试运行**：校验通过后，Bootloader 仅在 `BootMeta` 中写入 `STATE_PENDING_VERIFY` 及 `remaining_attempts = 3`，随后跳转新固件。
3. **自检确认与自动回滚**：
   - 新 App 启动后依次完成时钟初始化、FreeRTOS 调度、关键外设探活与至少 1 轮完整看门狗健康周期，再调用确认接口将 `BootMeta` 置为 `STATE_CONFIRMED`；
   - 若新固件触发 HardFault、死循环或 IWDG 复位导致未能确认，每次重启由 Bootloader 递减 `remaining_attempts`；归零后自动从备份区还原旧版本镜像并复位恢复服务，确保工业现场“远程升级不变砖”。
4. **ESP32-S3 双分区联动**：ESP32-S3 启用 ESP-IDF 原生 `CONFIG_BOOTLOADER_APP_ROLLBACK_ENABLE` 与 `ota_0 / ota_1` 双应用分区，待 WiFi 连接、MQTT 登录与 STM32 板间心跳全部恢复后再调用 `esp_ota_mark_app_valid_cancel_rollback()`，实现端到端双核防变砖闭环。
