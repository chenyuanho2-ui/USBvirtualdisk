# USB MSC SD Card Reader — 修改日志

## 项目概述
- **芯片**: STM32H750
- **功能**: USB Mass Storage Class (MSC) U 盘，底层介质为 SD 卡
- **代码位置**: 外部 QSPI Flash (W25Q64, 0x90000000, 8MB)
- **CubeMX 生成日期**: 2026

---

## 文件修改清单

### 1. Core/Src/main.c

| 位置 | 修改内容 | 原因 |
|------|---------|------|
| USER CODE BEGIN 1 | 新增 `SCB->VTOR = 0x90000000` | 确保中断向量表指向 QSPI Flash，防止 Bootloader 未设置时 VTOR 指向内部 Flash |
| MPU_Config() | Region 0: AXI SRAM (0x24000000, 512KB) 设为 Non-cacheable (TEX=1, C=0, B=0) | 解决 SDMMC/USB DMA 与 D-Cache 之间数据一致性导致的死机 |
| MPU_Config() | **新增 Region 1**: QSPI Flash (0x90000000, 8MB, W25Q64) 设为 Normal WBWA (TEX=0, C=1, B=1) | 默认背景区域将 0x90000000 映射为 Device 类型，代码执行极慢。覆盖为 Normal 可缓存内存 |
| USER CODE BEGIN 2 | SD 卡初始化 (`BSP_SD_Init`) 移到 `MX_USB_DEVICE_Init` **之前** | **关键修复**: USB MSC 的 `MSC_BOT_Init` 在 USB ISR 上下文中调用 `STORAGE_Init_FS`。若此时执行 `HAL_SD_Init`（依赖 `HAL_GetTick` 超时），USB ISR 优先级 0 屏蔽 TIM7 ISR 优先级 15，导致 `uwTick` 不递增 → 死锁 |
| USER CODE BEGIN 2 | 移除 LED 初始化时的常亮写入 | LED 控制权交给 while 循环的状态机 |
| USER CODE BEGIN PV | 新增 `extern uint8_t disk_accessed` | 读取来自 usbd_storage_if.c 的磁盘访问标志 |
| USER CODE BEGIN 3 | LED 状态机: `disk_accessed==0` → LED 灭; `disk_accessed==1` → 0.5Hz 闪烁 | 直观指示 PC 是否已打开盘符 |

### 2. FATFS/Target/fatfs_platform.c

| 位置 | 修改内容 | 原因 |
|------|---------|------|
| BSP_PlatformIsDetected() | 直接返回 `SD_PRESENT`，删除 GPIO 读取 | 硬件未连接 CD (Card Detect) 引脚，软件强制 SD 卡已插入 |

### 3. USB_DEVICE/App/usbd_storage_if.c

| 位置 | 修改内容 | 原因 |
|------|---------|------|
| USER CODE BEGIN INCLUDE | 新增 `#include "bsp_driver_sd.h"` | 调用 BSP SD 驱动函数 |
| USER CODE BEGIN PV | 新增 `sd_initialized`, `sd_info`, `disk_accessed` 静态变量 | 存储 SD 卡状态、容量信息、PC 访问标志 |
| STORAGE_Init_FS | **快速路径**: 若 `BSP_SD_GetCardState() == SD_TRANSFER_OK`，只刷新 CardInfo 并立即返回 | 避免在 USB ISR 上下文中重新初始化已就绪的 SD 卡（防止死锁，同 main.c 修复） |
| STORAGE_GetCapacity_FS | 返回 `sd_info.LogBlockNbr` / `sd_info.LogBlockSize` | 替换硬编码的假容量 |
| STORAGE_IsReady_FS | 检查 `sd_initialized` 且 `BSP_SD_GetCardState() == SD_TRANSFER_OK` | 真实反映 SD 卡状态 |
| STORAGE_Read_FS | `BSP_SD_ReadBlocks(buf, blk_addr, blk_len, 10000)` + 设置 `disk_accessed=1` | 接入 BSP 轮询读 |
| STORAGE_Write_FS | `BSP_SD_WriteBlocks(buf, blk_addr, blk_len, 10000)` + 设置 `disk_accessed=1` | 接入 BSP 轮询写 |
| STORAGE_IsWriteProtected_FS | 保留返回 `USBD_OK` | SD 卡写保护由卡本身物理开关处理 |

### 4. Core/Src/stm32h7xx_it.c

| 位置 | 修改内容 | 原因 |
|------|---------|------|
| HardFault_Handler → W1_HardFault_IRQn | 新增 LED 快闪 (GPIO 翻转 + 软件延时) | HardFault 发生时提供可视化指示 |
| OTG_FS_IRQHandler | **已清理**（曾加入 256 次中断计数 LED 翻转用于调试，已移除） | 调试用诊断代码 |

---

## 关键设计决策

### 1. SD 卡初始化必须在 USB 启动之前
```
正确顺序: MX_SDMMC1_SD_Init → MX_FATFS_Init → BSP_SD_Init → MX_USB_DEVICE_Init
错误顺序: MX_USB_DEVICE_Init → ... → BSP_SD_Init (曾在 USB ISR 中触发死锁)
```

### 2. MPU 双区域配置
- **AXI SRAM**: Non-cacheable → DMA 安全
- **QSPI Flash**: Normal WBWA → 代码执行性能
- 背景区域: PRIVILEGED_DEFAULT

### 3. 阻塞式 SD 读写（轮询模式）
- 使用 `HAL_SD_ReadBlocks/WriteBlocks` 轮询模式，不使用 DMA
- USB 使用 PCD 非 DMA 模式 (PIO)
- 无 DMA → 无 Cache 一致性问题（配合 AXI SRAM Non-cacheable 双重保险）

### 4. LED 状态机
| LED 状态 | 含义 |
|----------|------|
| 灭 | USB 枚举完成，PC 未访问磁盘 |
| 0.5Hz 闪烁 | PC 正在读写磁盘 |
| ~10Hz 快闪 | HardFault 异常 |

---

## 已知限制
- 无 SD 卡热插拔检测（硬件无 CD 引脚），移除/插入卡需复位设备
- SDMMC 时钟 12MHz (48MHz PLLQ / 4)，可优化至 24MHz 提高吞吐
- 不支持 USB High Speed，仅 Full Speed (12Mbps)
- FATFS 已挂载但 USB MSC 无需使用（PC 端处理文件系统）
