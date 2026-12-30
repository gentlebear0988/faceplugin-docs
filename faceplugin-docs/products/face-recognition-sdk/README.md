---
description: >-
  The Faceplugin Face SDK brings offline face recognition, standalone face
  liveness detection and combined recognition + liveness to your mobile apps and
  servers.
icon: face-viewfinder
---

# Face Recognition SDK

All processing runs on the device or on your own server, never in Faceplugin's cloud, so face data stays under your control.

Faceplugin's face recognition algorithm (**faceplugin-000**) is independently tested by NIST in the [**FRTE 1:1 Verification**](https://pages.nist.gov/frvt/html/frvt11.html) benchmark (formerly FRVT). See the [NIST report card](https://face.nist.gov/frte/reportcards/11/faceplugin_000.html) and the results summary below. Server APIs run on **port 8092** (recognition) and **port 8093** (standalone liveness).

### NIST FRTE 1:1 Face Recognition Accuracy

The face recognition engine in the Face SDK was submitted to the U.S. **National Institute of Standards and Technology (NIST)** for its **Face Recognition Technology Evaluation (FRTE) 1:1 Verification** benchmark, previously known as **FRVT**. NIST tests submitted algorithms independently, on its own sequestered image datasets, and publishes a report card for each one.

|                       |                                                                                                   |
| --------------------- | ------------------------------------------------------------------------------------------------- |
| **Algorithm**         | faceplugin-000                                                                                    |
| **Evaluation**        | NIST FRTE 1:1 Verification (formerly FRVT 1:1)                                                    |
| **Submitted to NIST** | Oct 15, 2026                                                                                      |
| **Report card**       | [faceplugin\_000 on face.nist.gov](https://face.nist.gov/frte/reportcards/11/faceplugin_000.html) |

{% hint style="info" %}
NIST does not endorse any product. Results apply to the algorithm version submitted for testing.
{% endhint %}

### Three Ways to Use the Face SDK

* [**Recognition**](recognition/) — server API on **8092** (`faceplugin/face-recognition`) with 1:1 verification and 1:N identification.
* [**Liveness**](liveness-detection-sdk/) — standalone face presentation attack detection (PAD) with no face matching: passive and active on mobile, passive on servers on port 8093.
* [**Recognition + Liveness**](recognition-and-liveness/) — both together: on-device in the mobile SDK, or on a server with active liveness on port **8094**. **Recommended for eKYC**.

```mermaid
flowchart LR
  Camera --> Detect
  Detect --> Liveness2D
  Liveness2D --> Embedding
  Embedding --> Identify
  Identify --> Result
```

### Face SDK Features

✅ Face Detection

✅ Face Landmark Detection

✅ Face Template Extraction

✅ Face Template Matching

✅ 1:N Identify (live camera on mobile, gallery search on the server)

✅ Liveness Detection (passive 2D on mobile Identify)

✅ Pose Estimation

✅ On-premise Face Recognition API (port **8092**)

### Choose a Face SDK Mode

Start with [Capabilities](capabilities.md), for an overview, then open the mode you need.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td></td><td><strong>Capabilities</strong></td><td>Recognition, liveness, and recognition + liveness in one place.</td><td><a href="capabilities.md">capabilities.md</a></td></tr><tr><td></td><td><strong>Recognition</strong></td><td>Server with 1:1 and 1:N matching (no /api/liveness).</td><td><a href="recognition/">recognition</a></td></tr><tr><td></td><td><strong>Liveness</strong></td><td>Standalone face anti-spoofing: passive and active on mobile, passive on port 8093.</td><td><a href="liveness-detection-sdk/">liveness-detection-sdk</a></td></tr><tr><td></td><td><strong>Recognition + Liveness</strong></td><td>Mobile SDK, plus an active-liveness server — recommended for eKYC.</td><td><a href="recognition-and-liveness/">recognition-and-liveness</a></td></tr></tbody></table>

### How to Call the Face Recognition SDK

#### Mobile (Android, iOS, Flutter, React Native, Ionic)

1. Set the license activation.
2. Initialize the SDK.
3. Detect faces and extract face templates.
4. Store templates in your own database.
5. Compare faces with `similarity`, or use VideoWorker for live 1:N identification.

**Default thresholds:** Identify **0.80**, Liveness **0.5**, head pose **±20°**. The low-level VideoWorker call defaults to **0.67** when you pass no threshold.

#### Server (Linux / Docker and Windows)

1. `GET /api/machinecode`: get the machine code for your license request.
2. `POST /api/activate`: activate the license.
3. `POST /api/detect`, `POST /api/match` or `POST /api/similarity`: detect faces and compare them 1:1.
4. `POST /api/persons`, then `POST /api/identify`: enroll people and search them 1:N.

> **Note:** The gallery is stored on your own server. You can also keep templates in your own database and compare them with `/api/similarity`.

### Face Recognition Use Cases

* **Access control:** enroll face templates, then run live 1:N identification at doors and gates.
* **Time and attendance:** enroll staff once, then match camera frames against your own database.
* **Face login for apps:** 1:1 selfie match against a stored template with `similarity` or `POST /api/match`.
* **eKYC selfie-to-ID match:** compare the portrait from an ID document with a live selfie, optionally together with the ID Document SDK and Face Liveness.
* **Fraud detection:** run still-image detection, matching and 1:N searches on your own server (port 8092).

### Frequently Asked Questions

**Does the Faceplugin face recognition SDK work offline?**

Yes. After you activate it with a license key, face matching works with no internet connection.

**Is face liveness detection included?**

Mobile Identify includes passive 2D liveness. In the demo apps this check is **off by default**; turn it on in **Settings**. For standalone anti-spoofing, use the Face Liveness SDK. On a server, run Face Liveness on port 8093 beside Face Recognition, or use the Recognition + Active Liveness server on port 8094.

**Is there a face recognition API?**

Yes. The face recognition API runs on port 8092 on Linux (Docker) and Windows. See the Recognition and Recognition + Liveness guides for setup.

**Does the server support 1:N face identification?**

Yes. Enroll people with `POST /api/persons`, then search the local gallery with `POST /api/identify` on port 8092. Linux/Docker and Windows both support it. The mobile SDKs also run live 1:N identification on the device.

**Has Faceplugin's face recognition been tested by NIST?**

Yes. Faceplugin's algorithm, faceplugin-000, is evaluated in NIST's FRTE 1:1 Verification benchmark (formerly FRVT). The full results are on its [NIST report card](https://face.nist.gov/frte/reportcards/11/faceplugin_000.html).

**What are the default face match and liveness thresholds?**

On mobile, 0.80 for Identify and 0.5 for Liveness. The low-level VideoWorker call defaults to 0.67 when you pass no threshold. On the server, the 1:N gallery defaults to 0.81.

### Related documentation

* [Capabilities](capabilities.md) · [Recognition](recognition/) · [Liveness](liveness-detection-sdk/) · [Recognition + Liveness](recognition-and-liveness/) · [ID Document SDK](../id-document-recognition-sdk/)
* [Request a License](../../help/request-a-license-and-support.md) · [Try it](../../getting-started/try-it.md) · [FAQ](../../help/resources/faq.md) · [Glossary](../../help/resources/glossary.md)
* [Combining products (eKYC)](../../getting-started/choose-a-product.md) · [SDK comparison](../../help/comparisons/)
* [Status codes](../../help/resources/status-codes.md)
