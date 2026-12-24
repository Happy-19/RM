## 文件存放格式

```text
├──task1/
|   ├── 工程/
|   └── 辅助文件/
|
└──README.md
```


## 辅助文件说明

- **CRC.py**：在 PC 端生成一帧符合协议的 20 字节数据。
用法：在终端输入 python CRC.py，后按提示输入 `speed position current`，脚本会输出 CRC 和 20 字节 HEX 帧

- **LED_period.png**：用 Saleae 逻辑分析仪抓取的 PB0 波形截图，可以看到约 1 s 周期（代码每 500 ms 翻转一次）
