# FX900 通用异构加速卡 / Heterogeneous Accelerator Card

FX900 采用 AMD Versal AI Core VC1902，集成 400 个 AI 引擎单元和 16 GB LPDDR4，提供 PCIe ×16 主机连接器及四个 QSFP28 端口。

The FX900 combines 400 AI Engine tiles on the AMD Versal AI Core VC1902 with 16 GB of LPDDR4, a PCIe ×16 edge connector and four QSFP28 ports.

| 语言 / Language | 在线阅读 / Read online | PDF · V1.0 |
| --- | --- | --- |
| 中文 | [FX900 产品介绍](FX900_Product_Description_CN.md) | [中文版（8 页）](FX900_Product_Description_CN.pdf) |
| English | [FX900 Product Description](FX900_Product_Description_EN.md) | [English (8 pages)](FX900_Product_Description_EN.pdf) |

[英文介绍视频 / Product Video (English)](https://raw.githubusercontent.com/lichen813-gif/YunSDR-specs/main/docs/fx900/video/FX900_Introduction_EN.mp4) · MP4 · 1080p · 03:11

![FX900 REV10](assets/fx900-board.png)

## 视频章节 / Video chapters

点击章节名称可阅读对应的图文介绍。时间链接指向英文 MP4，若浏览器直接下载文件，可在支持章节的播放器中选择对应段落。

Select a topic to read the illustrated guide. Timestamps link to the English MP4. If your browser downloads the file, open it in a player that supports chapters.

| 时间 / Time | 章节 | Chapter |
| --- | --- | --- |
| [00:00](https://raw.githubusercontent.com/lichen813-gif/YunSDR-specs/main/docs/fx900/video/FX900_Introduction_EN.mp4#t=0.0) | [产品概览](FX900_Product_Description_CN.md) | [Introducing FX900](FX900_Product_Description_EN.md) |
| [00:09](https://raw.githubusercontent.com/lichen813-gif/YunSDR-specs/main/docs/fx900/video/FX900_Introduction_EN.mp4#t=9.333) | [异构计算架构](FX900_Product_Description_CN.md#架构与数据通路) | [Heterogeneous computing](FX900_Product_Description_EN.md#architecture-and-data-flow) |
| [00:24](https://raw.githubusercontent.com/lichen813-gif/YunSDR-specs/main/docs/fx900/video/FX900_Introduction_EN.mp4#t=24.167) | [工业视觉检测](FX900_Product_Description_CN.md#从一帧图像到零件的位置) | [Industrial inspection](FX900_Product_Description_EN.md#locating-parts-on-a-conveyor) |
| [00:39](https://raw.githubusercontent.com/lichen813-gif/YunSDR-specs/main/docs/fx900/video/FX900_Introduction_EN.mp4#t=39.133) | [Transformer 推理](FX900_Product_Description_CN.md#文字与图像怎样变成矩阵) | [Transformer inference](FX900_Product_Description_EN.md#how-text-and-images-become-matrices) |
| [00:53](https://raw.githubusercontent.com/lichen813-gif/YunSDR-specs/main/docs/fx900/video/FX900_Introduction_EN.mp4#t=53.133) | [三维影像分割](FX900_Product_Description_CN.md#从边界框到三维分割) | [3D segmentation](FX900_Product_Description_EN.md#from-bounding-boxes-to-3d-segmentation) |
| [01:04](https://raw.githubusercontent.com/lichen813-gif/YunSDR-specs/main/docs/fx900/video/FX900_Introduction_EN.mp4#t=63.567) | [设备工况聚类](FX900_Product_Description_CN.md#从设备记录中识别相似工况) | [Clustering sensor data](FX900_Product_Description_EN.md#finding-similar-operating-conditions) |
| [01:29](https://raw.githubusercontent.com/lichen813-gif/YunSDR-specs/main/docs/fx900/video/FX900_Introduction_EN.mp4#t=88.533) | [批量数据处理](FX900_Product_Description_CN.md#把百万条记录分批处理) | [Batch processing](FX900_Product_Description_EN.md#processing-a-million-records-in-batches) |
| [01:38](https://raw.githubusercontent.com/lichen813-gif/YunSDR-specs/main/docs/fx900/video/FX900_Introduction_EN.mp4#t=98.5) | [大气平流计算](FX900_Product_Description_CN.md#气象计算中的邻域更新) | [Atmospheric advection](FX900_Product_Description_EN.md#how-neighboring-cells-shape-a-weather-forecast) |
| [01:53](https://raw.githubusercontent.com/lichen813-gif/YunSDR-specs/main/docs/fx900/video/FX900_Introduction_EN.mp4#t=113.067) | [多波段图像压缩](FX900_Product_Description_CN.md#高光谱图像的无损压缩) | [Multispectral compression](FX900_Product_Description_EN.md#lossless-compression-of-hyperspectral-images) |
| [02:03](https://raw.githubusercontent.com/lichen813-gif/YunSDR-specs/main/docs/fx900/video/FX900_Introduction_EN.mp4#t=122.633) | [科研事件筛选](FX900_Product_Description_CN.md#从连续事件中筛出值得保留的数据) | [Scientific event selection](FX900_Product_Description_EN.md#selecting-events-from-a-detector-stream) |
| [02:13](https://raw.githubusercontent.com/lichen813-gif/YunSDR-specs/main/docs/fx900/video/FX900_Introduction_EN.mp4#t=132.767) | [阵列波束赋形](FX900_Product_Description_CN.md#阵列信号如何指向特定方向) | [Beamforming](FX900_Product_Description_EN.md#steering-an-antenna-array) |
| [02:22](https://raw.githubusercontent.com/lichen813-gif/YunSDR-specs/main/docs/fx900/video/FX900_Introduction_EN.mp4#t=142.2) | [多通道信号处理](FX900_Product_Description_CN.md#在一段宽带数据里找到四个信号) | [Channelization](FX900_Product_Description_EN.md#finding-four-tones-in-a-wideband-signal) |
| [02:31](https://raw.githubusercontent.com/lichen813-gif/YunSDR-specs/main/docs/fx900/video/FX900_Introduction_EN.mp4#t=151.2) | [高速串行回环](FX900_Product_Description_CN.md#怎样读懂链路测试结果) | [FX900 serial loopback](FX900_Product_Description_EN.md#reading-the-link-test-results) |
| [02:49](https://raw.githubusercontent.com/lichen813-gif/YunSDR-specs/main/docs/fx900/video/FX900_Introduction_EN.mp4#t=168.967) | [AI 引擎内核](FX900_Product_Description_CN.md#继续学习-ai-引擎编程) | [A first AI Engine kernel](FX900_Product_Description_EN.md#programming-the-ai-engines) |
| [03:01](https://raw.githubusercontent.com/lichen813-gif/YunSDR-specs/main/docs/fx900/video/FX900_Introduction_EN.mp4#t=181.233) | [开发入门](FX900_Product_Description_CN.md#开发例程与套件) | [Getting started](FX900_Product_Description_EN.md#development-projects-and-kit-contents) |

[返回产品资料首页 / All products](../../README.md)
