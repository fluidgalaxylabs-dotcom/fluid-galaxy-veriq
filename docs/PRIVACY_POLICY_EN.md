# VERIQ – Privacy Policy (Google Play Preparation)

> **Important Status Note:** This privacy policy was prepared by reviewing the source code in `C:\Users\baysa\AndroidStudioProjects\CodeFlow` and verified line-by-line against actual app behavior. Before publishing on Google Play, fill in the **Public Privacy Policy URL** below with your live public HTTPS address.

---

## 1. Application and Developer Information

- **Application Name:** VERIQ
- **Application ID (`applicationId`):** `com.fluidgalaxy.codeflow`
- **Developer / Company:** Fluid Galaxy Labs
- **Official Contact and Support Email:** [fluidgalaxylabs@gmail.com](mailto:fluidgalaxylabs@gmail.com)
- **Version:** `1.6.0` (`versionCode: 9`)
- **Public Privacy Policy URL:** `[TO BE FILLED BEFORE PUBLISHING – Public HTTPS URL]`

---

## 2. Notification Access and OTP Detection

VERIQ accesses notifications authorized by the user through Android's system **Notification Access (`BIND_NOTIFICATION_LISTENER_SERVICE`)** via `OtpNotificationListenerService`. **Without Notification Access permission, the app's notification-based OTP detection cannot function.**

- **Supported Sources (`SourceRegistry`):** SMS/messaging apps (Google Messages, Samsung Messages, etc.), WhatsApp (`com.whatsapp`, `com.whatsapp.w4b`), and supported email apps (Gmail, Outlook, Samsung Email, etc.). Notifications from social media, games, and other unsupported apps are skipped without scanning.
- **Strictly On-Device Processing (`OtpParser`):** Notification titles (`EXTRA_TITLE`) and text fields (`EXTRA_TEXT`, `EXTRA_BIG_TEXT`) of supported apps are processed transiently in device memory (RAM) solely to extract verification codes (OTP).
- **Protection of Non-OTP Content:** Notification bodies, phone numbers, email addresses, and non-OTP personal messages are never saved to any database or persistent file, used for any other purpose, or transmitted to any server.
- **Source Message Integrity:** VERIQ does **not delete, forward, or alter** the underlying messages in source apps (SMS, WhatsApp, Gmail, Outlook, etc.).
- **Optional Auto Mark as Read (`NotificationMarkAsReadHelper`):** The **Otomatik Okundu İşaretle** (`auto_mark_as_read`) preference in Settings is **disabled (`false`) by default**. Only when manually enabled by the user—and only after an OTP is detected and copied to the clipboard—does VERIQ inspect notification actions for an explicit, safe `"Okundu"` / `"Mark as read"` `PendingIntent` and trigger it once. Actions such as Reply, Archive, Delete, or Mark as unread are strictly blocked. Opaque tracking keys remain strictly in RAM (`128` max capacity) with no message body or OTP stored.
- **VERIQ Notification Actions (`CopyOtpReceiver`):** Within VERIQ's own OTP notification, **Bildirimi Kapat** cancels only that VERIQ notification and **Kopyala** copies only that notification's OTP code again. Neither alters source app notifications or OTP history.

---

## 3. Clipboard Usage

- **Writing to Clipboard (`OtpClipboardHelper`):** Detected OTP codes are written to the clipboard via `ClipboardManager.setPrimaryClip` when **Auto Copy** (`auto_copy`) is enabled or when the user taps **Kopyala** on the Home screen or VERIQ notification.
- **Auto Clipboard Clear and Protection:** When the configured timeout expires (`30s`, `1m`, `5m`; inactive when set to `Off`), VERIQ compares `ClipboardManager.primaryClip` in memory strictly against the last copied OTP code (`currentClipboardText == code`) so user-copied data is never erased. If different text is in the clipboard, VERIQ leaves it untouched; other clipboard contents are never inspected, stored, logged, or sent externally. Only when the same OTP code remains is the clipboard cleared (`""`).
- **Android System Behavior:** On Android 10+ background clipboard access may be restricted by the OS, and on Android 12+ (API 31+) the OS may display a system clipboard access notification; VERIQ handles OS restrictions gracefully without crashing.
- **Sensitive Flag and Ownership Tracking (1.6.0):** The copied code is flagged as sensitive so Android 13+ keyboard/clipboard previews hide it. When Android 10+ blocks reading the clipboard in the background, VERIQ reads nothing and clears the clipboard only if no clipboard change was observed after its own copy. Because the system may delay that change signal in the background, content copied at that moment may rarely be cleared as well.
- **Last Code Lifetime (1.6.0):** The last code shown on the Home screen is kept only for the clipboard-clear duration (at most 10 minutes) and is then removed from storage. With Auto Copy off, the notification and vibration still work; the code is written to the clipboard only when you tap Copy.
- **Android 15+ Sensitive Notification Protection:** The system hides the content of some verification-code notifications from other apps, so VERIQ cannot read those codes. In that case only an on-device counter and last-seen time are kept (no content or code), and an info card is shown on the Permissions screen. In the classic notification theme the code is not shown on the lock screen when your lock-screen setting hides sensitive content.

