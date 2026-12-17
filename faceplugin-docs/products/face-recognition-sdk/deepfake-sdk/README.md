---
description: >-
  Faceplugin Face Deepfake for Linux and Windows. Whole-frame score on port
  8095. The library is the Face Liveness SDK. Fake when the score is strictly
  above 0.5.
icon: user-shield
---

# Deepfake

Face Deepfake scores **one RGB image** and returns a whole-frame fake score. A face does not have to be in the photo. **Fake** when `fake_score` is strictly above **0.5**.

The app uses the **Face Liveness SDK** (`libFaceLivenessSDK.so` on Linux, `FaceLivenessSDK.dll` on Windows). It does not run the liveness check. A **Liveness only** or **Recognition + Liveness** license unlocks it. A recognition-only key does not.

`det.fpx` loads when the SDK starts. `deepfake.fpx` loads on the first deepfake call. Download both in `runtime.zip` from the product release.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td></td><td><strong>Linux</strong></td><td>Docker or native Linux. HTTP on port 8095.</td><td><a href="server-sdk/deepfake-linux-sdk.md">deepfake-linux-sdk.md</a></td></tr><tr><td></td><td><strong>Windows</strong></td><td>HTTP on port 8095. No Docker.</td><td><a href="server-sdk/deepfake-windows-sdk.md">deepfake-windows-sdk.md</a></td></tr></tbody></table>

Presentation-attack liveness (printed photo, screen, mask) stays on [Face Liveness](../liveness-detection-sdk/) port **8093**.
