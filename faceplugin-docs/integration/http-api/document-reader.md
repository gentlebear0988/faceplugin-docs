---
description: >-
  Faceplugin ID Document Recognition HTTP API. POST /api/documentRecognition,
  /api/documentLiveness, /api/documentProcess, and /api/generalProcess on port
  8082.
icon: file-lines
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

# ID Document Recognition

This is the HTTP API for **ID Document Recognition**. It runs on Linux Docker image `faceplugin/document-reader` and on the Windows app. Default port **8082**.

| Route                 | Use it for                                            |
| --------------------- | ----------------------------------------------------- |
| `documentRecognition` | OCR, MRZ, barcode, image quality only                 |
| `documentLiveness`    | Authenticity only                                     |
| `documentProcess`     | Combined pipeline (fields plus optional authenticity) |

**MRZ** is the machine-readable zone on a passport. **OCR** means reading printed text from the image.

Shared routes (including `GET /api/licenseStatus`): [Shared endpoints](shared.md).

Install and run: [ID Document Recognition Linux SDK](../../products/id-document-recognition-sdk/recognition-and-liveness/server-sdk/id-document-recognition-linux-sdk.md) · [ID Document Recognition Windows SDK](../../products/id-document-recognition-sdk/recognition-and-liveness/server-sdk/id-document-recognition-windows-sdk.md).

Result fields: [Document result JSON](../../products/id-document-recognition-sdk/document-result-json.md). Security keys: [Document security check fields](../../products/id-document-recognition-sdk/document-security-check-fields.md).

### Try it

```bash
curl -s -X POST http://127.0.0.1:8082/api/documentRecognition \
  -H 'Content-Type: application/json' \
  -d "{\"images\":[{\"image\":\"$(base64 -w0 id.jpg)\"}]}"
```

### `POST /api/documentRecognition`

