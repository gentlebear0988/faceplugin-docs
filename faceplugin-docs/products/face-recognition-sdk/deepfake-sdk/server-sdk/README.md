---
description: >-
  Faceplugin Face Deepfake HTTP API for Linux and Windows. POST /api/deepfake
  on port 8095. Face Liveness SDK. Fake when fake_score is strictly above 0.5.
icon: server
---

# Server

`POST /api/deepfake` (alias `POST /api/check_deepfake`). One RGB JPEG. A face is not required.

Success `data`:

```json
{ "fake_score": 0.999991, "fake": true, "threshold": 0.5 }
```

`fake` is true when `fake_score` is strictly above `0.5`.

Typical order: `GET /api/machinecode` → send the machine code → `POST /api/activate` → `POST /api/deepfake`. Default port **8095**. Gradio demo on **9095**.

The process loads the Face Liveness SDK. `det.fpx` loads at init. `deepfake.fpx` loads on the first call. Both are in the product `runtime.zip`.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td></td><td><strong>Linux</strong></td><td><code>docker pull faceplugin/face-deepfake:latest</code>, or native Linux. Port 8095.</td><td><a href="deepfake-linux-sdk.md">deepfake-linux-sdk.md</a></td></tr><tr><td></td><td><strong>Windows</strong></td><td>python app.py. Port 8095.</td><td><a href="deepfake-windows-sdk.md">deepfake-windows-sdk.md</a></td></tr></tbody></table>
