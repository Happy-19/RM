# STM32F103 FreeRTOS UART IDLE + DMA 不定长接收

基于 **STM32F103C8T6 + STM32CubeMX + Keil MDK-ARM + FreeRTOS** 的串口接收示例。

USART1 使用 **IDLE 中断 + DMA** 接收不定长数据，中断中只负责记录本次 DMA 接收长度并写入消息队列；解析任务从队列取出每个分片，在缓冲区中完成 **分包重组、粘包拆分、帧头同步、CRC16 校验和 float 解析**，最后通过串口打印变量。

## 主要功能

- USART1 + DMA 不定长接收（IDLE 行空闲中断）
- 中断到任务之间使用 FreeRTOS 消息队列传递数据
- 支持一帧分多次发送（分包）
- 支持一次发送多帧（粘包）
- `AA 55` 帧头搜索与错误后重新同步
- CRC16 校验
- 解析 `speed`、`position`、`current` 三个 `float` 变量
- 解析成功后通过串口打印 `S=...,P=...,C=...`
- LED 任务每 500 ms 翻转一次 PB0（PB0 为 GPIO 推挽输出）

## 硬件与开发环境

| 项目 | 配置 |
| --- | --- |
| MCU | STM32F103C8T6，LQFP48 |
| 系统时钟 | HSE 8 MHz，PLL ×9，SYSCLK 72 MHz |
| 串口 | USART1，PA9 = TX，PA10 = RX |
| 串口参数 | 115200，8 位数据，1 位停止位，无校验 |
| 接收 DMA | DMA1 Channel5，USART1_RX |
| 发送 DMA | DMA1 Channel4，USART1_TX |
| LED | PB0，GPIO 推挽输出，上电默认高电平，每 500 ms 翻转 |
| RTOS | FreeRTOS，CMSIS-RTOS V2 封装，heap_4，堆 8192 字节 |
| HAL 库 | STM32Cube FW_F1 V1.8.0 |
| 配置工具 | STM32CubeMX 6.19.0 |
| IDE / 编译器 | Keil MDK-ARM 5，ARMCC |
| 设备支持包 | Keil.STM32F1xx_DFP.2.2.0 |

## 通信协议

固定长度 **20 字节**，多字节数据均为小端序。

| 偏移 | 长度 | 字段 | 说明 |
| --- | --- | --- | --- |
| 0 | 1 | 帧头 1 | `0xAA` |
| 1 | 1 | 帧头 2 | `0x55` |
| 2 | 1 | 类型 | `0x01` |
| 3 | 1 | 数据长度 | `0x0C`，表示后面有 12 字节数据 |
| 4 | 4 | speed | float32，小端 |
| 8 | 4 | position | float32，小端 |
| 12 | 4 | current | float32，小端 |
| 16 | 2 | CRC16 | 小端；对字节 `0..15` 计算 |
| 18 | 2 | 帧尾 | `0x0D 0x0A`，不参与 CRC |

### CRC16 说明

工程使用 `Core/Src/CRC8_CRC16.c` 中的 CRC16 实现：

- 多项式 `0x1021` 的反向形式 `0x8408`
- 初值 `0xFFFF`
- 输入/输出反射
- 没有最终异或
- 校验时调用 `verify_CRC16_check_sum(parse_buf, 18)`：对前 16 字节计算 CRC，与第 16、17 字节比较

> 注意：它和常见的 **CRC-16/CCITT-FALSE**（非反射）结果不同。PC 端如果自己生成帧，必须使用与工程一致的 CRC 算法，CRC 在帧中按小端存放。

### 示例帧

速度 100.0、位置 90.0、电流 1.5：

```text
AA 55 01 0C 00 00 C8 42 00 00 B4 42 00 00 C0 3F D3 86 0D 0A
```

解析后：

```text
S=100.00,P=90.00,C=1.50
```

### PC 端发送注意事项

- 串口助手需使用 **HEX（十六进制）发送**
- **关闭“发送新行 / 自动追加回车换行”**：协议帧本身已经包含 `0D 0A` 帧尾，如果再自动追加一次，会变成 `... 0D 0A 0D 0A`
- 分多次发送测试时，同样不要让每一段自动加换行，否则 `0D 0A` 会插到帧中间
- 测试分包时，可以先把 20 字节分成任意两段发送，例如前 10 字节 + 后 10 字节

