# YunSDR Y780S 产品介绍

[产品资料首页](../../README.md) · [English](Y780S_Product_Description_EN.md) · [中文版 PDF（14 页）](YunSDR_Y780S_Product_Guide_CN.pdf) · [英文介绍视频（YouTube，03:10）](https://www.youtube.com/watch?v=ObSMFavFtWg)

Y780S 是一款八发八收软件无线电平台，调谐范围为 **75 MHz 至 6 GHz**，信号带宽为 **200 MHz**。两片 ADRV9026 与 XCZU19EG 协同工作，可在工作站上采集多通道 I/Q、回放波形和验证阵列算法，也可在板端实现实时基带处理。

![Y780S 整机及前面板](assets/y780s-overview.jpg)

## 1. 主要规格

| 项目 | 规格与条件 |
| --- | --- |
| 射频通道 | 8 TX + 8 RX，16 个 SMA 端口。发射和接收各自每两路共享本振 |
| 调谐与带宽 | 75 MHz 至 6 GHz，带宽 200 MHz。聚合可达 400 MHz，通道组合取决于固件 |
| 转换与采样 | 16 位 ADC、14 位 DAC，默认 245.76 MS/s，最大抽取倍数为 128 |
| 接收增益 | 0 至 30 dB，步进 0.5 dB，上电默认最小增益 |
| 发射衰减 | 0 至 41.95 dB，步进 0.25 dB，上电默认最大衰减 |
| 基带处理 | XCZU19EG MPSoC，四核 Arm Cortex-A53、双核 Cortex-R5F 和 FPGA 可编程逻辑 |
| 外部参考 | 输入频率为 80 kHz 的整数倍，功率 +3 至 +7 dBm |
| 主机连接 | 100G 光纤前传，FX200 加速卡，PCIe Gen3 x16 |
| 尺寸与重量 | 217 × 385 × 52.5 mm（宽 × 深 × 高，含脚垫），3.3 kg |
| 供电与温度 | 12 V DC，整机功耗 80 W，工作温度 0 至 45 °C |

## 2. 面板与接口

**前面板**上排提供 GPS、TRIG IN/OUT、CLK IN/OUT 和 GPIO。下排交错排列 TX0–TX7 与 RX0–RX7。测试表按通道 1–8 编号，连接天线阵列前请逐路核对面板丝印、软件通道和阵元编号。

![前面板射频、同步与触发端口](assets/y780s-front-panel.jpg)

**后面板**的两个 QSFP28 光口位于千兆 RJ45 和 10G SFP+ 之间。主机模式使用固件指定的 QSFP28 端口。CONSOLE/JTAG 连接工作站 USB 口，可用于查看启动日志和调试。

![后面板供电、网络与调试接口](assets/y780s-rear-panel.jpg)

## 3. 整机架构与信号链

![八路射频、XCZU19EG、DDR4 与主机数据通路](assets/y780s-system-cn.png)

- **发射**　FPGA 对 I/Q 数据进行缓存和插值，经 JESD204 送入 ADRV9026。发射信号经数模转换和上变频后，通过巴伦和射频放大器送至 TX 端口。
- **观察接收**　从发射放大器输出端取样，经衰减和射频开关送入 ORx 观察接收通道。
- **接收**　RX 信号先经低噪声放大器（LNA）和巴伦，再由收发器下变频、采样。FPGA 完成多通道对齐、抽取和时间戳处理。

100G 参考工程为处理系统（PS）配置一组 64 位、4 GB DDR4，为可编程逻辑（PL）配置两组独立的 64 位 DDR4，每组 4 GB。两组发射缓存分别服务通道 0–3 和 4–7，支持循环回放。板载 64 MB QSPI Flash，支持 TF 卡和选配的 M.2 NVMe 固态硬盘。实际容量以所装硬件为准。

## 4. 主机连接与 FX200 安装

![Y780S 与工作站的光纤、USB、供电和天线连接](assets/y780s-host-cn.png)

1. 关闭工作站并断开电源。将 FX200 金手指缺口对准 PCIe Gen3 x16 插槽定位键，均匀压入并固定挡板。为风扇和光缆留出空间。
2. 连接 100G 光缆和所需的 USB 调试线，按面板标识连接天线或仪表。配套测试天线标称频率范围为 1427 至 5925 MHz。
3. 接通 12 V 电源并启动系统。确认驱动识别 FX200、光链路建立，再用单通道接收检查频谱和时间戳。

![FX200 对准插槽、垂直压入和固定挡板](assets/y780s-fx200-cn.png)

## 5. 时钟与多通道同步

LMK04828 可锁定至板载 **19.2 MHz** 参考或外部 CLK IN。PLL1 调谐 **96 MHz VCXO**，PLL2 合成输出时钟。以 10 MHz 外部参考为例，启动配置对外部参考、板载参考和晶振反馈分别进行 50、96 和 480 分频，得到 200 kHz 鉴相频率。

![LMK04828 双环锁相、器件时钟、SYSREF 与触发分配](assets/y780s-clock-cn.png)

在 245.76 MS/s 配置下，两片 ADRV9026 各接收一组 245.76 MHz 器件时钟和 SYSREF。XCZU19EG 接收高速收发器参考时钟与 SYSREF，单独处理 GPS 1 PPS 和外部触发。多机共用参考与触发时，锁定后还需检查样点对齐，并校准通道幅相差。

## 6. 二次开发

[YunSDR Studio 0.16.24 操作演示（中文讲解，中英字幕）](https://www.youtube.com/watch?v=WINtKmoUqNg) · [libyunsdr SDK 英文介绍（中英字幕）](https://www.youtube.com/watch?v=L3sH3_99jZ8)

**YunSDR Studio** 可设置并读回中心频率、采样率和增益。先加载已知波形，采集多通道 I/Q，逐路查看频谱和时域波形。保存原始样点与采集参数后，可回放同一数据块，与 MATLAB 或 Python 的结果比对。

![YunSDR Studio 离线接收工作台示例](assets/y780s-studio.png)

| 开发方式 | 适用任务 | 参考入口 |
| --- | --- | --- |
| [C/C++](https://www.yunsdr.com/resource-center/Y780s/c) | Windows 或 Linux 多通道收发，检查样点数和时间戳 | `yunsdr_ss_txrx_multiport` |
| [MATLAB](https://www.yunsdr.com/resource-center/Y780s/matlab) | 定时收发、相位校准、EVM 测量 | `yunsdr_trx_phase.m`、`yunsdr_tx_EVM.m` |
| [Python](https://www.yunsdr.com/resource-center/Y780s/python1) | 扫描频点和增益，批量分析 I/Q | `yunsdr_ss_txrx.py` |
| [GNU Radio](https://www.yunsdr.com/resource-center/Y780s/gnuradio) | 连接接收模块、频谱显示与文件存储模块 | GNU Radio Companion、`gr-yunsdr`、File Sink |
| FPGA 与 Arm | 在 XCZU19EG 中实现通道化或波束形成，由 Arm 更新系数 | Vivado、`YunSDR_y780.xpr` |

选择与硬件版本匹配的驱动、SDK、固件和工程。多通道收发可参考 [libyunsdr 软件开发文档](https://github.com/lichen813-gif/libyunsdr-docs) 中的 `yunsdr_read_samples_multiport` 和 `yunsdr_write_samples_multiport`。

## 7. 典型射频测试结果

单音发射功率与 5G NR 调制质量分别测量。下表取自 Y780S 测试记录 Rev. 1.1，每个频点列出报告汇总值。

| 频率（GHz） | 发射功率（dBm） | RMS EVM（%） | 接收动态范围（dB） | SNR（dB） | SFDR（dB） |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 0.5 | 19.2 | 0.6 | 71 | 47.8 | 60.6 |
| 1.5 | 21.0 | 1.6 | 74 | 38.2 | 55.5 |
| 2 | 19.3 | 0.8 | 73 | 39.0 | 50.4 |
| 2.5 | 19.8 | 0.9 | 73 | 46.6 | 64.5 |
| 3.5 | 18.2 | 1.4 | 77 | 42.7 | 55.9 |
| 4 | 17.1 | 1.1 | 82 | 43.1 | 62.0 |
| 5 | 15.2 | 1.2 | 76 | 40.9 | 60.7 |
| 6 | 9.4 | 1.6 | 75 | 38.7 | 61.8 |

![0.1 至 6 GHz 单音发射功率](assets/y780s-tx-power-cn.png)

接收增益参数设为 60。在 3.5 GHz，输入 1 dB 压缩点为 −26.6 dBm，信号高于噪声 5 dB 时的检测点为 −103.6 dBm，两者相差 77 dB。5.8 GHz 接收平坦度为 ±0.5 dB，测试频偏为 −90、−30、+30 和 +90 MHz。

![输入压缩点与小信号检测点](assets/y780s-rx-levels-cn.png)

### 2 GHz 频段实测截图

| 5G NR 调制分析 | 单音发射频谱 |
| --- | --- |
| ![5G NR EVM](assets/y780s-tx-evm.png) | ![TX spectrum](assets/y780s-tx-tone.png) |
| 2.001 GHz，RMS EVM 0.81%，峰值 EVM 3.33% | 标记频率 2.0038 GHz，读数 17.98 dBm |
| **发射相位噪声** | **接收单音分析** |
| ![TX phase noise](assets/y780s-tx-noise.jpg) | ![RX spectrum](assets/y780s-rx-tone.jpg) |
| 10 kHz 频偏，Trace 1 为 −94.78 dBc/Hz | 10 MHz 基带单音，SNR 为 39.021 dB |

报告表 4 的 2 GHz 功率汇总值为 19.3 dBm，与截图标记读数相差 1.32 dB。报告未说明差异原因。

### 八通道相位一致性

Gen4 交叉回环测试使用稳相电缆连接两片收发器，在 1 至 6 GHz 间每隔 1 GHz 测量一次。测试安排 100 次重启，每次温度稳定后同步采集 1 ms，以通道 1 为相位参考。下图为 3 GHz 的相位差均值，包含发射、接收和电缆的影响。

![3 GHz 各通道相对通道 1 的相位差均值](assets/y780s-phase.png)

## 8. 配套清单

![Y780S、FX200、测试天线、光缆、线缆及电源配件](assets/y780s-kit-cn.png)

随附配件以订单为准。参阅 [产品规格](https://www.yunsdr.com/resource-center/Y780s/specification) 和 [快速开始](https://www.yunsdr.com/resource-center/Y780s/quick-start)。

## 9. 应用案例

### 八阵元圆阵测向与双站定位

每站用八阵元 Vivaldi 圆阵和滤波器组同步采集八路 I/Q。分控软件补偿通道幅相差后，用 MUSIC 算法估计方位角和俯仰角。总控软件结合两站的位置和天线朝向，计算信号源的三维位置。

![双站外场机柜、圆阵天线和 Vivaldi 阵元](assets/y780s-field-test.jpg)

下表为 **2.45 GHz、10 MHz 带宽**的双站外场结果。误差反映相应布站条件下整套系统的表现。

| 场景距离 | 站间距 | 样本组数 | 三维定位均方根误差 |
| --- | --- | ---: | ---: |
| ≈ 100 m | 15 m | 7 | 3.29 m |
| ≈ 1 km | 280 m | 6 | 31.82 m |

#### 暗室幅相校准

![标准喇叭、6 m 测试距离与方位转台](assets/y780s-chamber-cn.png)

三套圆阵在 1176、1227、1575、2450 和 5800 MHz 完成暗室测量。标准喇叭对准阵列中心，距离 6 m，方位转台从 −30° 扫描至 +30°。比较实测响应和理论导向矢量，为每套阵列生成补偿表。

**2.45 GHz 和 5.8 GHz** 各有对应的法向和二维校准文件。以 01 号圆阵在 5.8 GHz 的法向校准为例，通道 1 为相位参考，通道 4 的幅度系数为 0.97、相位校准值为 123.78°。5.8 GHz 的定位精度需在相应布站条件下另行测量。

### 多天线 OFDM 信道测量

用一副发射天线发送已知 OFDM 导频，同步采集八路接收信号。在 MATLAB 或 Python 中估计每个子载波的信道响应。选取同一段样点，比较单天线接收、等增益合并与最大比合并的星座图和 EVM，避免信道随时间变化影响结果。

![从 OFDM 导频到多天线合并效果评估](assets/y780s-ofdm-cn.png)

### 宽带瞬态信号记录与回放

在主机上建立循环缓存，持续记录多路 I/Q。信号功率越过门限时，保存触发前后的样点，同时记录通道顺序、采样率、中心频率、增益和时间戳。

![功率触发与前后采样窗口示意](assets/y780s-capture-cn.png)

在同一段记录上运行两版接收算法，比较帧同步位置、频偏估计和解调结果。需要复测硬件时，通过带衰减的有线链路回放波形，用参考信号校准接收端电平，再检查异常能否复现。
