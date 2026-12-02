# Privacy Policy for Janitor

**Effective Date:** December 2, 2026  
**Application:** Janitor: Intune & Entra Admin (`com.digitalartconception.janitor`)  
**Developer:** Digital Art Conception  

## 1. Overview
Janitor is an enterprise IT administration utility designed for Microsoft Intune and Microsoft Entra ID administrators. Your privacy and organizational security are foundational to the app's design: **Janitor operates with a direct-to-Graph, local-first architecture.** We do not operate developer-hosted backend servers, we do not collect or sell user data, and we do not include third-party advertising or analytics SDKs.

## 2. Information We Do Not Collect
Digital Art Conception does **not** collect, transmit, store, or have access to:
* Your Microsoft Entra ID credentials (Tenant ID, Client ID, or Client Secret)
* Your organization's device records, user directory data, BitLocker recovery keys, or Autopilot hardware hashes
* Your local compliance audit logs, purge runbooks, or app configuration snapshots
* Camera imagery, barcode scan data, or biometric data
* Personal identifiers, advertising IDs, or behavioral analytics

## 3. How Data Is Processed on Your Device
All operational data handled by Janitor remains strictly on your Android device or is transmitted directly between your device and the cloud services you explicitly configure:

* **Microsoft Graph API (Bring Your Own Tenant):** When you enter your organization's Microsoft Entra ID App Registration credentials, Janitor communicates directly with Microsoft's official API endpoints over HTTPS/TLS. Credentials are encrypted locally on your device using Google Tink / AES-256 encryption.
* **Local Databases & Preferences:** Cached fleet data, BitLocker Escrow Vault records, Autopilot hardware hashes, purge queues, and compliance audit history are stored locally in your device's private app storage (Room SQLite and SharedPreferences).
* **Encrypted Backups & Cloud Mirroring:** If you export a `.janitorbackup` snapshot or link a cloud folder (such as Google Drive) via Android's Storage Access Framework or Share sheet, that transfer occurs directly between your device and your chosen storage provider under your own account permissions. Exported tenant secrets are protected with user-defined AES-256-GCM passphrase encryption.
* **Background Automation:** Local background workers (Android WorkManager) poll your configured Microsoft 365 tenant for service health, governance audit events, secret expiry reminders, and scheduled local backups.

## 4. Device Permissions
Janitor requests only the permissions necessary for its administrative features:

* **Camera (`CAMERA`):** Used exclusively for real-time, on-device barcode and QR code scanning (powered by CameraX and on-device Google ML Kit) to capture hardware serial numbers and Autopilot identifiers. No photos or videos are recorded, stored, or uploaded.
* **Notifications (`POST_NOTIFICATIONS`):** Used to deliver local alerts for M365 service health advisories, governance audit events, purge queue status, and automated backup completions.
* **Biometric Authentication:** Optional vault lock uses Android's native BiometricPrompt API. Biometric verification is handled entirely by the Android operating system; Janitor never accesses or stores raw fingerprint or facial data.

## 5. Third-Party Services
* **Microsoft Services:** Use of Microsoft Intune, Entra ID, and Microsoft 365 APIs is governed by your organization's agreements with Microsoft and the [Microsoft Privacy Statement](https://privacy.microsoft.com/).
* **Google Play Services:** If you install Janitor via Google Play, Google may collect standard OS-level diagnostics and crash reports according to your device settings and the [Google Privacy Policy](https://policies.google.com/privacy).

## 6. Data Retention & Deletion
Because all data is stored locally on your device, you have complete control over retention and deletion. You can delete individual tenant profiles, snapshots, or vault records inside the app at any time, or remove all locally stored data permanently by clearing the app's storage in Android Settings or uninstalling Janitor.

## 7. Children's Privacy
Janitor is an enterprise IT administration tool intended solely for professional use by adults and is not directed to individuals under the age of 13.

## 8. Changes to This Policy
We may update this Privacy Policy to reflect new features or regulatory requirements. Any updates will be posted at this URL with a revised effective date.

## 9. Disclaimer & Contact
Janitor is an independent administrative utility and is not affiliated with, sponsored by, or endorsed by Microsoft Corporation.

If you have questions about this Privacy Policy, contact us at:  
**Email:** digitalartconception@gmail.com  
**Developer:** Digital Art Conception
