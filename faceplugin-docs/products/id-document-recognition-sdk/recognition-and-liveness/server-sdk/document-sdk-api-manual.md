---
description: >-
  Faceplugin Document SDK native API manual for Windows and Linux. DocSDK_
  exports, the keep-list scan options, and the full language token reference.
icon: book
---

# Native SDK API manual

The **native** `libDocSDK` / `DocumentReaderSDK.dll` API behind the Windows and Linux server SDKs: the `DocSDK_*` exports, the scan options they accept, and the language tokens.

Use this page when you link the library directly (C / C++ / Python `sdk.py` / JNI). If you are calling the HTTP server instead, the same options apply — see [Document Reader HTTP API](../../../../integration/http-api/document-reader.md).

Install and run: [Windows](id-document-recognition-windows-sdk.md) · [Linux](id-document-recognition-linux-sdk.md). Result shape: [Document result JSON](../../document-result-json.md).

The public options surface is a **keep-list** only (see §4). Omitted keys use **full** defaults: FullAuth identity + authenticity (`liveness`, `pattern`, `barcode`, `ipi`, `photoStick`), all visual fields, and image QA for `sharp` + `glare` + `cover`. Unknown or removed keys are ignored (scan still runs).

Empty `{}` and omitted options keep working with those full defaults. Legacy `isCropped` / `alreadyCropped` still map to `photo.cropped`.

---

## 1. Setup once

```text
DocSDK_getMachineCode → DocSDK_activate → DocSDK_initialize
… scans …
DocSDK_unload
```

## 2. Recipes

### Default full scan (recommended)

```json
{}
```

Call `DocSDK_generalProcess(image, options, res)` or `DocSDK_documentProcess(imagesJson, rfidData, options, res)`.

### English OCR + stricter status + already-cropped photo

```json
{
  "lang": ["en"],
  "checks": ["sharp", "glare", "cover"],
  "checksStrict": true,
  "verifyStrict": true,
  "photo": { "cropped": true },
  "fine": {
    "mergeNames": true,
    "qa": { "minDpi": 150, "maxTilt": 10, "margin": 0 }
  }
}
```

### Match selfie to ID

`DocSDK_portraitProcess(card, portrait, options, res)` — same keep-list options; face compare uses the configured face service when available.

### Multi-page / RFID (chip)

`DocSDK_documentProcess(imagesJson, rfidData, options, res)`. Pass RFID payload in `rfidData` when reading a chip.

---

## 3. Which export

| Job | Export | Full name |
|-----|--------|-----------|
| One photo | `DocSDK_generalProcess` | General still-image process |
| Document + live portrait | `DocSDK_portraitProcess` | Portrait / face-match process |
| Several pages / RFID | `DocSDK_documentProcess` | Multi-page / RFID document process |
| Combined params blob | `DocSDK_apiProcess` | Combined JSON process |
| Live multi-frame | `DocSDK_startNewSession` / `DocSDK_startNewPage` | Session start / next page |

---

## 4. Customer options — keep list only

| Key (token) | Full name | What it does |
|-------------|-----------|--------------|
| `lang` | Languages to read | Visual-zone OCR languages (string tokens → LCID). Omit = no LCID filter. |
| `checks` | Image quality checks | Public QA trio only: `sharp`, `glare`, `cover`. Omit = all three on. `[]` sends no QA block (see note). |
| `checksStrict` | Affect overall status | If true, failed QA fails optical/overall status. Default off. |
| `verifyStrict` | Stricter security status | Stricter authenticity overall status. Default off. |
| `photo.cropped` | Already cropped | Image is already edge-cropped; skip locate. Default off. |
| `fine.mergeNames` | Merge names across sources | Prefer the longest name spelling when sources differ. Default **on**. |
| `fine.qa.minDpi` | Minimum DPI | Image QA DPI floor. Default **150**. |
| `fine.qa.maxTilt` | Maximum tilt angle | Perspective angle threshold (degrees). Default **10**. |
| `fine.qa.margin` | Edge indent % | Min indent of document from image edge. Default **0**. |

### Image quality (`checks`) — token, full name, meaning

| Token | Full name | Meaning |
|-------|-----------|---------|
| `sharp` | Sharpness / focus check | Fails if the document image is blurry or out of focus |
| `glare` | Glare check | Fails if strong reflections cover the document |
| `cover` | Occlusion / cover check | Detects fingers, hands, or objects covering the document |
| `[]` (empty) | No QA block sent | No image-quality object reaches the engine, so it falls back to its own built-in checks |

