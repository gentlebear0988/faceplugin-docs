---
description: >-
  Release history for Faceplugin Face Recognition, Face Liveness, and ID
  Document SDKs. Check each public GitHub repository and Docker Hub for the
  latest tags.
icon: clock-rotate-left
---

# Changelog

Published release notes for Faceplugin SDKs will be listed here.

### Documentation

* **No `--privileged` for Linux Docker** — the Face Recognition, Face Liveness, Face Deepfake and ID Document images run with `--shm-size=2gb` and the host `/etc/machine-id` mount only. The machine code is unchanged, so existing licence keys keep working.
* **Mobile detect options** — Face Recognition Android / iOS Engine API documents detector controls on `DetectOptions` / `FaceRecognitionDetectOptions` (`patchMode`, `patchSize`, `detectionThreshold`, `maxFaces`, `keepPartialFaces`) with Luxand FaceSDK defaults (`fast`, `640`, `0.64`, `100`, trim edge faces).
* **HTTP API hub** — shared and per-product endpoint reference under [HTTP API](../../integration/http-api/)
* **Deploy and host** — [Architecture](../../integration/deploy-and-host/architecture.md), [Hosting requirements](../../integration/deploy-and-host/hosting-requirements.md), [Production deployment](../../integration/deploy-and-host/production-deployment.md)
* **1:N identification on the server** — Face Recognition for Docker and Windows includes a local gallery, with `POST /api/identify` and `/api/persons`. See [Face Recognition HTTP API](../../integration/http-api/face-recognition.md).
* **Recognition + Active Liveness server** — active liveness checked from a recorded video, on port **8094**. See [Recognition + Liveness](../../products/face-recognition-sdk/recognition-and-liveness/README.md#on-the-server).
* **Separate recognition and passive-liveness servers** — the older combined package on port 8092 is gone. Run [Face Recognition](../../products/face-recognition-sdk/recognition/server-sdk/) on **8092** and [Face Liveness](../../products/face-recognition-sdk/liveness-detection-sdk/server-sdk/) on **8093** as two services.
* **Face Liveness server ports moved** — the API is now **8093** (was 8084) and the Gradio demo **9093** (was 9004). Set `PORT` / `FACESDK_PORT` if you need the old numbers.
* **ID Document Liveness ports corrected** — the API port is **8084** and the Gradio demo is **9084**. Earlier versions of these docs listed 8086 and 9006.
* **Active liveness on mobile** — the Face Liveness mobile SDK adds an active mode: an anti-spoofing gate, then a shuffled challenge sequence (blink, smile, turn left/right, look up/down, move closer). The Face Liveness server SDKs stay passive only.
* **Face Liveness covers nine platforms** — Android, iOS, Flutter, React Native, Ionic Capacitor, Ionic Cordova and .NET MAUI on mobile, plus Windows and Linux/Docker on the server.
* **New mobile liveness engine** — the mobile SDK now uses the Face Recognition engine build (`facerecognitionsdk.aar` / `facerecognitionsdk.framework` with the `FacePluginSDK`, `FacePlugin` and `FaceDetect` xcframeworks) in place of the retired `facelivenessdk`.
* **One recognition runtime** — the Face Recognition server ships as `faceplugin/face-recognition:latest`, and as `runtime.zip` on the Windows and Docker release pages.
* **Face SDK runtimes come from GitHub Releases** — the mobile engines and the server runtime packs are attached to each repository's release instead of a shared drive. ID Document SDK runtimes are still on Google Drive.
* **.NET MAUI joins the mobile line-up** — see [.NET MAUI](../../products/face-recognition-sdk/recognition-and-liveness/mobile-sdk/face-recognition-dot-net-maui-sdk.md).
* **Open source** — [Face Recognition](../../products/face-recognition-sdk/recognition/open-source-windows-and-linux/) now covers the Python, JavaScript, React and Vue SDKs, and [Face Liveness Detection](../../products/face-recognition-sdk/liveness-detection-sdk/open-source-face-liveness-detection-sdk.md) has a free MIT-0 SDK of its own.

Until dated product release entries appear on this page, use:

* The **Releases** tab on each [public GitHub repository](https://github.com/Faceplugin-ltd)
* Docker Hub tags such as `latest` under [hub.docker.com/u/faceplugin](https://hub.docker.com/u/faceplugin)

### Related documentation

* [Choose a product](../../getting-started/choose-a-product.md) · [HTTP API](../../integration/http-api/) · [Deploy and host](../../integration/deploy-and-host/)
* [Request a License](../request-a-license-and-support.md) · [Glossary](glossary.md)
