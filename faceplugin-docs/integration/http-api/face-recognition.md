---
description: >-
  Faceplugin Face Recognition HTTP API. POST /api/detect, /api/quality,
  /api/feature, /api/match, /api/similarity, and 1:N /api/identify with a local
  gallery on port 8092. JSON or form-data. CPU only.
icon: face-viewfinder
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

# Face Recognition

This is the **still-image** Face Recognition API. It runs on Linux Docker image `faceplugin/face-recognition` and on the Windows app. Default port **8092**. The engine is **CPU only**.

Shared routes (health, machine code, activate, license status): [Shared endpoints](shared.md).

The server supports **1:N identification**. Enroll people in the built-in local gallery, then search it with [`POST /api/identify`](#post-api-identify). You can also store templates in **your** database and compare them with `/api/similarity`.

Every route answers under `/api/v1` (for example `/api/v1/identify`) and at the older `/api` path. Interactive reference: `http://127.0.0.1:8092/docs`.

`detect`, `quality`, `feature`, `match` and `similarity` return **engine JSON**. The gallery routes (`identify`, `similar`, `persons`, `faces`, `settings`) return the **envelope**, with the result in `data`.

A call without a recognition license returns HTTP 400 with envelope `code` **-1** and `"Invalid license"`.

Face liveness is a separate service on port **8093** — see [`POST /api/liveness`](face-liveness.md).

Install and run: [Face Recognition Linux SDK](../../products/face-recognition-sdk/recognition/server-sdk/face-recognition-linux-sdk.md) · [Face Recognition Windows SDK](../../products/face-recognition-sdk/recognition/server-sdk/face-recognition-windows-sdk.md).

### Try it

```bash
curl -s http://127.0.0.1:8092/api/health
IMG=$(base64 -w0 face.jpg)
curl -s -X POST http://127.0.0.1:8092/api/detect \
  -H 'Content-Type: application/json' \
  -d "{\"image\":\"$IMG\"}"
```

More one-liners: [Try it](../../getting-started/try-it.md).

### `POST /api/detect`

Detect faces in one image.

{% tabs %}
{% tab title="JSON" %}
```json
{ "image": "<BASE64>", "cropImage": false }
```

`crop_image` is accepted as an alias.
{% endtab %}

{% tab title="form-data" %}
File field `image` (alias `file`). Text field `cropImage` (`true` / `false`). Same URL.
{% endtab %}
{% endtabs %}

Python: `sdk.detect(image, crop_image=False)`.

|                  |                                  |
| ---------------- | -------------------------------- |
| **Input**        | One image. Optional `cropImage`. |
| **Return value** | Engine JSON (not the envelope).  |

### `POST /api/quality`

Run ICAO-style quality checks on a face image. Same request body as detect. Python: `sdk.quality`.

|                  |                                |
| ---------------- | ------------------------------ |
| **Input**        | One image. Optional crop flag. |
| **Return value** | Engine JSON.                   |

### `POST /api/feature`

Extract a face **template** (feature vector). Store it. Compare it later with `/api/similarity`.

{% tabs %}
{% tab title="JSON" %}
```json
{ "image": "<BASE64>" }
```
{% endtab %}

{% tab title="form-data" %}
File field `image` (alias `file`).
{% endtab %}
{% endtabs %}

Python: `sdk.feature`.

|                  |                                |
| ---------------- | ------------------------------ |
| **Input**        | One image.                     |
| **Return value** | Engine JSON with the template. |

### `POST /api/match`

Compare **two photos** (1:1). The server detects and extracts internally.

{% tabs %}
{% tab title="JSON" %}
```json
{ "image1": "<BASE64>", "image2": "<BASE64>", "cropImage": false }
```
{% endtab %}

{% tab title="form-data" %}
File fields `image1` and `image2`. Text field `cropImage`.
{% endtab %}
{% endtabs %}

Python: `sdk.match`.

|                  |                                      |
| ---------------- | ------------------------------------ |
| **Input**        | Two images. Optional crop flag.      |
| **Return value** | Engine JSON with a similarity score. |

### `POST /api/similarity`

Compare **two templates** you already extracted.

```json
{ "feature1": "<BASE64>", "feature2": "<BASE64>" }
```

Aliases: `template1` / `template2`. Missing features return envelope `code: -1`. Both features must decode to the **same length**. Form-data uses **text** fields (not files).

### 1:N gallery

The gallery holds **persons**, and each person can hold several photos. It is stored on your server in `data/` (SQLite, face crops and original photos). In Docker, mount a volume there or the gallery is lost when the container is recreated. See [Face Recognition Docker](../../products/face-recognition-sdk/recognition/server-sdk/face-recognition-linux-sdk.md).

| Route | Role |
| ----- | ---- |
| `GET /api/persons` | List or search people |
| `POST /api/persons` | Enroll one face |
| `GET` / `PATCH` / `DELETE /api/persons/{id}` | Read, rename or delete a person |
| `DELETE /api/persons` | Delete the whole gallery. Needs `confirm=true` |
| `POST /api/persons/import` | Enroll a server folder. Off unless `FACESDK_IMPORT_ROOT` is set |
| `DELETE /api/faces/{id}` · `GET /api/faces/{id}/image` | Delete or fetch one photo |
| `GET` / `PATCH /api/settings` | Match threshold and duplicate check |

### `POST /api/persons`

Enroll a photo that shows exactly one face.

```bash
curl -s -X POST http://127.0.0.1:8092/api/persons \
  -F "image=@anna.jpg" -F "name=Anna Lee"
```

| Field | Meaning |
| ----- | ------- |
| `image` | Required. Base64 in JSON, or a file in form-data |
| `name`, `note` | Optional text |
| `person_id` | Add the photo to this existing person |
| `merge_by_name` | `true` adds the photo to an existing person with the same name. The faces are not compared, so use it only when names are unique |
| `on_duplicate` | When the face matches another person: `reject` (default), `add` or `new` |
| `check_quality` | `true` also rejects poor photos. Default `false` |

### `POST /api/identify`

Search the gallery for **every face** in a photo (1:N).

```bash
curl -s -X POST http://127.0.0.1:8092/api/identify \
  -F "image=@probe.jpg" -F "top_k=5"
```

| Field | Meaning |
| ----- | ------- |
| `image` | Required |
| `top_k` | Candidates per face, 1 to 100. Default **5** |
| `threshold` | Match threshold for this request. Default: the stored setting, **0.81** out of the box |

`data.faces[]` has one entry per face, with `status` (`identified` or `no_match`), `best`, and ranked `candidates` (`person_id`, `name`, `face_id`, `similarity`). This server does not check liveness.

### `POST /api/similar`

Lists pairs of **different enrolled people** whose faces look alike, to find possible duplicates. It takes an optional `threshold` and `limit`, and **no image**. To search with a photo, use `/api/identify`.

### Gallery error codes

| `code` | HTTP | Meaning |
| -----: | ---: | ------- |
| -1 | 400 | Bad input or invalid license |
| -2 | 400 | No face found |
| -4 | 403 | Folder import is disabled or outside the allowed folder |
| -5 | 413 | Request too large |
| -6 | 400 | More than one face in an enrollment photo |
| -7 | 409 | Duplicate of another person |
| -8 | 422 | Photo quality too low |
| -10 | 404 | Not found |

### Related documentation

* [HTTP API overview](./) · [Face Liveness HTTP API](face-liveness.md) · [Hosting requirements](../deploy-and-host/hosting-requirements.md)
