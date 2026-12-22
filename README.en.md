<p align="center">
  <a href="README.md">简体中文</a>　·　<strong>English</strong>
</p>

![DEFTLens · Real-time deepfake alerts for video calls](assets/cover-en.png)

<p align="center">
  <a href="https://deftlens.rtcfake-review.workers.dev/"><img src="assets/website-en.svg" height="44" alt="Website"></a>&nbsp;&nbsp;<a href="https://deftlens.rtcfake-review.workers.dev/#tour"><img src="assets/demo-en.svg" height="44" alt="Watch demo"></a>
</p>

**DEFTLens** detects possible face swaps during video calls. Stay in your usual calling app while DEFTLens analyzes the window you choose to share. If it spots a risk, it prompts you to verify the caller’s identity.

- **Run it on your device.** The other person needs no extra software.
- **Get live alerts.** A floating window shows how the score changes and alerts you to suspicious activity.
- **Review an alert.** Find it by app and time, then review the score history for the 10 seconds leading up to it.

## Detection across platforms

<p align="center">
  <img src="assets/platforms-a-en.svg" width="390" alt="Tencent Meeting, WeChat, QQ and DingTalk"><img src="assets/platforms-b-en.svg" width="390" alt="Lark, Zoom, Telegram and other platforms">
</p>

Video calling platforms encode and compress video differently. Even when the original video is identical, the detail that survives in facial textures and edges can vary across apps.

The DEFTLens team trained **a dedicated model for each of seven major platforms**. For other platforms, the team trained **a joint model** on calls from multiple apps.

## How detection works

| Technique | What it does |
| --- | --- |
| Multiple visual cues | TRACE, a lightweight detection network, examines facial texture, contour edges and frequency patterns for signs of a face swap. |
| Analysis across frames | DEFTLens tracks scores over consecutive frames to distinguish persistent changes from brief fluctuations during a head turn or camera movement. |
| On-device inference | DEFTLens locates faces, analyzes the shared window and issues alerts locally. Call frames stay on the device. |

## DEFTLens during a call

[![Live monitoring, a risk alert and the alert history](assets/screens.png)](assets/screens.png)

<p align="center"><em>Live monitoring, risk alerts and alert history.</em></p>

Monitoring pauses when an alert appears. Open the alert details to see when the score began to drop, resume monitoring or stop sharing.

## Quick start

1. **Start a call.** Get everyone’s consent and make sure the other person’s face is visible.
2. **Share the call window.** Choose the calling app in DEFTLens and authorize access to the relevant app or window when prompted.
3. **Check the score.** Return to the call and follow the chart in the floating window or desktop panel. Lower scores indicate a more suspicious picture.
4. **End sharing.** Select Stop monitoring (停止监测) when the call ends. Sharing may continue while monitoring is paused.

[Watch the walkthrough](https://deftlens.rtcfake-review.workers.dev/#tour) · [Read the FAQ in Chinese](https://deftlens.rtcfake-review.workers.dev/#guide)

## Privacy and safety

Call frames stay on your device. You can review or delete alerts locally. Share only the window you want to check.

If someone requests money, a verification code or other sensitive information, hang up and call back using a number you already trust.

## Versions and feedback

This repository hosts product information and release notes. You can watch the demo on the website without installing anything. The software distribution excludes the core source code, training code and training data.

When reporting a problem, include your device model, OS version, calling app and steps to reproduce it. Keep faces, recordings and meeting IDs private.
