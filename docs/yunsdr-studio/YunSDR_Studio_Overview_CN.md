# YunSDR Studio 软件介绍

[产品资料首页](../../README.md) · [English](YunSDR_Studio_Overview_EN.md) · [操作演示（YouTube，0.16.24）](https://www.youtube.com/watch?v=WINtKmoUqNg)

　　YunSDR Studio 是用于射频和基带实验的桌面工作台。工程师可以配置 SDR、生成并发送波形、同步采集多路 I/Q，再在同一界面检查频谱、信道、星座和解调结果。首次使用可在「无 SDR · 离线演示」模式中完成软件回环。

　　本介绍涵盖 0.16.25 的功能。配套视频演示 0.16.24，包含普通话讲解及中英文字幕。

## 工作台功能

| 功能 | 可以完成的操作 |
| --- | --- |
| 设备设置与波形收发 | 配置采样率、收发本振、带宽、增益、衰减与触发。生成波形或装载 I/Q 文件，执行单次或循环发射。 |
| 接收、记录与回放 | 采集同步多通道 I/Q，保存原始数据和采集参数。回放时可重新检查频谱、时域、信道估计、星座及解调结果。 |
| 波形与解调 | 支持 Custom OFDM、MATLAB 兼容 MIMO、Wi-Fi 11a／11n／11ac、LTE RMC、NR TM3.1、NR DL-SCH／PDSCH 和 OFDM-ISAC。按所选模式查看同步、频偏、CRC、EVM 或 BER。 |
| 实验室 | 提供信道仿真、相位校准、波束与来波方向估计、ADC 测量、LFM／FMCW 雷达及 OFDM-ISAC 感知、实时视频和抗干扰视频实验。 |

## 启动与设备连接

| 平台 | 便携包启动方式 |
| --- | --- |
| Windows x64 | 完整解压 ZIP，运行 `YunSDRStudio.exe`。 |
| Linux x86-64 | 解压 TAR.GZ，从桌面终端运行 `./YunSDRStudio`。 |
| Linux ARM64 | 在匹配的 ARM64 桌面环境（如 Jetson Orin）解压 TAR.GZ，再运行 `./YunSDRStudio`。 |
| macOS Apple Silicon | 0.16.24 提供签名应用单包。使用 `ditto -x -k` 解压，再打开 `YunSDRStudio.app`。PCIES 实机使用配套 DriverKit 扩展和授权。 |

　　0.16.25 发行包覆盖 Windows x64、Linux x86-64 和 Linux ARM64。实机连接方式和可用通道数取决于板卡、固件、平台 SDK 和驱动。 [libyunsdr SDK 与 C API 文档](https://github.com/lichen813-gif/libyunsdr-docs)

## 应用案例

### 验证四流 MATLAB 兼容 MIMO

　　在发射和接收页选择「Custom OFDM → MATLAB 兼容 MIMO」。可配置 2、4 或 8 流，并设置 FFT 点数、有效载波数及调制方式。四流有线台架使用四条独立的带衰减链路，将 TX CH 0–3 分别接到同编号 RX。

　　接收端在信道估计热图查看 RX×TX 链路，在星座图按空间流查看均衡结果和 EVM。也可切换到物理通道的原始 I/Q。信道条件不足时，界面提示可分离的空间流数。

### 用 OFDM-ISAC 观察运动目标

　　在「实验室 → OFDM-ISAC 感知 / 视频 → 感知」运行离线运动目标演示，或使用连续 OFDM-ISAC 帧的 I/Q。0.16.25 增加了循环感知，循环采集时刷新距离–多普勒图和 CFAR 目标列表。发射端支持生成最多 512 个连续帧，感知端支持最多 256 帧相干积累。使用前两路同步 RX 时，可按实际阵元间距和校准相位差估计方位角。

![OFDM-ISAC 离线合成目标的距离–多普勒图和 CFAR 目标列表](assets/ofdm-isac-sensing-demo.png)

*0.16.25 内置合成目标演示。图中读数用于说明界面和处理流程。*

### 观察实时视频与抗干扰接收

　　普通实时视频采用 2×2 Alamouti STBC，支持本机仿真、射频回环及设备发送和接收。发送可选择本地文件或摄像头，本地文件默认循环发送。接收端同时查看画面、星座、EVM 趋势和信道估计。

　　「抗干扰视频通信」采用 1 发 4／8 收。可从内置样例、本地视频或同步 I/Q 回放开始，也可接入设备做射频回环。对同一组 I/Q 切换单天线、常规波束和自适应零陷，观察接收画面、MUSIC 测向谱、星座图、接收方向图及横向链路统计。实机接收可独立开启数字同频干扰和高斯噪声。注入同频干扰时，可切换到空间功率视图查看注入强度。
