---
description: >-
  Faceplugin Face Deepfake API for Windows. Face Liveness SDK. POST /api/deepfake
  on port 8095. Fake when fake_score is strictly above 0.5.
icon: windows
---

# Windows

On-premise **Face Deepfake HTTP API** for Windows. Default port **8095**. The library is `FaceLivenessSDK.dll`.

Score **one RGB JPEG**, whole frame. A face does not have to be present. `fake_score` **strictly above 0.5** → `fake: true`.

This app does not expose `/api/liveness`. Presentation-attack liveness stays on [Face Liveness Windows](../../liveness-detection-sdk/server-sdk/liveness-detection-windows-sdk.md) port **8093**.

### Setup

{% stepper %}
{% step %}
#### Put the Face Liveness runtime in `lib\cpu\`

Use the same CPU runtime as Face Liveness, and add `fpmodels\deepfake.fpx`.

```text
Face-Deepfake-Windows/
└── lib/cpu/
        ├── FaceLivenessSDK.dll
        ├── onnxruntime.dll
        ├── onnxruntime_providers_shared.dll
        └── fpmodels/
                ├── det.fpx
                ├── lmk.fpx
                ├── live.fpx
                └── deepfake.fpx
```

`det.fpx`, `lmk.fpx`, and `live.fpx` load at init. `deepfake.fpx` loads on the first deepfake call.
{% endstep %}

{% step %}
#### Start the API

```bat
python app.py
```

API: `http://127.0.0.1:8095`. Gradio: `python demo.py` → `http://127.0.0.1:9095`.
{% endstep %}

{% step %}
#### Activate, then score

A **Liveness only** or **Recognition + Liveness** key is required.

```bat
curl -s -X POST http://127.0.0.1:8095/api/deepfake -H "Content-Type: application/json" -d "{\"image\":\"<base64-jpeg>\"}"
```

```json
{ "success": true, "code": 0, "message": "OK",
  "data": { "fake_score": 0.999991, "fake": true, "threshold": 0.5 } }
```
{% endstep %}
{% endstepper %}
