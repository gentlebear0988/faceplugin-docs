---
description: >-
  Faceplugin Face SDK — Recognition + Liveness. On-device enroll, 1:N Identify
  and passive 2D liveness for Android, iOS, Flutter, React Native, .NET MAUI and
  Ionic.
icon: layer-group
---

# Recognition + Liveness

**Face recognition and liveness together, on the device.** Enroll a person, run **1:N Identify** against everyone enrolled, and check **passive 2D liveness** in the same pass — all without a server. In the demo apps this check is **off by default**; turn it on in **Settings**.

The combined product runs **on the device**. See [Mobile SDK](mobile-sdk/) for Android, iOS, Flutter, React Native, .NET MAUI, Ionic Capacitor and Ionic Cordova.

### On the server

For matching plus **passive** liveness, run the two server products side by side:

* [Recognition](../recognition/) — Windows or Docker, for detect, quality, templates, 1:1 verification and 1:N identification.
* [Liveness](../liveness-detection-sdk/) — Windows or Docker, for passive anti-spoofing, as its own service.

For **active** liveness on a server, use **Recognition + Active Liveness**. The server issues a challenge (circle your head, then blink), the browser records it, and the server checks the video. It also offers passive liveness and 1:1 matching. It has **no** 1:N gallery.

| | |
| --- | --- |
| **Repositories** | [Docker](https://github.com/Faceplugin-ltd/FaceRecognition-ActiveLiveness-Docker) · [Windows](https://github.com/Faceplugin-ltd/FaceRecognition-ActiveLiveness-Windows) |
| **Image** | `faceplugin/face-recognition-liveness-sdk:latest` |
| **Port** | **8094**, HTTPS with a self-signed certificate by default |
| **Main routes** | `POST /api/v1/liveness/session` · `POST /api/v1/liveness/session/{id}/verify` · `POST /api/v1/liveness` · `POST /api/v1/match` |
| **License** | A key that covers both recognition and liveness |

```bash
sudo docker run -d --name faceplugin-face-recognition-liveness \
  --shm-size=2gb \
  -p 8094:8094 \
  -v /etc/machine-id:/etc/machine-id:ro \
  faceplugin/face-recognition-liveness-sdk:latest
```

Both flags are mandatory, as for the other face images, so it needs a Linux host.

{% hint style="warning" %}
Always send the **recorded video** to `verify`. Without one, the server falls back to still frames and data reported by the browser, which is a much weaker check. The API has no built-in authentication, so keep it behind your own backend.
{% endhint %}

**Capabilities:** [Face SDK capabilities](../capabilities.md) · **Deployment:** [Deploy and host](../../../integration/deploy-and-host/architecture.md).
