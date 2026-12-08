# Security & Encrypted Cloud Template Architecture

One of the core engineering challenges in opening a screen protector cutting machine SDK to third-party apps and retail POS systems is **protecting 40,000+ precision device drawings** while still offering a fast, developer-friendly integration experience.

ZWX Tool solves this with a **zero-plaintext, hardware-bound streaming model**.

---

## 1. Threat Model

Traditional cutting software often downloads local `.plt`, `.dxf`, or `.svg` files onto an Android tablet or Windows PC before transmitting raw plotter coordinates over serial/Bluetooth. That architecture exposes the entire template catalog to:

- File-system extraction from rooted tablets or desktop directories
- Man-in-the-middle capture on local Bluetooth/USB streams
- Unauthorized redistribution across third-party clone hardware

## 2. ZWX Hardware-Bound Encryption Flow

1. **Device Identity Handshake**: The partner app reads the cutter's factory-provisioned unique hardware identifier (`deviceUid`) and optional challenge nonce over Bluetooth, Wi-Fi, or USB/Serial.
2. **Authenticated Cloud Cut Request**: The partner backend (or authorized client) submits `{ deviceUid, templateId, cutOptions }` to the ZWX Cloud Template API over TLS 1.3.
3. **Just-in-Time Encrypted Compilation**: The cloud engine fetches the latest verified vector geometry, applies requested micro-adjustments (e.g., case-friendly margin offset or ultrasonic fingerprint hole), binds the compiled motion stream to:
   - the exact target `deviceUid`, and
   - a short-lived `expiresAt` UTC timestamp.
4. **Opaque Transport Forwarding**: The API returns an opaque binary/Base64 payload. The partner app forwards these bytes directly to the cutter without ever parsing or viewing vector coordinates.
5. **MCU Verification & Execution**: Inside the ZWX cutter mainboard, firmware verifies the signature, hardware `deviceUid` match, and timestamp window before decrypting the motion path in RAM and executing the cut.

## 3. Benefits for OEM Brands & Enterprise Chains

- **Zero IP Liability**: Your software team never stores or handles proprietary vector drawings on store tablets.
- **Real-Time Accuracy**: Whenever a new flagship smartphone launches, every store receives the updated cut geometry automatically without app updates.
- **Private Tenant Templates**: Enterprise partners can upload private, exclusive device templates (e.g., medical screens, POS terminals, industrial handhelds) scoped strictly to their own authorized fleet of `deviceUid` hardware.

---

For official SDK access and technical onboarding, visit **[ZWX Developer SDK & Cloud API](https://zwxtool.com/en/sdk-cloud-templates.html)** or contact **[sales@zwxtool.com](mailto:sales@zwxtool.com)**.
