# API & Cut-Job Workflow Example (Illustrative Sandbox)

> **Notice**: All endpoints, tokens, and payloads below are illustrative examples for architectural evaluation. Production base URLs, OAuth/HMAC signing keys, and platform transport libraries are issued to approved partners via [zwxtool.com/en/sdk-cloud-templates.html](https://zwxtool.com/en/sdk-cloud-templates.html).

---

## Step 1 — Search Device Catalog

Query brands, models, and available cut zones (front screen, case-friendly front, back skin, full wrap, camera lens).

```http
GET https://sandbox-api.example.zwxtool.com/v1/templates/search?q=iPhone+17+Pro&category=phones
Authorization: Bearer <PARTNER_API_TOKEN>
```

Example response:

```json
{
  "total": 3,
  "items": [
    {
      "templateId": "tpl_apple_iphone17pro_front_hd",
      "brand": "Apple",
      "model": "iPhone 17 Pro",
      "zone": "front_screen",
      "recommendedSheet": "120x180mm",
      "updatedAt": "2026-12-01T08:00:00Z"
    },
    {
      "templateId": "tpl_apple_iphone17pro_back_wrap",
      "brand": "Apple",
      "model": "iPhone 17 Pro",
      "zone": "back_full_wrap",
      "recommendedSheet": "120x180mm",
      "updatedAt": "2026-12-01T08:00:00Z"
    }
  ]
}
```

---

## Step 2 — Request Hardware-Bound Encrypted Cut Stream

Bind the chosen template to the target machine's `deviceUid` with optional fine-adjustment parameters.

```http
POST https://sandbox-api.example.zwxtool.com/v1/cut-jobs
Authorization: Bearer <PARTNER_API_TOKEN>
Content-Type: application/json

{
  "deviceUid": "ZWX-C5U-98A41F02",
  "templateId": "tpl_apple_iphone17pro_front_hd",
  "options": {
    "speedLevel": 3,
    "pressureLevel": 5,
    "marginOffsetMm": -0.2,
    "fingerprintCutout": false
  }
}
```

Example response:

```json
{
  "jobId": "job_20261208_009412",
  "deviceUid": "ZWX-C5U-98A41F02",
  "expiresAt": "2026-12-08T08:30:00Z",
  "checksumSha256": "e3b0c44298fc1c149afbf4c8996fb924...",
  "encryptedPayloadBase64": "U2FsdGVkX19...<opaque-hardware-stream>..."
}
```

---

## Step 3 — Transmit Stream to Cutter via Transport SDK

Pass the opaque `encryptedPayloadBase64` buffer to the ZWX transport library (Android AAR / iOS Framework / Windows DLL / Serial bridge).

```js
// Pseudocode for POS / Mobile App integration
const device = await ZwxTransport.connect({ mode: "bluetooth", deviceUid: "ZWX-C5U-98A41F02" });
const status = await device.sendEncryptedCutJob(job.encryptedPayloadBase64);

if (status.code === "CUT_COMPLETED") {
  console.log("Screen protector cut finished in", status.elapsedMs, "ms");
}
```

---

## Need Live Sandbox Access?

- Request developer credentials: **[https://zwxtool.com/en/contact.html](https://zwxtool.com/en/contact.html)**
- Hardware specifications: **[https://zwxtool.com/en/products/index.html](https://zwxtool.com/en/products/index.html)**
