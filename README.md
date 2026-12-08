# ZWX Tool Open SDK & Encrypted 40,000+ Cloud Template API

[![Official Website](https://img.shields.io/badge/Website-zwxtool.com-0b67d1?style=flat-square)](https://zwxtool.com/en/sdk-cloud-templates.html)
[![Cloud Templates](https://img.shields.io/badge/Cloud%20Templates-40%2C000%2B-10b981?style=flat-square)](https://zwxtool.com/en/templates/index.html)
[![Cutting Policy](https://img.shields.io/badge/Cut%20Policy-Lifetime%20Unlimited-2563eb?style=flat-square)](https://zwxtool.com/en/products/index.html)
[![Español](https://img.shields.io/badge/Espa%C3%B1ol-Gu%C3%ADa%20de%20Integraci%C3%B3n-f59e0b?style=flat-square)](docs/es-guia-integracion.md)

Official developer overview, security architecture, and hardware integration guide for **[ZWX Tool](https://zwxtool.com/en/)** smart screen protector cutting machines, screen guard cutters, and mobile skin plotters (manufactured since 2013 in Shenzhen, China).

This repository helps **telecom retail chains, repair franchises, POS software teams, kiosk integrators, and regional OEM/ODM brands** connect their own mobile apps or retail POS terminals to ZWX cutting hardware—with instant access to **40,000+ continuously updated cloud device templates** and **zero plaintext vector exposure**.

---

## Key Capabilities

- **40,000+ Cloud Cut Templates**: Smartphones (iPhone, Samsung Galaxy, Xiaomi, Redmi, Honor, Motorola, Oppo, Vivo), smartwatches, earbuds, camera lenses, tablets, 13"–16" laptops, and automotive center displays.
- **Zero Plaintext Vector Leakage**: Cloud payloads are dynamically encrypted per target `deviceUid` with a short-lived expiration timestamp and decrypted only inside the cutter mainboard MCU. See [Security Architecture](docs/security-architecture.md).
- **Multi-Platform Connectivity**: Android, iOS, Windows POS, and embedded Linux terminals over **Bluetooth, Wi-Fi, or USB/Serial**.
- **Lifetime Unlimited Cuts (No Cut-Code Lock)**: Unlike closed retail brands that lock machines behind QR film codes, ZWX supports universal `120×180 mm` and `200×300 mm` blank film sheets. See [ZWX vs. Mietubl, Tuoli & Devia](https://zwxtool.com/en/compare/zwx-vs-mietubl-tuoli-devia.html).
- **Wide-Format Up to 290 mm**: Cut smartphones, iPads, 16" MacBook skins, and vehicle infotainment screens on the [C6 Large-Format Flagship](https://zwxtool.com/en/products/c6-large-format-screen-protector-cutting-machine.html).

---

## High-Level Architecture

```text
[1] Partner App / Retail POS / Kiosk UI
      │  HTTPS REST API: search models & request cut job (deviceUid + templateId)
      ▼
[2] ZWX Cloud Template Engine (40,000+ Models)
      │  Compiles vector path → binds to deviceUid + expiry timestamp → Encrypted Stream
      ▼
[3] Partner App / POS forwards opaque encrypted bytes (Bluetooth / Wi-Fi / USB-Serial)
      │  (No plaintext PLT / DXF / SVG coordinates ever exposed to client layer)
      ▼
[4] ZWX Cutter Mainboard (C5 Ultra / C6 / OEM Controller)
      └─ Verifies deviceUid & expiry → Decrypts in MCU → Executes ±0.1 mm precision cut
```

---

## Compatible Hardware Matrix

| Model | Max Cutting Width | Cutting Policy | Best For | Product Page |
| :--- | :--- | :--- | :--- | :--- |
| **ZWX C5 Ultra** | 180 mm (Phones / Watches / Lenses) | **Lifetime Unlimited Cuts** | Phone repair shops, mall kiosks, retail chains | [C5 Ultra Specs](https://zwxtool.com/en/products/c5-ultra-mobile-skin-cutting-machine.html) |
| **ZWX C6 Flagship** | **290 mm (Tablets / 16" Laptops / Auto)** | **Lifetime Unlimited Cuts** | High-volume counters, tablet/auto film shops, OEM | [C6 290 mm Specs](https://zwxtool.com/en/products/c6-large-format-screen-protector-cutting-machine.html) |
| **ZWX C5 Smart** | 180 mm (Aluminum Alloy + ABS) | No recurring fees | Entry-level counters & multi-kiosk rollouts | [C5 Smart Specs](https://zwxtool.com/en/products/c5-smart-screen-protector-cutting-machine.html) |
| **Vacuum Laminator** | 360° Full-Body Curved Wrap (1.5 kg) | N/A | Bubble-free mobile back skin & full wrap finishing | [Vacuum Laminator](https://zwxtool.com/en/products/vacuum-full-wrap-laminating-machine.html) |

---

## Documentation Index

- **[Security & Encrypted Streaming Architecture](docs/security-architecture.md)** — How hardware-bound `deviceUid` encryption protects the 40,000+ template library.
- **[API & Cut-Job Workflow Example](docs/api-workflow-example.md)** — Simulated REST JSON requests, session lifecycle, and Bluetooth/USB framing overview.
- **[Hardware, Compatible Films & Global DDP Logistics](docs/hardware-and-films.md)** — TPU/TPH hydrogel, 0.18 mm UV 9H hard film, 360° privacy, back skins, DDP shipping & China freight-forwarder delivery.
- **[Guía en Español (Máquinas de Hidrogel Liberadas y SDK)](docs/es-guia-integracion.md)** — Documentación para distribuidores y cadenas en Latinoamérica y España ([zwxtool.com/es/](https://zwxtool.com/es/)).

---

## Related Technical & Buyer Resources

- [Official Developer SDK & Cloud Template API Portal](https://zwxtool.com/en/sdk-cloud-templates.html)
- [Mobile Tempered Glass Cutting Machine vs. 9H UV-Curable Film Guide](https://zwxtool.com/en/tempered-glass-cutting-machine-vs-uv-film.html)
- [ZWX Tool vs. Mietubl, Tuoli & Devia Cutting Machines (2026 Comparison)](https://zwxtool.com/en/compare/zwx-vs-mietubl-tuoli-devia.html)
- [Wholesale Hydrogel, UV 9H, Matte & Privacy Film Catalog](https://zwxtool.com/en/films/index.html)
- [Browse Device Cut File Categories (PLT / DXF / SVG Overview)](https://zwxtool.com/en/templates/index.html)

---

## Request Sandbox Credentials & Developer Evaluation Kit

To obtain official API keys, sandbox endpoints, transport libraries (Android AAR / iOS Framework / Windows DLL), or a single evaluation machine (C5 Ultra / C6):

- **Web Inquiry**: [https://zwxtool.com/en/contact.html](https://zwxtool.com/en/contact.html)
- **Email**: `sales@zwxtool.com`
- **WhatsApp (Factory Engineering & OEM Sales)**: `+86 131-4870-1472`
- **Manufacturer**: Shenzhen Zhanwangxing Technology Co., Ltd. (Shenzhen, China)
