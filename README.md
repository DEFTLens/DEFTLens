<p align="center">
  <strong>简体中文</strong>　·　<a href="README.en.md">English</a>
</p>

![巧镜鉴伪 DEFTLens · 视频通话中的实时深度伪造检测与预警](assets/cover.png)

<p align="center">
  <a href="https://deftlens.rtcfake-review.workers.dev/"><img src="assets/website.svg" height="44" alt="官方网站"></a>&nbsp;&nbsp;<a href="https://deftlens.rtcfake-review.workers.dev/#tour"><img src="assets/demo.svg" height="44" alt="产品演示"></a>
</p>

**巧镜鉴伪 DEFTLens** 在视频通话中实时识别疑似换脸。你可以留在熟悉的通话应用里，由 DEFTLens 在本机分析你授权共享的画面，发现风险时主动提醒你核实对方身份。

- **单端接入**　只需在接听一方的设备上运行，对方无需安装软件。
- **实时预警**　通话小窗持续显示评分变化，发现风险时弹出提醒。
- **告警回溯**　按通话平台和时间查找记录，回看告警前 10 秒的评分曲线。

## 跨平台检测

<p align="center">
  <img src="assets/platforms-a.svg" width="390" alt="腾讯会议、微信、QQ、钉钉"><img src="assets/platforms-b.svg" width="390" alt="飞书、Zoom、Telegram 和其他平台">
</p>

不同平台采用不同的视频编码和压缩方式。同一段视频经过不同平台传输后，人脸纹理和边缘细节也会发生变化。

针对这些差异，DEFTLens 为 **7 个主流平台分别训练了专属模型**。面向其他平台，团队使用多个平台的通话数据训练了**联合模型**。

## 核心技术

| 技术 | 如何识别风险 |
| --- | --- |
| 多线索检测 | TRACE 轻量检测网络结合人脸纹理、轮廓边缘和频率分布，从三个角度寻找换脸痕迹。 |
| 连续帧分析 | 结合前后多帧的评分变化，判断可疑信号是否持续，减少短暂转头或画面抖动对判断的干扰。 |
| 端侧推理 | 从共享窗口中定位人脸，在本机完成检测和预警，通话画面无需上传到服务器。 |

## 通话中的 DEFTLens

[![实时监测、风险预警与告警回溯](assets/screens.png)](assets/screens.png)

<p align="center"><em>实时监测、风险预警与告警回溯界面展示。</em></p>

收到提醒后，DEFTLens 会暂停监测。你可以打开告警详情查看评分从何时开始下降，也可以继续监测或停止共享。

## 快速上手

1. **接通视频。** 征得参与者同意后开始通话，让对方的脸清晰入镜。
2. **选择共享窗口。** 在 DEFTLens 中选择通话平台，按系统提示授权共享本次通话的应用或窗口。
3. **查看监测结果。** 切回通话，在小窗或桌面面板查看评分曲线。分数越低，当前画面越可疑。
4. **结束共享。** 通话结束时选择「停止监测」。暂停监测期间，系统共享仍可能继续。

[观看产品演示](https://deftlens.rtcfake-review.workers.dev/#tour) · [查看常见问题](https://deftlens.rtcfake-review.workers.dev/#guide)

## 隐私与安全

通话画面在本机处理。告警记录可以在设备上查看和删除。请只共享需要检测的窗口。

如果对方要求转账、提供验证码或透露敏感信息，请先挂断，再通过已知号码回拨核实身份。

## 版本与反馈

本仓库用于产品介绍与版本发布。当前可直接在官网观看演示，无需安装。核心源码、训练代码和训练数据不随软件分发。

反馈问题时，请注明设备型号、系统版本、通话平台和复现步骤，避免公开人脸、通话录像和会议号。
