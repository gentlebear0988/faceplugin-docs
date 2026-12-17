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
#### Pull and run the Docker image

```
sudo docker pull faceplugin/face-deepfake:latest
sudo docker run -d --name faceplugin-face-deepfake \
  --shm-size=2gb --privileged \
  -p 8095:8095 \
  -v /etc/machine-id:/etc/machine-id:ro \
  faceplugin/face-deepfake:latest
```

{% hint style="warning" %}
**All three flags are mandatory.** The image refuses a plain `docker run`. On start-up it checks that `/etc/machine-id` is a bind mount, that `/dev/shm` is at least ~1.9 GB, and that `CAP_SYS_ADMIN` is set — and exits with an error if any is missing. Without the mount the licence would bind to the container's own machine id rather than the host's.

This means the image expects a **Linux host**, or a Linux VM that can satisfy those three conditions. Dropping the `/etc/machine-id` mount on Docker Desktop does not work around the check; the container exits.
{% endhint %}

A native run, or `docker compose up --build`, needs [runtime.zip](https://github.com/Faceplugin-ltd/FaceDeepfakeDetection-Docker/releases/tag/latest) extracted directly into `lib/cpu/`. The published image already contains it.

```text
FaceDeepfakeDetection-Docker/
└── lib/cpu/
        ├── libFaceLivenessSDK.so
        ├── libonnxruntime.so
        ├── libonnxruntime_providers_shared.so
        └── fpmodels/
                ├── det.fpx
                └── deepfake.fpx
```

`det.fpx` loads at init. `deepfake.fpx` loads on the first deepfake call.
{% endstep %}

{% step %}
#### Start the API

Native:

```bash
python3 app.py
```

Or, after `lib/cpu/` is filled, build locally:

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
