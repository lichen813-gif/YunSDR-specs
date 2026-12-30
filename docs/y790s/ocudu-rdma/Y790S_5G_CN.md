# YunSDR Y790S 5G 开放式基站与可编程终端验证平台

[English](Y790S_5G_EN.md) · [应用专题](README.md) · [PDF](YunSDR_Y790S_5G_CN.pdf) · [Word](YunSDR_Y790S_5G_CN.docx) · [英文演示视频 · 2:25](https://www.youtube.com/watch?v=LlCUiyVKJhg)

**OCUDU Split 7.2 ｜ 100G RDMA ｜ 开放式基带处理 ｜ GPU 加速扩展**

一台 Y790S 作为基站射频单元，既能接入商用手机，也能与采用 Y750S 或另一台 Y790S 的可编程终端联测。研发人员可以固定基站配置，更换终端射频硬件，比较接收算法和收发时序。

![YunSDR Y790S](assets/photo.png)

*Y790S 整机实物图。用作基站或终端时，需加载对应的固件。*

### 用商用手机验证接入，用可编程终端验证算法

OCUDU 基站与 Open5GS 核心网运行在同一台 DGX Spark 上。接入商用手机后，工程师可以观察终端驻网、无线调度和前传时序。换用 OpenAirInterface（OAI）可编程终端后，还能直接查看 I/Q 样点与解码结果。

两种终端均已完成随机接入、注册和数据会话建立，双向 ping 各收到 4 次应答。OAI 射频插件通过 libyunsdr 设置通道和发送时刻，基带算法可以沿用同一套收发接口。

## 基站前传与终端采样的两条路径

基站侧的 Y790S 作为射频单元（O-RU），通过 Split 7.2 前传与 OCUDU 交换频域数据。终端侧的 Y750S 或另一台 Y790S 通过 RDMA 与 OAI 交换时域样点。两台设备用射频线缆直连，上下行业务均经过实际射频链路。

![基站和终端独立部署，25GbE eCPRI 与 100GbE RDMA 分别接入基站和终端射频单元，射频双向直连。](assets/system_CN.png)

*图 1　单终端传导测试架构。25GbE 和 100GbE 表示两侧物理接口的线速，业务速率见下文。*

### 基站侧的物理层分工

DGX Spark 同时运行 Open5GS 核心网和 OCUDU 基站。下行时，基站通过 eCPRI 传输频域 I/Q，Y790S 在 FPGA 内完成 IFFT、循环前缀插入和定时发射。上行时，Y790S 对接收信号做 FFT，将频域数据送回基站，并采集随机接入信号。

### 终端侧的定时突发发送

OAI 通过 libyunsdr 连续读取下行 I/Q，每通道采样率为 122.88 MS/s。终端完成解调和解码后，需要在指定时隙反馈接收结果。射频插件只提交有效的上行样点和目标时间戳，FPGA 按时发射并控制收发切换，应用无需为时隙空档补零。

*同步配置　TF1000 向基站射频单元提供 10 MHz 和 PPS，向 Spark 提供 PTP 授时。*

[OCUDU 开放前传与 Split 7.2 功能说明](https://docs.ocudu.org/releases/release_notes/)

## 两种可编程终端的下行速率均约为 600 Mbps

### Y750S 完成 30 分钟双层下行测试

基站使用 Y790S，终端为 1 发 2 收。Y750S 全程保持连接，未发生发射迟到、欠载、溢出或接收中断。发送端共发出 112,500,005 个 UDP 包，终端主机计数增加 112,500,004。

![Y750S 终端隧道接口每分钟的 UDP 净荷速率估算值](assets/downlink_CN.png)

*图 2　n78，100 MHz，30 kHz，273 PRB。两轮均以 600 Mbps 发送。终端按 UDP NoPorts 增量和每包 1,200 字节净荷估算速率，并与隧道接口计数交叉核对。未运行接收应用，无法判定应用层丢包率。*

换用另一台 Y790S 和新版双机型 OAI 插件后，60 秒测试估算下行约 600 Mbps。随后计划进行的 30 分钟复测在约 15 分 08 秒发生一次发射迟到（TX Late），测试提前结束。

| 测试日期 | 终端射频单元 | 发送包数 | 终端主机计数增量 | 完成时长 |
| --- | --- | ---: | ---: | ---: |
| 2026-12-26 | Y750S | 112,500,005 | 112,500,004 | 30 分钟 |
| 2026-12-28 | Y790S | 3,750,009 | 3,750,008 | 60 秒 |

两轮分别使用原版和更新后的 OAI 射频插件。按主机计数增量乘以每包 9,600 比特，再除以发送时长，得到两轮约 600 Mbps 的估算值。每轮相差一个包，不能据此推断应用层丢包数。

### 商用手机接入后，基站两小时平均下行 657.25 Mbps

商用手机接入 OCUDU 小区后，基站每秒记录一次下行速率和秩指示（RI）。手机未运行测速程序，以下数据仅反映基站侧的下行表现。

![12 个十分钟窗口](assets/hand_CN.png)

*图 3　单手机、n78、100 MHz、4 发 2 收，UDP 目标负载 800 Mbps。每点汇总 600 个基站样本。*

基站记录的每秒下行速率为 445 至 806 Mbps。全部 7,200 个样本的 RI 均为 2，O-RU 未记录到迟到的前传数据包。

## OCUDU 基站与 NVIDIA Aerial 加速方案

现有平台采用 OCUDU 运行小区并调度业务，按 Split 7.2 划分基站与射频单元的物理层任务。研究 GPU 加速时，可另行搭建 Aerial 物理层，观察计算时间和前传时序如何影响收发。

![OCUDU 实测路径与 Aerial 设计示例](assets/platform_CN.png)

*图 4　上图为本次联测，下图为 GPU 加速示例。Aerial 与 Y790S 的互通性尚待验证。*

### OCUDU 如何把核心网业务送到射频端

OCUDU 是开源 5G 基站软件。集中单元（CU）负责连接控制和用户数据处理，分布单元（DU）负责调度、无线链路控制及高物理层处理。本次在 Spark 上运行 CU 和 DU，使用 DPDK 收发前传报文，由 Y790S 完成低物理层处理。

例如，研究调度策略时，可以固定带宽和射频配置，改变下行资源块分配，再对照调制编码等级、重传次数、前传迟到计数和终端实收速率。

### NVIDIA Aerial 如何衔接调度与 GPU 物理层

在这一设计示例中，OAI 上层通过 nvIPC 发送 FAPI 调度消息。Aerial 的 L2 适配器把消息转换为物理层任务，cuPHYDriver 组织 GPU 工作，cuPHY 执行基带计算。前传驱动经网卡与 O-RU 交换控制面和用户面报文。

集成时可先用模拟射频单元核对调度消息与处理时延，再核对真实 O-RU 的端口映射、I/Q 位宽、压缩方式、同步和收发时间窗。手册中的吞吐数据均来自前述联测配置。

[OCUDU](https://docs.ocudu.org/releases/) · [NVIDIA Aerial](https://docs.nvidia.com/aerial/cuda-accelerated-ran/latest/overview.html) · [cuBB](https://docs.nvidia.com/aerial/cuda-accelerated-ran/latest/quickstart_guide/running_cubb-end-to-end.html)

## 五种软件如何接入 YunSDR

对接时域 I/Q 的应用，可通过各自的射频插件调用 libyunsdr。基站采用 Split 7.2 时，前传模块直接与 O-RU 交换频域 I/Q。OCUDU 可按物理层分工选择接入方式。

![Amarisoft、OAI、srsRAN 和 OCUDU Split 8 的时域接入方式，以及 OCUDU Split 7.2 和 Aerial 的频域前传路径。](assets/printarch_CN.png)

*图 5　实线标出本次联测路径。虚线为其他接入方式，具体组合需匹配软件、驱动和固件。*

### 各软件与射频设备的分工

| 软件 | 接入位置 | 适配内容 |
| --- | --- | --- |
| Amarisoft | TRX API | 以 trx_yunsdr 为例，将 TRX 配置和样点读写请求转换为 libyunsdr 调用。 |
| OAI | NR UE 射频回调 | 插件把终端接收缓冲区与上行发送时刻交给 libyunsdr，通过 RDMA 连接 Y750S 或 Y790S。 |
| srsRAN | Radio 接口 | YunSDR 驱动把接收流和发送流映射到多通道读写接口，按天线通道组织样点。 |
| OCUDU | Split 8 或 Split 7.2 | Split 8 可适配时域接口。本次基站采用 Split 7.2，经 DPDK 和 eCPRI 连接 O-RU。 |
| NVIDIA Aerial | OAI 上层与 GPU 物理层 | 可通过 nvIPC 传递 FAPI 消息，由 cuBB 调用 cuPHY 处理物理层数据，再接入开放前传。 |

*Aerial 路径为集成示例。图中 25GbE 为 OCUDU 实测配置，Aerial 与目标 O-RU 的互通需单独验证。*

[Amarisoft TRX API](https://tech-academy.amarisoft.com/TRX_API.html) · [OCUDU 功能切分](https://docs.ocudu.org/knowledge_base/glossary/) · [NVIDIA Aerial cuBB](https://docs.nvidia.com/aerial/cuda-accelerated-ran/latest/quickstart_guide/running_cubb-end-to-end.html)

## OAI 与 srsRAN 共用的 libyunsdr 接口

OAI 通过回调收发样点，srsRAN 通过数据流管理样点。两者都把缓冲区、样点数、通道掩码和时间戳交给同一组 C 函数，复用设备侧的采集与发送逻辑。

![OAI 射频回调和 srsRAN 收发流映射到相同的多通道 I/Q 读写函数。](assets/api_CN.png)

*图 6　OAI 联测插件与 srsRAN 公开驱动的接口对照。此处列出两者共用的多通道收发路径。*

### 从单通道接收扩展到双通道

例如，将终端从单路接收扩展到双路接收时，插件为第二路分配缓冲区，把接收通道掩码从 0x01 改为 0x03，仍调用同一个读取函数。上层同步调整天线配置、能力上报和解码参数，就能在同一套硬件上比较单层与双层下行表现。

### 从连续接收扩展到定时突发发送

在本次 OAI 终端中，接收通道持续工作。发送时，插件把终端时刻换算为板端目标时间戳，FPGA 按时播放有效样点。发送间隔由板端处理，主机无需补零。

| 操作 | 接口示例 | 本次 RDMA 终端的用法 |
| --- | --- | --- |
| 打开设备 | yunsdr_open_device | 使用 rdma:0 选择设备。 |
| 设置模式 | yunsdr_uc_configure_timed | 配置收发通道与定时突发模式。 |
| 定时启动 | yunsdr_uc_arm | 设定收发起始时刻。 |
| 检查时序 | yunsdr_uc_timed_stats | 读取突发发送计数与过期事件。 |
| 检查通道 | yunsdr_get_channel_event | 查询发射下溢或接收上溢。 |

*带 yunsdr_uc_ 前缀的函数属于 UC 配套库扩展。切换到 PCIe 时，需核对驱动、时间戳和突发能力。*

[OpenAirInterface 射频驱动](https://github.com/v3tech/openairinterface5g) · [srsRAN 的 YunSDR 驱动](https://github.com/v3tech/srsRAN_Project/tree/yunsdr-rebase/lib/radio/yunsdr) · [GNU Radio 模块](https://github.com/v3tech/gr-yunsdr)

[Y790S 产品介绍](../Y790S_Product_Description_CN.md)