Related: `checksStrict` = **Affect overall status** — QA failure affects overall status.

{% hint style="info" %}
`checks` picks which of the three gates the SDK asks the engine for. `bounds`, `perspective` and `resolution` always come back in `imageQuality`, driven by the `fine.qa` thresholds. An empty list is **not** an off switch for `imageQuality` in the result — it only stops the SDK sending a QA block, after which the engine applies its own defaults.
{% endhint %}

### Defaults when omitted

| Concern | Default |
|---------|---------|
| Pipeline | Full KYC + authenticity (FullAuth; full verify set) |
| Visual fields | All fields (no customer field filter) |
| Languages | No LCID filter unless `lang` is set |
| Image QA | `sharp` + `glare` + `cover` on |
| QA thresholds | `fine.qa.minDpi=150`, `maxTilt=10`, `margin=0` |
| `fine.mergeNames` | **On** |
| `checksStrict` / `verifyStrict` / `photo.cropped` | Off until set |

Removed public keys (`use`, `want`, `verify` list, `reply`, `dates`, `ageMin`, Extra JSON, most `fine.*`, `color`/`screen` checks, …) are **ignored** if sent — they are not part of the customer API.

---

## 5. Legacy note

| Legacy key | Maps to |
|------------|---------|
| `isCropped` / `alreadyCropped` | `photo.cropped` |
| Empty `{}` / omitted options | Full defaults above |

Older apps that only send `{}` need no changes.

---

## Reference — languages (`lang`) <a href="#languages" id="languages"></a>