## 辅助文件

- `CRC.py`：PC 端成帧脚本，使用与固件一致的 CRC16 算法。直接运行：
  ```powershell
  python CRC.py
  ```
  按提示输入 `speed position current`，脚本会输出 CRC 和 20 字节 HEX 帧。
- `LED_period.png`：使用 Saleae 逻辑分析仪抓取的 PB0 波形截图，可以看到约 1 s 周期（代码每 500 ms 翻转一次）。

## 接收处理流程

1. `main()` 初始化 USART1 和 DMA，启动 `HAL_UART_Receive_DMA()`，并开启 USART1 的 IDLE 中断。
2. 收到一段数据后总线进入空闲，进入 `USART1_IRQHandler()`：
   - 清除 IDLE 标志
   - 停止本次 DMA
   - 用 `64 - DMA剩余计数` 得到本次接收长度
   - 把 `uart_msg` 通过 `xQueueSendFromISR()` 发送到 `uart_queue`
   - 重新启动 DMA 并再次使能 IDLE 中断
3. `StartTask03()` 从队列中取出分片，追加到 `parse_buf`：
   - 查找 `AA 55` 帧头，把帧头前的无效字节丢掉
   - 如果 `parse_len < 20`，直接退出本轮解析，保留半帧等待下一包
   - 收满 20 字节后校验前 18 字节中的 CRC
   - CRC 通过后解析 3 个 float，并移除已消费的 20 字节
   - CRC 失败则丢弃 2 字节帧头，重新寻找下一帧
4. 解析成功后更新全局变量 `new_speed`、`new_position`、`new_current` 并打印。
5. LED 任务独立运行，每 500 ms 翻转 PB0。

### 关于“分包时变量不更新”的关键点

解析前必须判断整帧是否到齐：

```c
if (parse_len < 20) {
    break;
}
```

帧尾 `0D 0A` 不参与 CRC，但它属于协议帧，解析时需要把它一起消费掉，因此这里等待的长度是 20，而不是 18。

如果缺少这个判断，分片到达时会提前对缓冲区里“残留的旧数据”做 CRC，可能误判为合法帧；随后 `parse_len - 20` 在 `parse_len < 20` 时下溢，`memmove()` 会以极大的长度越界，导致任务或 MCU 异常，后续再发完整帧也没有响应。

## 仓库内容分布

```text
.
├── Core/
│   ├── Inc/                         # 用户头文件与 HAL 配置
│   │   ├── main.h                   # uart_msg_t 定义、LED 引脚定义
│   │   ├── FreeRTOSConfig.h
│   │   ├── stm32f1xx_hal_conf.h
│   │   ├── stm32f1xx_it.h
│   │   └── CRC8_CRC16.h
│   └── Src/
│       ├── main.c                   # 外设初始化、任务创建、UART 解析任务
│       ├── stm32f1xx_it.c           # USART1 IDLE + DMA 中断处理
│       ├── freertos.c               # FreeRTOS 相关占位文件
│       ├── stm32f1xx_hal_msp.c
│       ├── stm32f1xx_hal_timebase_tim.c
│       ├── system_stm32f1xx.c
│       └── CRC8_CRC16.c             # CRC8 / CRC16 计算与校验
├── Drivers/
│   ├── CMSIS/                       # 工程使用的 CMSIS 头文件与 STM32F1 设备支持
│   └── STM32F1xx_HAL_Driver/        # STM32F1 HAL 驱动
├── Middlewares/
│   └── Third_Party/FreeRTOS/        # FreeRTOS 源码与移植层
├── MDK-ARM/
│   ├── LED.uvprojx                  # Keil 工程文件
│   ├── LED.uvoptx                   # Keil 工程选项
│   ├── startup_stm32f103xb.s        # 启动文件
│   ├── DebugConfig/                 # 调试配置
│   └── RTE/                         # Keil 运行时环境配置
├── CRC.py                           # PC 端 CRC16/成帧辅助脚本
├── LED.ioc                          # STM32CubeMX 工程配置
├── LED_period.png                   # PB0 LED 波形（Saleae 逻辑分析仪截图）
├── .mxproject                       # CubeMX 工程元数据
├── .gitignore                       # 忽略编译输出、用户界面文件和未使用的 CMSIS 组件
└── README.md
```

