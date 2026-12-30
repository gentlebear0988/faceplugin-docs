---
description: >-
  Faceplugin Face SDK — Recognition. Server Face Recognition API on port 8092
  with detect, quality, templates, 1:1 verification and 1:N identification.
icon: fingerprint
---

# Recognition

**Face recognition on your own server**: detect, quality, template extraction, 1:1 verification, and 1:N identification against a local gallery. Port **8092**. These products do **not** expose `POST /api/liveness`.

Each server product has one runtime, **`runtime.zip`**, and one Docker tag, `faceplugin/face-recognition:latest`.

* **Capabilities:** [Face SDK capabilities](../capabilities.md) (Recognition section)
* **Server:** [Server SDK](server-sdk/) — [Docker](server-sdk/face-recognition-linux-sdk.md) (`faceplugin/face-recognition`) · [Windows](server-sdk/face-recognition-windows-sdk.md)
* **Open source:** free Python samples — [Open Source](open-source-windows-and-linux/)

Mobile face recognition apps include **2D liveness on Identify** — they live under [Recognition + Liveness](../recognition-and-liveness/), not here.

For standalone anti-spoofing on the server, see [Liveness](../liveness-detection-sdk/). Run the two services side by side, or use [Recognition + Active Liveness server](../recognition-and-liveness/README.md#on-the-server) on port 8094 for active liveness.
