---
description: >-
  Faceplugin Face Deepfake API for Linux. Face Liveness SDK. POST /api/deepfake
  on port 8095. Fake when fake_score is strictly above 0.5.
icon: linux
---

# Linux

On-premise **Face Deepfake HTTP API** for Linux. Default port **8095**. The library is `libFaceLivenessSDK.so`.

Score **one RGB JPEG**, whole frame. A face does not have to be present. `fake_score` **strictly above 0.5** → `fake: true`. At or below 0.5 → `fake: false`.

This app does not expose `/api/liveness`. Presentation-attack liveness stays on [Face Liveness Linux](../../liveness-detection-sdk/server-sdk/liveness-detection-linux-sdk.md) port **8093**.

### Setup

{% stepper %}
{% step %}
#### Put the Face Liveness runtime in `lib/cpu/`

Use the same CPU runtime as Face Liveness, and add `fpmodels/deepfake.fpx`.

```text
Face-Deepfake-Linux/
└── lib/cpu/
        ├── libFaceLivenessSDK.so
        ├── libonnxruntime.so
        ├── libonnxruntime_providers_shared.so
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

Native:

```bash
python3 app.py
```

Or build the image (it refuses a plain `docker run`; the same three flags as Face Liveness are required):

```bash
sudo docker compose up --build -d
```

API: `http://127.0.0.1:8095`. Gradio: `python3 demo.py` → `http://127.0.0.1:9095`.
{% endstep %}

{% step %}
#### Activate, then score

A **Liveness only** or **Recognition + Liveness** key is required.

```bash
curl -s -X POST http://127.0.0.1:8095/api/deepfake \
  -H "Content-Type: application/json" \
  -d '{"image":"<base64-jpeg>"}'
```

```json
{ "success": true, "code": 0, "message": "OK",
  "data": { "fake_score": 0.999991, "fake": true, "threshold": 0.5 } }
```
{% endstep %}
{% endstepper %}
