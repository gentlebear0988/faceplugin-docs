---
description: >-
  Faceplugin server architecture: one product per service, HTTP vs sdk.py, and
  what you store in your own systems.
icon: sitemap
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Architecture

Faceplugin ships product SDKs you combine in **your** mobile app or backend.

Faceplugin does **not** ship one all-in-one identity-verification app.

### One product per service

Face recognition and face liveness are **separate server products**. For face work on a server, run both and call them from your backend:

| Need                                 | Run                                                                                                                                                    | Notes                                                                           |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| Face match + face PAD                | [Face Recognition](../../products/face-recognition-sdk/recognition/server-sdk/) on **8092** (`faceplugin/face-recognition`) **and** [Face Liveness](../../products/face-recognition-sdk/liveness-detection-sdk/server-sdk/) on **8093** | Two processes, each with its own runtime folder                                 |
| Face match + face PAD on a phone     | [Face Recognition + Liveness Mobile](../../products/face-recognition-sdk/recognition-and-liveness/mobile-sdk/)                                         | One SDK, both on the device, no server at all                                   |
| Document OCR + document authenticity | [Document Reader](../../products/id-document-recognition-sdk/recognition-and-liveness/) on **8082** with a Liveness-capable license                     | One product covers both                                                         |

Use standalone [Face Liveness](../../products/face-recognition-sdk/liveness-detection-sdk/) (**8093**) or [ID Document Liveness](../../products/id-document-recognition-sdk/id-document-liveness-sdk/) (**8084**) when you want **anti-spoofing without** matching or OCR.

### Typical eKYC flow

**eKYC** means electronic know-your-customer / digital identity onboarding.

```mermaid
flowchart LR
  ID[ID capture] --> OCR[OCR and MRZ]
  OCR --> DocAuth[Document authenticity]
  DocAuth --> Selfie[Selfie]
  Selfie --> FaceCombined[Face match + liveness]
```

| Step                                           | Recommended product                                                                                                        |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Read the ID + check it is real                 | [ID Document Recognition + Liveness](../../products/id-document-recognition-sdk/recognition-and-liveness/) (port **8082**) |
| Check the selfie is live and match to ID photo | [Face Recognition](../../products/face-recognition-sdk/recognition/) (**8092**) and [Face Liveness](../../products/face-recognition-sdk/liveness-detection-sdk/) (**8093**), or [Recognition + Active Liveness server](../../products/face-recognition-sdk/recognition-and-liveness/README.md#on-the-server) (**8094**) |

You own the final pass / fail decision. The SDKs return scores and fields. They do not decide your business outcome.

### Recommended topology

Run **one process or container per product**. For documents, use the combined Document Reader. For faces, run Face Recognition and Face Liveness side by side.

```mermaid
flowchart TB
  subgraph customers [Your systems]
    MobileApp[Mobile or web app]
    Backend[Your backend]
  end
  subgraph faceplugin [Faceplugin on your infra]
    Doc8082[Document Reader :8082]
    Face8092[Face Recognition :8092]
    Live8093[Face Liveness :8093]
  end
  MobileApp --> Backend
  Backend --> Doc8082
  Backend --> Face8092
  Backend --> Live8093
```

Call the servers from your backend, not directly from a phone or browser: they have no built-in authentication.

Add the authenticity-only Document Liveness service (**8084**) only if you intentionally split document checks.

### One runtime per server

Each product is its **own** process or container. Each has its own `lib/cpu/` (or Hub image that already includes the runtime).

You do **not** install Document and Face into one App tree. To use both, run **two servers** (for example Document on **8082** and Face Recognition on **8092**) and call both from your backend.

```
document-reader/          face-recognition/
  lib/cpu/   ← Document     lib/cpu/   ← Face only
  app.py                    app.py
```

{% hint style="danger" %}
Do **not** dump a second product’s runtime into another product’s `lib/cpu/`. OpenCV, OpenSSL, and ONNX builds differ; files overwrite each other and the process can crash or return wrong scores. Keep one release runtime per App / container.
{% endhint %}

On mobile, **Recognition + Liveness** is one SDK that does both on the device. On a server, run Face Recognition and Face Liveness as two services, each with its own runtime folder. If you need **active** liveness on a server, use [Recognition + Active Liveness server](../../products/face-recognition-sdk/recognition-and-liveness/README.md#on-the-server) on port **8094**. It has no 1:N gallery.

### Who owns what

| You own                              | Faceplugin SDK owns                                |
| ------------------------------------ | -------------------------------------------------- |
| Gallery backup, retention and access | Face detect, quality, templates, 1:1 match, 1:N identify |
| Document JSON storage and PII policy | OCR, MRZ, barcode, document authenticity scores    |
| Orchestration and business decisions | Face liveness / PAD score                          |
| TLS, reverse proxy, network access   | Engine processing inside your process or container |
| License request and key storage      | Offline activate after you install the key         |

A **template** is a face feature vector. The Face Recognition server keeps templates in a local gallery on your machine and searches it with `POST /api/identify`. You can instead store templates in **your** database and compare them with `/api/similarity`. See [Face Recognition HTTP API](../http-api/face-recognition.md).

### Two ways to integrate on a server

#### Option A — HTTP sidecar

Run `app.py` or the Docker image. Call it from any language.

```
Your backend  →  HTTP API  →  sdk.py  →  lib/cpu
```

Use this when several services need the engine, or when your backend is not Python.

#### Option B — In-process Python

Import `sdk.py` on the **same** host as `lib/cpu/` (or inside the container).

```
Your Python process  →  sdk.py  →  lib/cpu
```

Use this when you want fewer network hops and you already run Python next to the runtime.

**Gradio** (`demo` / `demo.py`) is a local UI for testing. Do not ship it in production. See [Production deployment](production-deployment.md).

### Mobile multi-SDK note

On mobile, keep each product’s AAR or frameworks separate. Request one license **per** application id **per** product. Call one engine at a time.

Face Liveness ships for Android, iOS, Flutter, React Native, .NET MAUI, Ionic Capacitor and Ionic Cordova. See the [Face Liveness Mobile SDK](../../products/face-recognition-sdk/liveness-detection-sdk/mobile-sdk/). Use it when you need anti-spoofing without matching, and Face Recognition + Liveness when you need both.

### Related documentation

* [Hosting requirements](hosting-requirements.md) · [Production deployment](production-deployment.md) · [HTTP API](../http-api/) · [Choose a product](../../getting-started/choose-a-product.md)
