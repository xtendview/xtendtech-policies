# Privacy Policy for InfoBox

**Effective Date:** November 4, 2026  
**Last Updated:** November 4, 2026  

**Application Name:** InfoBox  
**Application ID / Package Name:** `com.askotechlabs.infobox`  
**Developer / Publisher:** AskoTechLabs  

---

## 1. Overview & Core Philosophy

**AskoTechLabs** ("we", "our", or "us") developed **InfoBox** as a private, offline-first personal vault designed to help you organize and safeguard your essential documents, credentials, and personal records. 

Your privacy is the core foundation of InfoBox. **We believe your sensitive information belongs solely to you.** 

* **InfoBox operates 100% offline.**
* **We do not collect, transmit, store, sell, or share your personal data.**
* **There are no user accounts, no cloud servers, no third-party analytics, and no advertising networks.**

---

## 2. Information Storage and Security

### On-Device Storage
All information entered into InfoBox—including personal details (names, dates of birth, phone numbers, addresses), structured records (identity cards, bank account details, insurance policies, property papers), custom fields, tags, and attached files (PDFs, images, camera scans)—is stored **exclusively on your physical device**.

### Encryption
* **Database Encryption:** Your records, metadata, and tags are stored in a local SQLite database encrypted with **SQLCipher using 256-bit AES encryption**.
* **Keystore Protection:** The cryptographic database key is generated randomly on first launch and stored securely in Android's hardware-backed **Android Keystore (Keymaster / TEE / Secure Element)**.
* **PIN Protection:** Your 4-digit PIN is never stored in plain text. It is salted and hashed using **PBKDF2-HMAC-SHA256**. Repeated incorrect attempts trigger exponential on-device lockouts.
* **Isolated File Storage:** Attached documents are imported into InfoBox’s private, sandboxed application directory. Other applications installed on your phone cannot read or access these files.

---

## 3. Permissions & Why They Are Needed

InfoBox only requests the minimum device permissions necessary to perform its core offline functions:

| Permission | Purpose | Data Handling |
| :--- | :--- | :--- |
| **Camera** (`android.permission.CAMERA`) | Allows you to take photos of documents or scan multi-page physical papers directly into the app. | Used only during active capture. Camera frames and photos remain strictly on your device. |
| **Biometrics** (`android.permission.USE_BIOMETRIC`, `USE_FINGERPRINT`) | Enables convenient biometric unlock (fingerprint or face unlock) via Android’s native `BiometricPrompt`. | InfoBox never accesses, processes, or stores your biometric templates. Verification is handled entirely by the Android operating system. |
| **Notifications** (`android.permission.POST_NOTIFICATIONS`) | Allows InfoBox to deliver optional expiry reminders (e.g., driver's licence or policy renewal dates). | Reminders are scheduled locally on the device. Notifications use generic alerts and **never** include personal names, document numbers, or sensitive titles. |

InfoBox explicitly blocks and strips unnecessary permissions, including audio recording (`RECORD_AUDIO`), background location, system alert windows, and external storage access.

---

## 4. Third-Party Services, SDKs, and Analytics

* **No Advertising SDKs:** InfoBox does not integrate any ad networks (such as Google AdMob, Unity Ads, or Meta Audience Network). The app is 100% ad-free.
* **No Analytics or Trackers:** We do not use Google Analytics, Firebase Analytics, Crashlytics, or any third-party tracking libraries.
* **No Network Transmission:** No data entered into InfoBox is ever transmitted over the internet to us or any third party.

---

## 5. Screen Capture Protection

By default, InfoBox enables Android's `FLAG_SECURE` window protection:
* Prevents screenshots and screen recordings of your sensitive vault screens.
* Automatically blanks or blurs InfoBox content in the Android Recent Apps / multitasking overview to protect against shoulder surfing.

---

## 6. Data Retention, Backup, and Deletion

* **User Control:** You have complete ownership and control over your data.
* **Data Deletion:** You can delete individual records, documents, or people at any time. You can also permanently wipe everything in the vault via **Settings $\rightarrow$ Erase all data**.
* **Uninstalling:** Uninstalling InfoBox from your device permanently deletes the encrypted database and all stored documents.
* **No Cloud Recovery:** Because InfoBox has no cloud servers or external backups, deleted data cannot be recovered. We recommend keeping your original physical documents or official digital copies safe.

---

## 7. Children's Privacy

InfoBox does not collect any personal information from anyone, including children under the age of 13 (or under the applicable age of digital consent in your jurisdiction).

---

## 8. Changes to This Privacy Policy

We may update this Privacy Policy from time to time. Any changes will be posted within this document with an updated "Last Updated" date. Continued use of the application signifies acceptance of any revised terms.

---

## 9. Contact Us

If you have any questions, suggestions, or concerns regarding this Privacy Policy or InfoBox's privacy practices, please contact us at:

* **Developer:** AskoTechLabs  
* **Email:** contactus@askotechlabs.com  

