# Y790S 八通道圆阵测向与多站定位

**Y790S Circular Array Direction Finding and Multi-Station Localization**

- [中文方案介绍](Y790S_Circular_Array_Direction_Finding_CN.md)
- [English System Overview](Y790S_Circular_Array_Direction_Finding_EN.md)
- [观看英文介绍视频 / Watch the English Video on YouTube](https://www.youtube.com/watch?v=_pOdVKgoUig) · 4:25 · 英文旁白，中英双语字幕 / English narration, Chinese and English subtitles
- [Y790S 产品介绍](../Y790S_Product_Description_CN.md) · [Y790S Product Description](../Y790S_Product_Description_EN.md)

![外场架设的 Vivaldi 圆阵和采集机柜 / Vivaldi circular array and acquisition rack deployed in the field](assets/field-deployment.jpg)

　　每个测向站由八阵元 Vivaldi 圆阵、八通道滤波器组、Y790S 和分控主机构成。单站对八路 I/Q 数据做幅相校准和二维 MUSIC 谱搜索，估计来波的方位角和俯仰角。总控汇聚多站来波方向及站点信息，在统一坐标系内解算辐射源位置。

Each station combines an eight-element Vivaldi circular array, an eight-channel RF filter bank, a Y790S, and a local host. The station calibrates the eight I/Q channels and estimates azimuth and elevation using a two-dimensional MUSIC search. A central application combines bearings and surveyed station information to estimate the emitter position in a common coordinate frame.

[返回 YunSDR 产品资料 / Back to YunSDR Product Documentation](../../../README.md)
