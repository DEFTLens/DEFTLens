<p align="center">
  <a href="README.md">简体中文</a>　·　<strong>English</strong>
</p>

![DEFTLens — Real-time deepfake alerts for video calls](assets/cover-en.png)

<p align="center">
  <a href="https://deftlens.rtcfake-review.workers.dev/"><img src="assets/website-en.svg" height="36" alt="Website"></a>　<a href="https://deftlens.rtcfake-review.workers.dev/#tour"><img src="assets/demo-en.svg" height="36" alt="Watch demo"></a>
</p>

**DEFTLens** detects possible face swaps during video calls. Share the call window on your own device. The other person needs no extra software. If DEFTLens flags a risk, it alerts you and shows how the score changed in the 10 seconds before the alert.

## From a live call to an alert

[![Android screens showing live monitoring, an alert and the alert history. Open the full-size image.](assets/screens.png)](assets/screens.png)

*The banner and screenshots show Android 0.3.6 with simulated scores, times and charts. The 94.6% and 11.0% values illustrate scores for two sample views. They do not measure detection accuracy.*

1. **During the call**, check the result and the score history in a floating window without leaving the call.
2. **When an alert appears**, monitoring pauses. Verify the caller’s identity, review the alert, resume monitoring or stop sharing.
3. **After the call**, use the app name and time to find an alert and review the scores leading up to it.

## How detection works

| During a call | How DEFTLens responds |
| --- | --- |
| The other person uses their usual calling app | DEFTLens analyzes the shared window on the receiving device. The current Android version uses the same on-device model across calling apps. |
| A head turn or video compression affects the score | DEFTLens considers scores across consecutive frames to limit the influence of a single fluctuation. |
| The picture freezes | On Android, the chart stays visible and “Last result” (上次结果) identifies the most recent valid assessment. |
| A face is partly covered | Optional occlusion assistance (遮挡增强检测) looks for the face near its previous position. It is off by default. |

## Platforms and availability

- **Android** requires Android 14 or later on an ARM64 phone with hardware-backed key attestation. Share the calling app and check the floating window.
- **Windows** supports Windows 10 and 11 on x64 PCs. Select the call window and check the always-on-top panel.

[Watch the demo](https://deftlens.rtcfake-review.workers.dev/#tour) on the website without installing anything. Android and Windows downloads are currently unavailable.

## Android quick start

1. Get everyone’s consent before monitoring. For a first test, try a one-to-one Tencent Meeting call with the other person’s face clearly visible.
2. Choose the calling app in DEFTLens. Enable the floating window (通话小窗) and risk notifications (风险通知) as needed. First use requires online device verification.
3. Tap Start monitoring (开始监测). In the Android prompt, select the calling app and return to your call. If DEFTLens is waiting for a face, check that you shared the right window and the face is visible.
4. Tap Stop monitoring (停止监测) when the call ends. Screen sharing may continue while monitoring is paused.

<details>
<summary><strong>What does the authenticity score (真实概率) mean?</strong></summary>

A lower score means the model finds the picture more suspicious. Poor lighting, occlusion, sudden movements and video compression can affect the score. Even a high score cannot confirm the caller’s identity.

</details>

## Privacy and safety

- **Video stays on your device.** During initial activation, the Android app verifies its signature and device key attestation online. It processes call frames locally and sends no frames to the activation service.
- **You control alert history.** Android saves the time, calling app, scores and chart for each alert without storing call images. Delete individual alerts or clear the history.
- **Verify sensitive requests independently.** False alarms and missed detections are possible. If someone asks for money or a verification code, hang up and call back using a number you already trust.

## Versions and feedback

This repository provides product information and public release notes. It does not include the core source code, training code or training data.

[Read the FAQ in Chinese](https://deftlens.rtcfake-review.workers.dev/#guide) · When reporting an issue, include your device model, OS version, calling app and steps to reproduce it. Keep faces, call recordings and meeting IDs private.
