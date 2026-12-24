# task1

## 目录树

```text
task1/
├── 工程/
│   ├── Core/
│   │   ├── Inc/                     # 头文件
│   │   └── Src/                     # 源文件
│   ├── Drivers/
│   ├── Middlewares/
│   │   └── Third_Party/
│   │       └── FreeRTOS/
│   ├── MDK-ARM/
│   │   ├── LED.uvprojx              # Keil 工程文件
│   │   ├── LED.uvoptx               # Keil 工程选项
│   │   ├── startup_stm32f103xb.s    # 启动文件
│   │   ├── DebugConfig/
│   │   └── RTE/
│   ├── LED.ioc                      # STM32CubeMX 工程配置
│   └── .mxproject                   # CubeMX 工程元数据
└── 辅助文件/
    ├── CRC.py                       # PC 端生成协议帧的脚本
    └── LED_period.png               # LED 波形截图
```

## 辅助文件说明

- **CRC.py**：在 PC 端生成一帧符合协议的 20 字节数据，并计算 CRC16。用法：

  ```powershell
  python CRC.py
  ```

  按提示输入 `speed position current`，脚本会输出 CRC 和 20 字节 HEX 帧。

- **LED_period.png**：用 Saleae 逻辑分析仪抓取的 PB0 波形截图，可以看到约 1 s 周期（代码每 500 ms 翻转一次）。

## 如何运行工程

1. 安装 Keil MDK-ARM 5 和 STM32F1xx 设备支持包（工程使用 `Keil.STM32F1xx_DFP.2.2.0`）。
2. 打开 Keil 工程：

   ```text
   工程/MDK-ARM/LED.uvprojx
   ```

3. 选择目标 `LED`，编译工程，然后通过 ST-Link / SWD 下载到 STM32F103C8T6。
4. 连接 USB 转 TTL：
   - USB-TTL 的 TX 接 PA10（MCU 的 RX）
   - USB-TTL 的 RX 接 PA9（MCU 的 TX）
   - 共地 GND
5. 打开串口助手，参数设为 `115200 8N1`，使用 **HEX 发送**，并关闭“发送新行 / 自动追加回车换行”。
6. 发送示例帧：

   ```text
   AA 55 01 0C 00 00 C8 42 00 00 B4 42 00 00 C0 3F D3 86 0D 0A
   ```

   也可以用 `辅助文件/CRC.py` 生成帧。
7. 正常应看到串口打印：

   ```text
   S=100.00,P=90.00,C=1.50
   ```

   同时 LED 持续闪烁。