OCR / MRZ / barcode / image quality only. Authenticity is **always off**. Scan options from the [keep-list](#scan-options) are honoured; the old `response` flag block is ignored.

{% tabs %}
{% tab title="JSON" %}
```json
{
  "images": [
    { "image": "<BASE64>", "page_idx": 0 },
    { "image": "<BASE64>", "page_idx": 1 }
  ]
}
```
{% endtab %}

{% tab title="form-data" %}
Repeated file field `images` (or a single `image` / `file`). Optional file `rfid`. Text `isCropped`.
{% endtab %}
{% endtabs %}

|                  |                                                                                          |
| ---------------- | ---------------------------------------------------------------------------------------- |
| **Input**        | One or more page images (base64). Same `images` shape as `documentProcess`.              |
| **Return value** | Engine JSON with OCR / MRZ / barcode / `imageQuality`. No `security` authenticity block. |

Python:

```python
import sdk
sdk.activate("license.txt")
sdk.init_sdk()
result = sdk.document_recognition(
    [{"image": base64_front}, {"image": base64_back, "page_idx": 1}],
)
```

### `POST /api/documentLiveness`

Authenticity / security only. OCR / MRZ / barcode / image quality are **always off**. Scan options from the [keep-list](#scan-options) are honoured; the old `response` flag block is ignored.

Use the same image body as `documentRecognition`. The dedicated Document Liveness product on port **8086** uses this same path. On Document Reader (**8082**) it is authenticity-only against the recognition engine.

|                  |                                                                                           |
| ---------------- | ----------------------------------------------------------------------------------------- |
| **Input**        | One or more page images (base64).                                                         |
| **Return value** | Engine JSON with `security` checks when the license includes Liveness. No `images` crops. |

Python: `sdk.document_liveness(images)`.

Also see [ID Document Liveness HTTP API](document-liveness.md).

### `POST /api/documentProcess`

Run a full document process (fields plus optional security).

{% tabs %}
{% tab title="JSON" %}
```json
{
  "images": [
    { "image": "<BASE64>", "page_idx": 0 },
    { "image": "<BASE64>", "page_idx": 1 }
  ],
  "rfid": "",
  "options": {}
}
```
{% endtab %}

{% tab title="form-data" %}
Repeated file field `images` (or a single `image` / `file`). Optional file `rfid`. Text `options` as a JSON string. Text `isCropped`.
{% endtab %}
{% endtabs %}

* `images` may also be a list of raw base64 strings. A single `"image"` field becomes a one-page list.
* `"options": {}` — or no `options` at all — is the **full default scan**: identity fields plus authenticity, all visual fields, all languages, image QA on `sharp` + `glare` + `cover`.
* Keep-list keys may be nested under `"options"` or sent at the request root. See [Scan options](#scan-options).
* Authenticity needs no request flag. It runs whenever the license includes Liveness; `"verifyStrict": true` makes the overall status stricter.
* Optional `rfid` is a string passed through to the engine. The Gradio demo does not walk through NFC/RFID capture.

|                  |                                                 |
| ---------------- | ----------------------------------------------- |
| **Input**        | One or more page images (base64) and `options`. |
| **Return value** | Engine JSON (not the envelope).                 |

Python:

```python
import sdk
sdk.activate("license.txt")
sdk.init_sdk()
result = sdk.document_process(
    [{"image": base64_front}, {"image": base64_back, "page_idx": 1}],
    rfid="",
    options={},  # full default scan
)
```

### Scan options <a href="#scan-options" id="scan-options"></a>

The public option surface is a **keep-list**. Every other key — `use`, `want`, `verify`, `reply`, `dates`, `ageMin`, and the old `response` flag block (`OCR` / `MRZ` / `Barcode` / `ImageQuality` / `Authenticity`) — is **ignored**, so older callers keep scanning unchanged. Legacy `isCropped` / `alreadyCropped` still map to `photo.cropped`.

| Key                                                     | What it does                                                 | Default            |
| ------------------------------------------------------- | ------------------------------------------------------------ | ------------------ |
| `lang`                                                  | Visual-zone OCR language filter, e.g. `["en","de-de"]`       | all                |
| `checks`                                                | Image QA gates: `sharp`, `glare`, `cover`. `[]` sends no QA block | all three on       |
| `checksStrict`                                          | A failed QA check fails the optical / overall status         | `false`            |
| `verifyStrict`                                          | Stricter authenticity overall status                         | `false`            |
| `photo.cropped`                                         | Image is already edge-cropped; skip document locating        | `false`            |
| `fine.mergeNames`                                       | Prefer the longest name spelling when sources disagree       | `true`             |
| `fine.qa.minDpi` / `fine.qa.maxTilt` / `fine.qa.margin` | QA thresholds: DPI floor, tilt in degrees, edge indent %     | `150` / `10` / `0` |

**On `checks`:** the list picks which of the three gates the SDK asks the engine for; `bounds`, `perspective` and `resolution` always come back, driven by the `fine.qa` thresholds. An empty list sends **no** image-QA block at all, so the engine falls back to its own built-in quality checks — it is not an off switch for `imageQuality` in the result.

```json
{
  "images": [{ "image": "<BASE64>", "page_idx": 0 }],
  "options": {
    "lang": ["en"],
    "checks": ["sharp", "glare", "cover"],
    "checksStrict": true,
    "verifyStrict": true,
    "photo": { "cropped": true },
    "fine": { "mergeNames": true, "qa": { "minDpi": 150, "maxTilt": 10, "margin": 0 } }
  }
}
```

The same keep-list applies to `documentRecognition` and `documentLiveness`. For the native library behind this API — the `DocSDK_*` exports and the full language token list — see the [Native SDK API manual](../../products/id-document-recognition-sdk/recognition-and-liveness/server-sdk/document-sdk-api-manual.md).

Session helpers on `sdk.py` (`start_new_session()`, `start_new_page()`, `unload()`, `get_license_status()`) are **not** separate HTTP routes.

### `POST /api/generalProcess`

Single-image general process.

```json
{ "image": "<BASE64>", "options": {} }
```

|                  |                                         |
| ---------------- | --------------------------------------- |
| **Input**        | One base64 image.                       |
| **Return value** | Engine JSON from `sdk.general_process`. |

### Related documentation

* [HTTP API overview](./) · [Document result JSON](../../products/id-document-recognition-sdk/document-result-json.md) · [Hosting requirements](../deploy-and-host/hosting-requirements.md)
