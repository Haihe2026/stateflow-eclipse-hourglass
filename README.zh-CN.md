# 消失的几秒

![镜头从黄铜沙漏转向海港上空的日食，沿岸亮灯后再回到桌面](preview.gif)

[十秒无声短片](demo.mp4) · [桌面](before.png) · [食甚](example.png) · [回望](after.png) · [English](README.md)

**镜头回来时，上半只玻璃球里还剩多少沙？** 留意红宝石下方的细沙。镜头移开时，港口亮起了一排窗灯。

### 让同一束光照见两种结局

下载仓库 ZIP，解压后用现代浏览器打开 **index.html**，按 Play。网页完全离线运行。性能较低的设备可直接看 24 帧每秒的成片。

1. 按 **Eclipse** 停在第 5 秒，再按 **Hold desk**。时间不变，视角回到桌面。
2. 勾选 **Pause sand while out of view**，观察上半球里多出的沙。切回 **Follow sky**，两种状态对应同一幅日食画面。
3. 按 **Return**。分别勾选和取消暂停，用 **Save PNG** 保存两种结局。一幅仍有细沙下落，另一幅的上半球已经空了。

对照开关只扣除沙漏完全离开画面期间的 3.80 秒，从 3.14 秒到 6.94 秒。天光、船只与机位仍随影片时间前进。沙面高度按玻璃轮廓和体积近似计算，颗粒与天象经过艺术处理。

### 制作自己的对照图

在 [Teruns 双图工作室](https://teruns.com/before-after-studio?utm_source=github&utm_medium=eclipse_hourglass&utm_campaign=before-after-studio&utm_content=before-after-studio) 换入刚才保存的两张图，或用[首帧](before.png)和[末帧](after.png)。选 Side by side 并让两图完整显示，导出时保留上下两个玻璃球。工作室负责双图对照，运镜与落沙在本地网页完成。

[更多动效练习](https://github.com/Haihe2026/awesome-ai-motion-examples) · [原创分镜提示词和检查表](prompts.md)

### 研究背景

[StateFlow 基础权重](https://huggingface.co/zjuJish/StateFlow) 先行公开。作者于 2026 年 12 月 24 日 UTC [发布训练与推理代码](https://github.com/SihuiJi/StateFlow/commit/e6f146ceb5e6170eca6d3a8494f82a171f3cab97)。[项目页](https://sihuiji.github.io/StateFlow.github.io)讨论镜头外的状态变化。

本片逐帧由本仓库的原创 Canvas 代码绘制，未运行模型。两个结局用来演示镜头连续性问题，不能据此判断模型表现。仓库未引入上游代码、权重或示例。另行研究须查看[代码许可](https://github.com/SihuiJi/StateFlow/blob/main/LICENSE.md)和[模型条款](https://huggingface.co/zjuJish/StateFlow/blob/main/LICENSE)。本作品按 [MIT](LICENSE) 授权。
