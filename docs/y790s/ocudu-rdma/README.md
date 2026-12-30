# Y790S 开放式 5G 基站与可编程终端
## Open 5G Base Station and Programmable UE

[中文介绍](Y790S_5G_CN.md) · [English guide](Y790S_5G_EN.md) · [英文视频 / Watch on YouTube · 2:25](https://www.youtube.com/watch?v=LlCUiyVKJhg)

OCUDU 通过 Split 7.2 前传连接 Y790S 基站射频单元。OAI 可编程终端经 libyunsdr 和 100GbE RDMA 连接 Y750S 或另一台 Y790S。两端通过射频线缆直连。

OCUDU connects to a Y790S O-RU over Split 7.2 fronthaul. Across a cabled RF link, the OAI programmable UE uses libyunsdr and 100GbE RDMA with a Y750S or a second Y790S.

![OCUDU and OAI system architecture](assets/system_EN.png)

### 下行测试 / Downlink tests

Y750S 终端完成 30 分钟双层下行。换用第二台 Y790S 后完成 60 秒测试，随后长测在约 15 分 08 秒因一次发射迟到提前结束。两轮完成的测试均由终端主机计数器估算出约 600 Mbps 的 UDP 净荷速率，未测量应用层丢包率。

The Y750S completed 30 minutes of two-layer downlink traffic. A second Y790S completed 60 seconds. One late transmission stopped its longer retest at about 15 min 08 s. UE host counters indicated about 600 Mbps of UDP payload in each completed test. Application packet loss was not measured.

| 版本 / Edition | 在线阅读 / Read | PDF | Word |
| --- | --- | --- | --- |
| 中文 | [介绍](Y790S_5G_CN.md) | [PDF](YunSDR_Y790S_5G_CN.pdf) | [Word](YunSDR_Y790S_5G_CN.docx) |
| English | [Guide](Y790S_5G_EN.md) | [PDF](YunSDR_Y790S_5G_EN.pdf) | [Word](YunSDR_Y790S_5G_EN.docx) |
