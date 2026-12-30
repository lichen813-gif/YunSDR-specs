# OpenISAC 通信感知一体化介绍

[应用专题](README.md) · [English](OpenISAC_System_Overview_EN.md) · [YunSDR 产品资料](../../README.md)

[在 YouTube 观看 OpenISAC 介绍视频](https://www.youtube.com/watch?v=PU_c7HmpIfE) · 4:09 · 英文旁白，中英双语字幕

## 系统概览

　　OpenISAC 在同一套 OFDM 波形上承载无线视频并观测环境回波。演示由两台 YunSDR 组成。基站（BS）发送下行视频，在本地接收并处理回波。用户终端（UE）经全向天线接收下行信号，恢复视频并显示。

![道路一侧的双脊喇叭、三脚架和工作站](assets/field-setup.png)

*外场布站实物。照片展示两个拍摄视角，已作外观修整。*

## 基站与终端的信号路径

![OFDM 发射、基站回波感知与终端视频接收路径示意](assets/bs-ue-paths.png)

　　BS 接收 FFmpeg 经 RTP/UDP 输入的压缩视频，组帧并调制为 OFDM，经 PCIe 把 I/Q 样本交给 YunSDR 发射。UE 完成定时同步、均衡和 LDPC 译码，通过 UDP 将恢复的数据送到 FFplay。BS 同时采集场景回波，以本地发射波形作参考，感知结果经 ZeroMQ 发往 Python 显示前端。

　　双节点部署记录使用 Ubuntu，OpenISAC 通过 UHD 设备接口接入 YunSDR 后端，通过 libyunsdr 操作 PCIe 卡，LDPC 编译码由 AFF3CT 支持。所述双节点示例配置采用 61.44 MSa/s、1024 点 FFT、128 个样本的循环前缀和每帧 100 个 OFDM 符号。

## YunSDR 平台与射频设备

| 设备 | 数量或参数 | 位置与用途 |
| --- | --- | --- |
| YunSDR 平台 | 2 台 | BS 和 UE 各 1 台，承担射频收发及 I/Q 采集 |
| 双脊喇叭天线 | 2 副，1–18 GHz，16 dBi | BS 侧一副发射，另一副接收感知回波。频段为天线规格 |
| 外接发射功放 | 35 dB 增益 | BS 发射射频链路 |
| 外接接收低噪放 | 25 dB，按系统设备清单 | BS 回波接收链路，增益随实装器件和频点确定 |
| 全向天线 | 1 副 | UE 下行视频接收 |

![基站两副双脊喇叭天线的现场近照](assets/horn-antennas.jpg)

　　OpenISAC 系统资料列出 IQX7400 与 IQX8400 两类适配平台。下图为 IQX8400 Rev1.1 产品板卡和装机示例。该平台采用 XCZU47DR RFSoC、50 Ω SMA 射频接口和 PCIe 4.0 ×8，可使用板载参考或外部 10 MHz 参考并支持 PPS。外场两台设备的具体型号以实物铭牌或设备识别信息为准。[IQX8400 产品说明](../iqx8400/IQX8400_Product_Description_CN.md)

![IQX8400 板卡及在主机内的安装示例](assets/iqx8400-platform.jpg)

## 感知算法

　　基站先把接收回波与已知发射参考对齐，去掉循环前缀并做 FFT。去除各子载波上的已知发射调制后，得到复数信道状态信息（CSI）。相位随子载波的变化携带时延信息，跨观测时刻的相位变化携带多普勒信息。

![复数 CSI 生成距离－多普勒图和微多普勒谱的原理示意](assets/sensing-processing.png)

1. **距离像**。对各观测时刻的 CSI 沿子载波做 IFFT，得到按时延排列的距离像。
2. **距离－多普勒图**。在各距离单元沿慢时间做 FFT，把回波能量展开到距离单元和多普勒单元上。
3. **微多普勒谱**。在选定距离单元滑动短窗做 FFT，观察多普勒成分随时间变化。
4. **杂波抑制和候选检测**。MTI 可抑制固定反射和直达泄漏，也可能衰减慢速回波。启用 OS-CFAR 时，可按局部背景估计门限并标记候选点。

## YunSDR Studio 与视频恢复

　　YunSDR Studio 0.16 是 Windows SDR 工作台，提供设备配置、波形生成、I/Q 录制与回放，以及 OpenISAC 通信、感知和视频实验。实时视频实验可在同一界面查看接收画面、星座图、EVM 和 CSI。[YunSDR Studio 中文介绍](../yunsdr-studio/YunSDR_Studio_Overview_CN.md)

![YunSDR Studio 有线视频回环的接收画面、星座图、EVM 和 CSI](assets/studio-loopback.png)

　　Linux 双节点运行记录中，UE 播放器显示解码后恢复的视频。

![Linux 用户终端的 FFplay 播放画面](assets/ue-playback.png)

| 记录 | 条件 | 结果 |
| --- | --- | --- |
| Studio 本机有线视频回环 | 3.5 GHz，30.72 MSa/s，STBC 64-QAM，前置 DM-RS | 停机排空后恢复 995,869 / 995,869 个数据报，记录到的时间戳间断和主机丢块均为 0，显示时延 P95 为 222.5 ms |
| Studio 有线空间复用回环 | 同台架，64-QAM，FDM 导频 | 128 字节载荷逐字节一致，CRC-16 通过，同时输出 CSI |
| 感知前端离线仿真 | 64-QAM 空间复用，信道模型叠加静态参考与运动回波 | 64 / 64 帧 CRC 通过，检测到模型注入的距离单元 5 和多普勒单元 +1 |

## 应用案例

### 路侧步行感知与下行视频展示

　　外场基站布在道路一侧，发射和接收喇叭分架安装。演示人员沿道路走远、转身、返回。现场镜头交代人员与设备的位置关系，独立录屏展示距离－多普勒图和微多普勒谱，便于辨认坐标与色标。

![演示人员沿路走远、转身、返回的三个实拍画面](assets/walking-trial.jpg)

![手机拍摄的现场画面与感知软件原始录屏](assets/field-and-capture.png)

![左侧为 122.88 MSa/s 的距离－多普勒图，右侧为 61.44 MSa/s 的微多普勒谱](assets/recorded-spectra.png)

　　两幅谱图取自不同轮次的原始录屏。左图为 122.88 MSa/s 的距离－多普勒图，右图为 61.44 MSa/s 的微多普勒谱，所选片段的 OS-CFAR 均关闭。保留原图的距离和多普勒单元。换算实际距离与速度需使用对应轮次的波形、频率和处理参数。

　　可按顺序观看布站、UE 视频恢复和 BS 谱图。若要评估同轮外场的端到端时延、有效吞吐或测距测速精度，需要补齐同步时间戳、试验工况和独立参考测量。
