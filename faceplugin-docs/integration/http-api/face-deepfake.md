---
description: >-
  Faceplugin Face Deepfake HTTP API. POST /api/deepfake on port 8095. Face
  Liveness SDK. Fake when fake_score is strictly above 0.5. A face is not
  required.
icon: user-shield
---

# Face Deepfake

This API scores **one RGB JPEG** for deepfake. The score is whole-frame. A face does not have to be in the photo.

It uses the **Face Liveness SDK** and runs as its own app. Default port **8095**. CPU only.

`fake` is true when `fake_score` is strictly above **0.5**.

Presentation-attack liveness is a different service on port **8093** — see [`POST /api/liveness`](face-liveness.md). This app does not expose that route.

A **Liveness only** or **Recognition + Liveness** license is required. A recognition-only key does not unlock deepfake.

Install and run: [Face Deepfake Linux](../../products/face-recognition-sdk/deepfake-sdk/server-sdk/deepfake-linux-sdk.md) · [Face Deepfake Windows](../../products/face-recognition-sdk/deepfake-sdk/server-sdk/deepfake-windows-sdk.md).

### Try it

```bash
curl -s -X POST http://127.0.0.1:8095/api/deepfake \
  -H 'Content-Type: application/json' \
  -d "{\"image\":\"$(base64 -w0 face.jpg)\"}"
```

### `POST /api/deepfake`

Alias: `POST /api/check_deepfake`.

```json
{ "image": "<BASE64-JPEG>" }
```

Multipart field `image` (alias `file`) is accepted too.

Success (the native JSON is passed through):

```json
{
  "success": true,
  "code": 0,
  "message": "OK",
  "data": { "fake_score": 0.999991, "fake": true, "threshold": 0.5 }
}
```

| Field | Meaning |
| ----- | ------- |
| `fake_score` | Whole-frame score |
| `threshold` | `0.5`. Fake when the score is strictly above this |
| `fake` | `true` when `fake_score` > `0.5` |
