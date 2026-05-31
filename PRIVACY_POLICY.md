# Privacy Policy - SPK Client (Secured Port Knock)

**Effective Date:** May 31, 2026

**Application:** SPK Client (Secured Port Knock)

**Platform:** Android, iOS

**Developer:** Jack L. (Cpt-JackL) (https://jack-l.com)

---

## Overview

SPK Client is a single-packet authorization (SPA) tool that sends encrypted UDP knock packets to user-configured servers. The developer does not operate any servers, does not collect any personal data, and does not have access to any data you enter or transmit through this application.

---

## 1. Information the Developer Does Not Collect

The developer collects **no data whatsoever**. Specifically:

- No analytics or usage telemetry
- No crash reports or diagnostics sent to any developer-controlled service
- No advertising identifiers
- No account registration or authentication with developer-operated services
- No tracking pixels or behavioral profiling
- No server-side logging of any user activity

---

## 2. Data Processed Locally on Your Device

All application data is stored exclusively on your device and never transmitted to the developer:

- **Server Configurations** - Hostnames, ports, encryption keys, and preferences are stored locally using platform-specific encrypted storage. On Android, EncryptedSharedPreferences backed by the Android Keystore with AES-256-GCM encryption is used. On iOS, the iOS Keychain is used with iCloud Keychain synchronization enabled (see Section 7). Only you can access this data on your device.
- **Knock Logs** - A knock history log is maintained in-memory for the current session only and is not persisted to disk.
- **Application Settings** - Theme preferences, language selection, STUN server addresses, and command templates are stored locally on your device using the same encrypted storage as server configurations.

---

## 3. Network Transmissions

This application sends data over the network. All network transmissions go to servers you explicitly configure. The developer has no visibility into, control over, or access to any of these transmissions.

### 3.1 Knock Packets (UDP)

When you initiate a knock, the application sends a single encrypted UDP datagram to the server address you have configured. This packet:

- Is encrypted end-to-end using ML-KEM post-quantum key encapsulation (FIPS 203) and AES-256-GCM authenticated encryption.
- Contains your **client IP address** inside the encrypted payload. This IP is required by the server to open the firewall port for your specific device. It is not readable by any party other than the destination server.
- Contains a timestamp, a random nonce, the knock command, and optional TOTP code.
- Is sent to a server **you** own or have chosen to connect to. The developer has no association with, control over, or access to that server.

The server never sends a response. This is a fire-and-forget protocol.

### 3.2 STUN (Session Traversal Utilities for NAT)

To auto-detect your public (WAN) IP address, the application may send a STUN Binding Request to a STUN server. As part of the STUN protocol, **your public IP address is disclosed to the STUN server** in order to receive a response.

- Default STUN servers are public, widely-used, third-party services (e.g., commonly available public STUN endpoints). You can verify the configured defaults in the application settings.
- You may replace the default STUN servers with any server you trust, including a self-hosted STUN server.
- You may disable STUN auto-detection entirely in the application settings and enter your client IP manually.
- The developer does not operate any STUN servers and has no access to STUN traffic.

---

## 4. Camera Permission

The application requests access to your device camera solely to enable the **QR code scanner**, which is used for importing activation bundles when adding a server.

- Camera access is only activated when you explicitly tap the QR scanner button.
- On **Android**, camera frames are processed entirely on-device using Google ML Kit Barcode Scanning (`com.google.mlkit:barcode-scanning`), which operates without network access. On **iOS**, QR code detection uses Apple's AVFoundation and Core Image frameworks, which are built-in OS frameworks that also operate entirely on-device without network access.
- No camera images or frames are transmitted to any server on either platform.
- The application does not store or save any camera images or frames.
- On iOS, the QR scanner also provides an option to import a QR code image from your photo library using Apple's PHPickerViewController. The selected image is processed entirely on-device using Core Image and is not stored or transmitted.
- You may add a server manually by pasting the activation bundle as text instead. Camera permission is not required for any other function of the application.

---

## 5. Third-Party Libraries

The following third-party libraries are incorporated into the application. Each library is described with respect to its data handling relevance:

| Library | Purpose | Data Handling |
|---------|---------|---------------|
| **Google ML Kit Barcode Scanning** v17.3.0 *(Android only)* | QR code scanning for activation bundle import | On-device processing only. No images or data are sent to Google or any remote server. |
| **AndroidX CameraX** v1.5.3 *(Android only)* | Camera hardware access for QR scanner | Provides camera preview locally. No data is transmitted. |
| **BouncyCastle** v1.83 *(Android only)* | ML-KEM post-quantum cryptography, Argon2id key derivation (Android only) | Cryptographic operations only. No network communication. |
| **AndroidX Security Crypto** v1.1.0 *(Android only)* | Encrypted local storage (EncryptedSharedPreferences) | Local storage only. No data is transmitted. |
| **KotlinCrypto** (random, hmac-sha2) | Secure random generation, HMAC-SHA256 | Cryptographic operations only. No network communication. |
| **Jetpack Compose & AndroidX** | UI rendering, navigation, lifecycle management | UI framework only. No data is transmitted. |
| **kotlinx-serialization-json** | JSON serialization for local data models | Local data handling only. No network communication. |
| **kotlinx-datetime** | Date and time formatting | Local operations only. No network communication. |

On iOS, cryptographic operations (ML-KEM, AES-256-GCM, Argon2id) are performed using pure Kotlin implementations bundled with the application. No third-party cryptographic library is required on iOS. Camera access and QR code scanning use Apple's built-in AVFoundation and Core Image frameworks.

---

## 6. Android Cloud Backup

Android's Auto Backup feature (`android:allowBackup="true"`) may back up data to your Google account's cloud storage (Google Drive). The following rules apply:

- **Primary server data (EncryptedSharedPreferences) is excluded from Auto Backup.** The Android Keystore master key used to encrypt the primary storage is hardware-bound to the originating device and cannot be restored on a new device. Backing up the encrypted preference files without the key would produce unreadable data; they are therefore excluded by configuration (`res/xml/backup_rules.xml` and `res/xml/data_extraction_rules.xml`).
- **The SPKB backup file** (`spk_backup.spkb` in the app's files directory), if present, is included in Auto Backup. This file exists only if you have previously used the Backup & Restore feature to export your data. It is independently encrypted with your chosen passphrase using Argon2id key derivation and AES-256-GCM authenticated encryption, and is not readable without that passphrase.
- The same exclusion rules apply to **Android device-to-device transfer** (Android 12+ data extraction rules). EncryptedSharedPreferences are excluded from direct device transfers for the same reason; only the SPKB file is included.
- Any backed-up data is associated with **your own Google account** and is accessible only to you.
- This backup is governed by [Google's Privacy Policy](https://policies.google.com/privacy), not this policy.

You can disable Auto Backup for this or all applications in your Android device settings.

---

## 7. iOS iCloud Keychain Sync

On iOS, server configurations and application settings are stored in the iOS Keychain with the synchronization attribute enabled (`kSecAttrSynchronizable = true`). This means the data is automatically synchronized through iCloud Keychain to all iOS devices signed in to the same Apple ID.

- iCloud Keychain is end-to-end encrypted by Apple. Apple cannot access the stored content. Access requires both the Apple ID credentials and the device passcode (or iCloud Security Code).
- This synchronization is governed by [Apple's Privacy Policy](https://www.apple.com/legal/privacy/) and the iCloud Terms of Service, not this policy.
- You can disable iCloud Keychain synchronization in iOS Settings > [your name] > iCloud > Passwords and Keychain (the exact label may vary by iOS version).
- For migration to a device on a different Apple ID, or for explicit user-controlled backups, the Backup & Restore feature provides passphrase-encrypted SPKB bundle export and import that operates independently of iCloud.

---

## 8. Permissions Summary

| Permission | Reason |
|------------|--------|
| `INTERNET` *(Android)* | Required to send UDP knock packets to configured servers and STUN requests for WAN IP detection. |
| `CAMERA` *(Android)* | Required only for QR code scanning to import an activation bundle. Not used for any other purpose. |
| `ACCESS_NETWORK_STATE` *(Android)* | Required to determine network connectivity and identify the appropriate local IP address for a given network interface. |
| `NSCameraUsageDescription` *(iOS)* | Camera access is requested only for QR code scanning to import an activation bundle. Not used for any other purpose. |

---

## 9. Children's Privacy

This application is not directed at children under the age of 13 (or the applicable minimum digital age in your jurisdiction). The application does not knowingly collect any information from children. As stated throughout this policy, the developer collects no personal information from any user.

---

## 10. Data Retention

The developer retains no user data because no user data is collected. All data (server configurations, settings, in-session logs) is stored locally on your device and is deleted when you uninstall the application or clear the application's data through your device settings.

---

## 11. International Users

This application does not transmit personal data to any developer-controlled servers in any jurisdiction. As no data collection occurs, there is no cross-border data transfer to the developer. If you use public STUN servers or transmit knock packets to remotely hosted servers, the data handling rules of those third-party services and servers apply. On iOS, data stored in iCloud Keychain may be processed in Apple's infrastructure in accordance with Apple's Privacy Policy.

---

## 12. Changes to This Privacy Policy

If this privacy policy is updated, the revised policy will be published with an updated effective date in the application's repository and app store listing. Because no data is collected, changes are unlikely to affect users materially. Continued use of the application after an update constitutes acceptance of the revised policy.

---

## 13. Contact

If you have any questions about this privacy policy or the application's data handling, please open an issue in the project's public repository:

**Repository:** [https://github.com/secured-port-knock/spk-kmp](https://github.com/secured-port-knock/spk-kmp)

---

*This privacy policy applies to the SPK Client application as distributed through the Google Play Store and Apple App Store.*