| Token | Full name | LCID |
|-------|-----------|------|
| `aa` | Afar | 1000 |
| `af` | Afrikaans | 1078 |
| `am` | Amharic | 1118 |
| `ar` | Arabic | 1025 |
| `ar-sa` | Arabic (Saudi Arabia) | 1025 |
| `ar-iq` | Arabic (Iraq) | 2049 |
| `ar-eg` | Arabic (Egypt) | 3073 |
| `ar-ly` | Arabic (Libya) | 4097 |
| `ar-dz` | Arabic (Algeria) | 5121 |
| `ar-ma` | Arabic (Morocco) | 6145 |
| `ar-tn` | Arabic (Tunisia) | 7169 |
| `ar-om` | Arabic (Oman) | 8193 |
| `ar-ye` | Arabic (Yemen) | 9217 |
| `ar-sy` | Arabic (Syria) | 10241 |
| `ar-jo` | Arabic (Jordan) | 11265 |
| `ar-lb` | Arabic (Lebanon) | 12289 |
| `ar-kw` | Arabic (Kuwait) | 13313 |
| `ar-ae` | Arabic (U.A.E.) | 14337 |
| `ar-bh` | Arabic (Bahrain) | 15361 |
| `ar-qa` | Arabic (Qatar) | 16385 |
| `as` | Assamese | 1101 |
| `az` | Azerbaijani | 1068 |
| `az-latn` | Azerbaijani (Latin) | 1068 |
| `az-cyrl` | Azerbaijani (Cyrillic) | 2092 |
| `be` | Belarusian | 1059 |
| `bg` | Bulgarian | 1026 |
| `bn` | Bengali | 1093 |
| `bo` | Tibetan | 1105 |
| `br` | Breton | 1150 |
| `bs` | Bosnian | 5146 |
| `bs-latn` | Bosnian (Latin) | 5146 |
| `bs-cyrl` | Bosnian (Cyrillic) | 8218 |
| `ca` | Catalan | 1027 |
| `cs` | Czech | 1029 |
| `cy` | Welsh | 1106 |
| `da` | Danish | 1030 |
| `de` | German | 1031 |
| `de-de` | German (Germany) | 1031 |
| `de-ch` | German (Switzerland) | 2055 |
| `de-at` | German (Austria) | 3079 |
| `de-lu` | German (Luxembourg) | 4103 |
| `de-li` | German (Liechtenstein) | 5127 |
| `dv` | Divehi | 1125 |
| `el` | Greek | 1032 |
| `en` | English | 1033 |
| `en-us` | English (United States) | 1033 |
| `en-gb` | English (United Kingdom) | 2057 |
| `en-au` | English (Australia) | 3081 |
| `en-ca` | English (Canada) | 4105 |
| `en-nz` | English (New Zealand) | 5129 |
| `en-ie` | English (Ireland) | 6153 |
| `en-za` | English (South Africa) | 7177 |
| `en-jm` | English (Jamaica) | 8201 |
| `en-tt` | English (Trinidad) | 11273 |
| `en-zw` | English (Zimbabwe) | 12297 |
| `en-ph` | English (Philippines) | 13321 |
| `en-in` | English (India) | 16393 |
| `en-my` | English (Malaysia) | 17417 |
| `en-sg` | English (Singapore) | 18441 |
| `es` | Spanish | 3082 |
| `es-es` | Spanish (Spain) | 3082 |
| `es-mx` | Spanish (Mexico) | 2058 |
| `es-gt` | Spanish (Guatemala) | 4106 |
| `es-cr` | Spanish (Costa Rica) | 5130 |
| `es-pa` | Spanish (Panama) | 6154 |
| `es-do` | Spanish (Dominican Republic) | 7178 |
| `es-ve` | Spanish (Venezuela) | 8202 |
| `es-co` | Spanish (Colombia) | 9226 |
| `es-pe` | Spanish (Peru) | 10250 |
| `es-ar` | Spanish (Argentina) | 11274 |
| `es-ec` | Spanish (Ecuador) | 12298 |
| `es-cl` | Spanish (Chile) | 13322 |
| `es-uy` | Spanish (Uruguay) | 14346 |
| `es-py` | Spanish (Paraguay) | 15370 |
| `es-bo` | Spanish (Bolivia) | 16394 |
| `es-sv` | Spanish (El Salvador) | 17418 |
| `es-hn` | Spanish (Honduras) | 18442 |
| `es-ni` | Spanish (Nicaragua) | 19466 |
| `es-pr` | Spanish (Puerto Rico) | 20490 |
| `es-us` | Spanish (United States) | 21514 |
| `et` | Estonian | 1061 |
| `eu` | Basque | 1069 |
| `fa` | Persian | 1065 |
| `fi` | Finnish | 1035 |
| `fo` | Faroese | 1080 |
| `fr` | French | 1036 |
| `fr-fr` | French (France) | 1036 |
| `fr-be` | French (Belgium) | 2060 |
| `fr-ca` | French (Canada) | 3084 |
| `fr-ch` | French (Switzerland) | 4108 |
| `fr-lu` | French (Luxembourg) | 5132 |
| `fr-mc` | French (Monaco) | 6156 |
| `fy` | Frisian | 1122 |
| `ga` | Irish | 2108 |
| `gd` | Scottish Gaelic | 1084 |
| `gl` | Galician | 1110 |
| `gn` | Guarani | 1140 |
| `gu` | Gujarati | 1095 |
| `ha` | Hausa | 1128 |
| `he` | Hebrew | 1037 |
| `hi` | Hindi | 1081 |
| `hr` | Croatian | 1050 |
| `hu` | Hungarian | 1038 |
| `hy` | Armenian | 1067 |
| `id` | Indonesian | 1057 |
| `ig` | Igbo | 1136 |
| `ii` | Yi | 1144 |
| `is` | Icelandic | 1039 |
| `it` | Italian | 1040 |
| `it-it` | Italian (Italy) | 1040 |
| `it-ch` | Italian (Switzerland) | 2064 |
| `iu` | Inuktitut | 1117 |
| `ja` | Japanese | 1041 |
| `ja-jp` | Japanese (Japan) | 1041 |
| `ka` | Georgian | 1079 |
| `kk` | Kazakh | 1087 |
| `kl` | Greenlandic | 1135 |
| `km` | Khmer | 1107 |
| `kn` | Kannada | 1099 |
| `ko` | Korean | 1042 |
| `ko-kr` | Korean (Korea) | 1042 |
| `kok` | Konkani | 1111 |
| `ky` | Kyrgyz | 1088 |
| `lb` | Luxembourgish | 1134 |
| `lo` | Lao | 1108 |
| `lt` | Lithuanian | 1063 |
| `lv` | Latvian | 1062 |
| `mi` | Maori | 1153 |
| `mk` | Macedonian | 1071 |
| `ml` | Malayalam | 1100 |
| `mn` | Mongolian | 1104 |
| `mni` | Manipuri | 1112 |
| `mr` | Marathi | 1102 |
| `ms` | Malay | 1086 |
| `ms-my` | Malay (Malaysia) | 1086 |
| `ms-bn` | Malay (Brunei) | 2110 |
| `mt` | Maltese | 1082 |
| `my` | Burmese | 1109 |
| `nb` | Norwegian Bokmål | 1044 |
| `ne` | Nepali | 1121 |
| `nl` | Dutch | 1043 |
| `nl-nl` | Dutch (Netherlands) | 1043 |
| `nl-be` | Dutch (Belgium) | 2067 |
| `nn` | Norwegian Nynorsk | 2068 |
| `no` | Norwegian | 1044 |
| `nso` | Northern Sotho | 1132 |
| `oc` | Occitan | 1154 |
| `or` | Odia | 1096 |
| `pa` | Punjabi | 1094 |
| `pl` | Polish | 1045 |
| `pl-pl` | Polish (Poland) | 1045 |
| `ps` | Pashto | 1123 |
| `pt` | Portuguese | 1046 |
| `pt-br` | Portuguese (Brazil) | 1046 |
| `pt-pt` | Portuguese (Portugal) | 2070 |
| `qu` | Quechua | 1131 |
| `ro` | Romanian | 1048 |
| `ro-ro` | Romanian (Romania) | 1048 |
| `ru` | Russian | 1049 |
| `ru-ru` | Russian (Russia) | 1049 |
| `rw` | Kinyarwanda | 1159 |
| `sa` | Sanskrit | 1103 |
| `sah` | Yakut | 1157 |
| `sd` | Sindhi | 1113 |
| `se` | Northern Sami | 1083 |
| `si` | Sinhala | 1115 |
| `sk` | Slovak | 1051 |
| `sl` | Slovenian | 1060 |
| `sma` | Southern Sami | 1143 |
| `smj` | Lule Sami | 1072 |
| `smn` | Inari Sami | 1145 |
| `sms` | Skolt Sami | 1142 |
| `sq` | Albanian | 1052 |
| `sr` | Serbian | 9242 |
| `sr-latn` | Serbian (Latin) | 9242 |
| `sr-cyrl` | Serbian (Cyrillic) | 10266 |
| `sv` | Swedish | 1053 |
| `sv-se` | Swedish (Sweden) | 1053 |
| `sv-fi` | Swedish (Finland) | 2077 |
| `sw` | Swahili | 1089 |
| `syr` | Syriac | 1114 |
| `ta` | Tamil | 1097 |
| `te` | Telugu | 1098 |
| `tg` | Tajik | 1064 |
| `th` | Thai | 1054 |
| `ti` | Tigrinya | 1139 |
| `tk` | Turkmen | 1090 |
| `tn` | Tswana | 1074 |
| `tr` | Turkish | 1055 |
| `tr-tr` | Turkish (Turkey) | 1055 |
| `tt` | Tatar | 1092 |
| `ug` | Uyghur | 1152 |
| `uk` | Ukrainian | 1058 |
| `uk-ua` | Ukrainian (Ukraine) | 1058 |
| `ur` | Urdu | 1056 |
| `uz` | Uzbek | 1091 |
| `uz-latn` | Uzbek (Latin) | 1091 |
| `uz-cyrl` | Uzbek (Cyrillic) | 2115 |
| `vi` | Vietnamese | 1066 |
| `vi-vn` | Vietnamese (Vietnam) | 1066 |
| `wen` | Sorbian | 1070 |
| `wo` | Wolof | 1160 |
| `xh` | Xhosa | 1076 |
| `yi` | Yiddish | 1085 |
| `yo` | Yoruba | 1130 |
| `zh` | Chinese (Simplified) | 2052 |
| `zh-cn` | Chinese (China) | 2052 |
| `zh-hans` | Chinese (Simplified) | 2052 |
| `zh-sg` | Chinese (Singapore) | 4100 |
| `zh-tw` | Chinese (Traditional, Taiwan) | 1028 |
| `zh-hant` | Chinese (Traditional) | 1028 |
| `zh-hk` | Chinese (Hong Kong) | 3076 |
| `zh-mo` | Chinese (Macao) | 5124 |
| `zu` | Zulu | 1077 |
| `latin` | Latin script (alias → English LCID) | 1033 |
| `cyrillic` | Cyrillic script (alias → Russian LCID) | 1049 |

### Related documentation

* [Windows SDK](id-document-recognition-windows-sdk.md) · [Linux SDK](id-document-recognition-linux-sdk.md) · [Server SDK overview](./)
* [Document Reader HTTP API](../../../../integration/http-api/document-reader.md) — the same options over HTTP
* [Document result JSON](../../document-result-json.md) · [Document security check fields](../../document-security-check-fields.md)
* [Request a License & Support](../../../../help/request-a-license-and-support.md) · [Status codes](../../../../help/resources/status-codes.md)