---

## 4. OTP History and Local Storage

VERIQ stores all persistent settings and history strictly on the user's device inside Android Jetpack Preferences DataStore (`otp_clipboard_settings.preferences_pb`):

- **OTP History (`otp_history_entries`):** Stores only timestamp (`timestampMs`), source category (`SMS`, `WHATSAPP`, `EMAIL`), and operation status (`COPIED`, `AUTO_PASTED`, `DETECTED`), limited to `200` entries and automatically pruned per user retention settings (`1 Day`, `7 Days`, `30 Days`, or `Unlimited`). **Actual verification codes and message contents are never saved in OTP history.**
- **Last Detected OTP (`last_otp_code`, `last_otp_source`, `last_otp_timestamp`):** Kept locally in DataStore solely to show and re-copy the latest code on the Home card; reset immediately when the user taps **Temizle**.
- **User Preferences & Counters:** `auto_copy`, `show_notification`, `vibration`, `auto_mark_as_read`, `clear_timeout`, `sms_enabled`, `whatsapp_enabled`, `email_enabled`, `daily_count`, `last_count_day`, `history_retention_days`, `has_seen_disclaimer`, and `has_accepted_notification_disclosure`.
- **No Server Transmission:** As verified in source code, none of the OTP history records, preferences, or local DataStore files are sent to any server or third party.
- **Cloud Backup & Transfer Disabled:** `android:allowBackup="false"`, `backup_rules.xml`, and `data_extraction_rules.xml` exclude all app data from Android Cloud Backup and Device-to-Device Transfer.
- **Data Deletion:** Users can clear the last code via Home > **Temizle**, delete all OTP history via History > **Tüm Geçmişi Temizle**, or permanently erase all local DataStore data via Android System Settings ("Clear storage") or by uninstalling VERIQ.

---

## 5. Remote Minimum Version Check via GitHub

VERIQ declares `android.permission.INTERNET` and `android.permission.ACCESS_NETWORK_STATE` in `AndroidManifest.xml` solely for minimum version verification (`AppVersionChecker.kt`):

- At startup and on every foreground resume (`ON_RESUME`), VERIQ checks network connectivity via `ConnectivityManager` and performs an uncached **HTTPS GET** request to:
  - `https://raw.githubusercontent.com/fluidgalaxylabs-dotcom/fluid-galaxy-veriq/main/docs/version.json`
- Only `{ "minimumVersionCode": <positive integer> }` is read and compared in memory against the installed `versionCode`.
- **No personal data, notification body, OTP code, analytics event, or device identifier is transmitted**, and the response is never persisted to DataStore.
- The version check never blocks the app: without internet or a valid response the app keeps working; an update prompt appears only if the server reports a newer minimum version. A successful check is not repeated for about 20 minutes.

---

## 6. Third-Party Libraries and SDKs

Per `gradle/libs.versions.toml` and `app/build.gradle.kts`, VERIQ relies solely on Kotlin and official Android Jetpack / Material3 / Compose / DataStore / Palette (on-device brand colour from app icons) / Material Icons Extended libraries. **No advertising, analytics, telemetry, or crash-reporting SDK is included.**

---

## 7. Permission Controls

Users can manage all system permissions anytime via **İzin Merkezi**, **Ayarlar**, or Android System Settings:
- **Notification Access (`NotificationListenerService`):** Controls OTP detection (required for OTP parsing; preceded by Prominent Disclosure).
- **Post Notifications (`POST_NOTIFICATIONS`, Android 13+):** Controls local OTP notifications shown by VERIQ.
- **Battery & Background Settings:** Optional manufacturer-aware system shortcut; never coerced.

---

## 8. Contact Information

For questions or requests regarding this Privacy Policy or VERIQ's local data practices:

- **Developer / Company:** Fluid Galaxy Labs
- **Official Contact and Support Email:** [fluidgalaxylabs@gmail.com](mailto:fluidgalaxylabs@gmail.com)
- **Public Privacy Policy URL:** `[TO BE FILLED BEFORE PUBLISHING – Public HTTPS URL]`