说明：

- GitHub 仓库只推送工程实际使用的 CMSIS `Include`、`Device` 和 HAL 驱动；未使用的 CMSIS DSP、NN、Lib 等组件通过 `.gitignore` 排除，本地仍保留这些文件。
- `MDK-ARM/LED/` 是 Keil 的编译输出目录，已被 `.gitignore` 忽略，不会提交 `axf`、`hex`、`map`、`o` 等生成文件。
- `.uvguix.*` 是 Keil 的用户界面布局文件，每个开发者不同，已忽略。
- `CRC.py` 和 `LED_period.png` 属于调试辅助文件，会随工程一起提交。

## 编译与运行

### Keil MDK-ARM

1. 安装 Keil MDK-ARM 5 和 STM32F1xx 设备支持包（工程使用 `Keil.STM32F1xx_DFP.2.2.0`）。
2. 打开 `MDK-ARM/LED.uvprojx`。
3. 选择目标 `LED`，编译工程。
4. 通过 ST-Link / SWD 下载到 STM32F103C8T6。
5. 连接 USB 转 TTL：
   - USB-TTL 的 TX 接 PA10（MCU RX）
   - USB-TTL 的 RX 接 PA9（MCU TX）
   - 共地 GND
6. 打开串口助手，设置为 `115200 8N1`，HEX 发送，关闭自动换行，发送上面的示例帧。
7. 正常应看到 `S=100.00,P=90.00,C=1.50`，同时 LED 继续闪烁。

### STM32CubeMX（可选）

- 使用 STM32CubeMX 6.19.0 打开 `LED.ioc`。
- 工程固件包为 `STM32Cube FW_F1 V1.8.0`。
- 如果重新生成代码，解析代码位于 `USER CODE BEGIN/END` 区块内，会保留；`CRC8_CRC16.c/.h` 是用户代码，不被 CubeMX 生成。
- 重新生成后请检查 `USART1_IRQHandler` 中的 IDLE 处理和 `StartTask03` 的解析逻辑是否仍然存在。

## 技术栈与语言说明

- **C**：STM32 外设初始化、FreeRTOS 任务、串口解析、CRC16、浮点解析。
- **ARM 汇编**：`MDK-ARM/startup_stm32f103xb.s` 启动文件。
- **FreeRTOS / CMSIS-RTOS V2**：任务、队列与延时。
- **STM32 HAL / CMSIS**：USART、DMA、GPIO、中断和时钟驱动。
- **STM32CubeMX**：外设和 RTOS 配置，对应 `LED.ioc`。
- **Keil MDK-ARM**：工程管理与编译下载。
- **Python**：`CRC.py`，用于在 PC 端计算 CRC16 并生成 20 字节测试帧。
- **Markdown**：本 README 文档。

PC 端可以用普通串口助手发送 HEX 帧，也可以用 `CRC.py` 生成帧。

## 调试建议

- 确认串口助手没有额外追加回车换行，帧尾只有协议里的一个 `0D 0A`。
- 确认 CRC 算法、字节序和覆盖范围与工程一致。
- 分包测试时，如果第一段没有触发输出属于正常现象：半帧会留在 `parse_buf` 中，待第二段补齐后才会解析。
- 粘包测试时，一次发送两帧应连续打印两行。
- 串口打印和接收共用 USART1，调试阶段 `printf` 可能阻塞较久；如果需要高频输出，可考虑降低打印频率或改用独立的调试串口。

## 第三方组件与版权

- `Drivers/` 来自 STM32CubeF1，HAL/CMSIS 代码遵循 ST 的许可协议。
- `Middlewares/Third_Party/FreeRTOS/` 遵循 FreeRTOS 的 MIT 许可。
- `Core/Src/CRC8_CRC16.c` 和 `Core/Inc/CRC8_CRC16.h` 保留了 DJI RoboMaster 代码中的原始版权声明。
- 本仓库的 README 和应用层示例代码由项目作者编写。
