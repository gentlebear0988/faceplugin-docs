---
description: >-
  Faceplugin Face Liveness Detection SDK and anti-spoofing. On-premise passive
  and active liveness for Android, iOS, Flutter, React Native, .NET MAUI, Ionic,
  Windows and Docker. POST /api/liveness on port 8093.
icon: user-shield
---

# Liveness

### Overview

**Faceplugin Face Liveness Detection SDK** is an on-premise **face anti-spoofing** / presentation-attack detection (PAD) engine. It answers: is a **live person** in front of the camera, or a printout, phone screen, or 3D mask?

**What it can do:** [Face SDK capabilities](../capabilities.md) (Liveness section) — passive anti-spoofing, mobile vs server, and when to use it versus Face Recognition Identify.

The SDK runs liveness **two ways**, and the mobile demo apps ship both:

* **Passive** — the engine scores a single frame. Nothing is asked of the user.
* **Active** — the face is scored for spoofing **first**, and only a face that clears that gate is asked for a short, shuffled sequence of actions (blink, smile, turn your head). A recorded video cannot answer a sequence it has never seen, so the two together are the stronger check against replay.

In this product, active liveness is **mobile only**; for a server, see [Recognition + Active Liveness server](../recognition-and-liveness/README.md#on-the-server). The Windows and Linux Face Liveness servers score one JPEG and are **passive only** — there is no challenge sequence over HTTP.

{% hint style="info" %}
Active liveness used to live in separate `Active-Liveness-Detection-*` demos on GitHub. It is now part of this product, built into every mobile SDK below. The passive 2D liveness inside Face Recognition Identify is still a different thing — see [Recognition + Liveness](../recognition-and-liveness/).
{% endhint %}

### Evaluation results

Internal PAD evaluation following **ISO/IEC 30107-3**, passive mode at the default threshold of **0.5**, against four presentation attack instrument (PAI) species: printed photo, screen replay (photo), screen replay (video), and a painted 3D resin mask.

| Measure | Phone (on-device SDK) | Server (HTTP API) |
| ------- | --------------------- | ----------------- |
| **BPCER** — a real face rejected | **3.3%** | **3.3%** |
| **APCER** — an attack accepted as a real face | **0%** | **0%** |

Read the two rows together. At the default threshold the engine accepted **no attack presentation** on either platform (**APCER 0%**), and it paid for that on the bona fide side: **BPCER 3.3%** of genuine presentations were rejected.

**Both rates follow the threshold.** Leave it at 0.5 when an accepted attack is the expensive outcome. Lower it when a refused genuine user is — and expect APCER to rise as BPCER falls. On mobile you can often reduce bona fide rejections by raising the capture bar: better framing, a brighter prompt, a retry on a poor frame.

{% hint style="info" %}
This is an **internal FacePlugin QA evaluation**, not an independent laboratory result. A 0% APCER means *no acceptance was observed* among the attack presentations in this run, not that the rate is proven zero. Ask Faceplugin for the full PAD evaluation report, or for a run at your own threshold on the devices you plan to ship.
{% endhint %}

This SDK is **standalone**. It does **not** enroll people or run 1:N. If you already use Face Recognition Identify on mobile, that flow already includes **passive 2D liveness** (off by default in the demo apps). Choose this product when you need anti-spoofing **without** face matching.

```mermaid
flowchart LR
  Frame --> PAD
  PAD --> Score
  Score --> RealOrSpoof
```

Capable of detecting:

* **Printed photos**
* **Screen replays**
* **3D models**

Whole-frame deepfake scoring is a separate server product: [Deepfake](../deepfake-sdk/).

**Mobile** apps run a live camera and add the guided active flow on top. **Linux and Windows** expose a Face Liveness **API**: one RGB JPEG over `POST /api/liveness`. Score **0.5 or higher** is Real / pass.

### Platforms

Start with [Face SDK capabilities](../capabilities.md), then **Mobile SDK** or **Server SDK**.

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td></td><td><strong>Capabilities</strong></td><td>Face SDK capabilities — Recognition, Liveness, Recognition + Liveness.</td><td><a href="../capabilities.md">capabilities.md</a></td></tr><tr><td></td><td><strong>Mobile SDK</strong></td><td>Android, iOS, Flutter, React Native, .NET MAUI and Ionic. Passive and active liveness.</td><td><a href="mobile-sdk/">mobile-sdk</a></td></tr><tr><td></td><td><strong>Server SDK</strong></td><td>Windows and Linux / Docker. JPEG over HTTP on port 8093. Passive only.</td><td><a href="server-sdk/">server-sdk</a></td></tr></tbody></table>

### Use cases

* **KYC / onboarding selfies** — confirm a live person before face match, passively or with a challenge sequence
* **Banking and fintech** — block photo and screen replay attacks on selfie capture
* **Access control** — reject printouts and phone-screen spoofs at entry
* **Exam proctoring** — score camera frames for presentation attacks without a challenge animation
* **High-value or step-up flows** — require the active sequence when the passive score alone is not enough
* **Fraud prevention** — JPEG anti-spoofing on your server (port **8093**)

### Frequently Asked Questions

**What is passive liveness detection?**&#x20;

The engine scores a camera frame or JPEG without a user challenge animation. See [Face SDK capabilities](../capabilities.md).

**Does Faceplugin support active liveness?**

Yes, on mobile. The active flow scores the face for spoofing first and only then asks for a shuffled sequence of actions — blink, smile, turn left or right, look up or down. The server SDKs are passive only.

**Should I use passive or active?**

Passive when a refused genuine user is the expensive outcome and you want no friction. Active when you need replay resistance a single frame cannot give you. They are not exclusive: the active flow runs the passive gate first, and reports both results.

**What is the difference between this and Face Recognition liveness?**

Face Recognition mobile Identify includes 2D liveness as part of matching. This product is anti-spoofing only.

### Related documentation

* [Face SDK capabilities](../capabilities.md) · [Face SDK](../) · [ID Document SDK](../../id-document-recognition-sdk/)
* [Request a License](../../../help/request-a-license-and-support.md) · [Try it](../../../getting-started/try-it.md) · [FAQ](../../../help/resources/faq.md) · [Glossary](../../../help/resources/glossary.md)
* [Combining products (eKYC)](../../../getting-started/choose-a-product.md) · [SDK comparison](../../../help/comparisons/)
* [Status codes](../../../help/resources/status-codes.md)
