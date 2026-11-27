# Privacy Policy — PocketSanctum

**Effective Date:** 2026-11-27  
**Last Updated:** 2026-11-27  
**Contact:** [seokhotech@gmail.com](mailto:seokhotech@gmail.com)

PocketSanctum ("the App") is built with a **privacy-first, offline-only architecture**. We believe your personal notes, media, and sensor logs belong strictly to you — not on our servers, not in the cloud, and not with advertisers.

---

## 1. Summary: We Collect Zero Personal Data

PocketSanctum does **not** operate any backend servers, user accounts, cloud databases, third-party analytics SDKs, crash-reporting trackers, or advertising frameworks.

- **No account or registration required.**
- **No personal data is collected, transmitted, sold, or shared by us.**
- **All your records stay strictly inside the local sandbox storage of your iPhone or iPad.**

---

## 2. Data Stored Locally on Your Device

All content you create in PocketSanctum is stored exclusively on your device's local storage (SQLite database and local application sandbox files):

- **Content & Metadata:** Titles, body text, tags, creation and modification timestamps, pinned status, and private lock flags.
- **Media Files:** Photos, videos, generated video thumbnails, and voice recordings captured or imported by you.
- **Optional Sensor Data:** When you choose to enable sensors for a record, the App may save GPS coordinates, reverse-geocoded street addresses, compass heading, atmospheric pressure, relative altitude, and device spatial attitude (pitch, roll, yaw).
- **App Preferences:** Local settings such as appearance mode (System / Light / Dark), auto-sensor toggle, and onboarding completion status, stored locally via Apple's `UserDefaults`.

We have **zero access** to any of this data.

---

## 3. System Permissions We Request and Why

PocketSanctum only requests iOS/iPadOS permissions when you actively use the corresponding feature. You can grant, limit, or revoke any permission at any time in **iOS Settings > PocketSanctum**.

| Permission | Purpose | Leaves Your Device? |
| :--- | :--- | :--- |
| **Camera** | Capture photos and videos for your records. | No |
| **Microphone** | Record voice notes and video audio tracks. | No |
| **Photo Library (Read)** | Import photos you select into your records. | No |
| **Photo Library (Add Only)** | Save exported record summary images or media to your Photos app when you tap Export. | Only saved to your device's Photos app |
| **Location (When In Use)** | Optionally attach GPS coordinates, street address, and compass heading while creating a record. Never tracked in the background. | Coordinates are stored locally; see Section 5 regarding Apple Maps |
| **Motion & Fitness (Barometer / Motion)** | Optionally capture atmospheric pressure and device orientation while creating a record. | No |
| **Face ID / Biometrics** | Optionally lock and unlock individual private records via Apple's LocalAuthentication framework. | No — biometric data is handled exclusively by Apple's Secure Enclave and is never accessible to the App |
| **Speech Recognition** | Perform **strictly on-device** speech-to-text transcription of your audio/video when generating an on-device AI note. | No (`requiresOnDeviceRecognition` is enforced) |

---

## 4. On-Device AI Processing

On supported devices and languages, PocketSanctum offers an optional AI note-generation feature powered entirely by Apple's **on-device** frameworks (Apple Intelligence `FoundationModels`, Vision OCR & image analysis, and on-device Speech Recognition):

- All text extraction, image recognition, speech transcription, and note generation happen **100% locally on your device**.
- No text, photos, videos, audio, or sensor readings are ever uploaded to external AI servers or used to train any models.

---

## 5. Apple System Services & Third-Party Disclosures

PocketSanctum contains **zero third-party SDKs**. However, certain native iOS system features interact directly with Apple under [Apple's Privacy Policy](https://www.apple.com/legal/privacy/):

1. **Apple Maps & Geocoding (MapKit / CoreLocation):** When you choose to record a location or view a map preview inside a record, iOS may communicate directly with Apple's servers to render map tiles or convert GPS coordinates into a human-readable street address. PocketSanctum does not receive, log, or store any server-side request data.
2. **In-App Purchases & Subscriptions (StoreKit 2):** All payments, subscriptions, one-time purchases, renewals, and refunds are processed exclusively by Apple through the App Store. PocketSanctum verifies entitlement status locally via StoreKit 2 cryptographic transactions and never receives your Apple ID, payment method, or billing address.
3. **Device Backups (iCloud / Finder):** Depending on your iOS system settings, local app data may be included in your personal Apple iCloud Backup or encrypted computer backup. This is controlled solely by you and Apple.

---

## 6. Exports, Sharing, and Local Backup Archives

When you explicitly initiate an export or share action:

- **Exporting Record Images:** PocketSanctum renders your selected record into an image and saves it to your Photo Library or opens the iOS Share Sheet at your request.
- **Local Backup Archives (`.psbackup`):** If you export a local backup file via the iOS Share Sheet or Files app, the file leaves the App's sandbox and is stored wherever you choose.

> **Important:** Exported images and `.psbackup` archives are not encrypted by PocketSanctum. Once exported outside the App, you are solely responsible for securing and managing those files.

---

## 7. Data Retention & Your Privacy Rights (GDPR / CCPA / PIPA / APPI)

Because all data is stored solely on your device and we collect no personal data:

- **Right of Access & Portability:** You can view and export your records directly within the App at any time.
- **Right of Rectification & Erasure:** You can edit or permanently delete any individual record or media file inside the App at any time. Uninstalling PocketSanctum from your device permanently deletes all local app sandbox data.
- **No Sale or Sharing:** We do not sell, rent, or share personal information as defined under the California Consumer Privacy Act (CCPA/CPRA), the EU General Data Protection Regulation (GDPR), the Korean Personal Information Protection Act (PIPA), or Japan's APPI.

---

## 8. Children's Privacy

PocketSanctum does not knowingly collect any personal information from anyone, including children under the age of 13 (or 16 in the EEA).

---

## 9. Changes to This Privacy Policy

We may update this Privacy Policy from time to time if new features are added. Any updates will be reflected by the "Last Updated" date at the top of this document and published at this URL.

---

## 10. Contact Us

If you have any questions about this Privacy Policy or how PocketSanctum handles your data, please contact us at:

- **Email:** [seokhotech@gmail.com](mailto:seokhotech@gmail.com)
