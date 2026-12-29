<div align="center">

# BodyaGram

![Status](https://img.shields.io/badge/STATUS-OPERATIONAL-green?style=for-the-badge&logo=telegram)
![Platform](https://img.shields.io/badge/PLATFORM-ANDROID-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Base](https://img.shields.io/badge/BASED_ON-TELEGRAM_SOURCE-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)
![Integration](https://img.shields.io/badge/INTEGRATION-SERVER_UPLINK-red?style=for-the-badge&logo=server)

<p>
A modified Telegram client for Android integrated with the BodyaSync self-hosted media ecosystem.
</p>

</div>

---

## Overview & Ecosystem Architecture

**BodyaGram** is a custom fork of the official Telegram Android client, designed to work alongside [BodyaSync-Compose](https://github.com/Bogdan8266/BodyaSync-Compose) (the Jetpack Compose Android gallery client) and [BodyaSync-Server](https://github.com/Bogdan8266/BodyaSync-Server) (the Python/FastAPI backend), replacing the legacy [BodyaSync-Gallery](https://github.com/Bogdan8266/BodyaSync-Gallery).

Standard mobile messaging requires media files to be stored locally on the device before uploading. BodyaGram solves this by establishing a direct uplink to your self-hosted BodyaSync server. Users can browse remote media libraries directly within the chat interface and dispatch files without downloading them to the phone first.

### How It Works
1. **Remote Browsing:** The client fetches lightweight WebP thumbnails cached in the server's RAM, keeping browsing fast and preventing local disk bloat.
2. **Command Dispatch:** When a user selects a file to send in a chat, BodyaGram transmits the file identifier and target chat ID to the backend API.
3. **Server-Side Delivery:** The backend retrieves the full-resolution file from storage (`Originals`) and uploads it directly to the specified Telegram chat via an integrated Telethon Userbot.

This architecture eliminates mobile traffic overhead for uploads and allows seamless sharing of large media libraries from low-storage mobile devices.

---

## Key Features

* **Integrated Server Picker:** Adds a dedicated server attachment option alongside the standard Android file picker.
* **Direct Remote Library Access:** Browse the server's `Originals` directory using ultra-lightweight (~5–10 KB) cached previews.
* **Media Type Indicators:** Clear visual markers distinguishing video files from static images.
* **Automatic Chat Context Detection:** Automatically resolves the active chat ID and passes it to the backend for targeted delivery.
* **Zero-Device-Traffic Uploads:** Full-resolution photos and videos are transmitted directly from the server's network connection to Telegram's servers, bypassing mobile data limits.

---

## Telegram API Compliance

This project is built on the open-source [Telegram for Android](https://play.google.com/store/apps/details?id=org.telegram.messenger) codebase. Anyone compiling or distributing a custom build must adhere to the official Telegram API Terms of Service:

1. **API Credentials:** [Obtain your own `api_id` and `api_hash`](https://core.telegram.org/api/obtaining_api_id). Do not reuse credentials from other builds.
2. **Naming:** Do not name your derivative application "Telegram." Clearly indicate to users that it is an unofficial client.
3. **Branding:** Do not use the official Telegram logo (the white paper plane in a blue circle). Provide custom application icons and assets.
4. **Security:** Follow the [MTProto Security Guidelines](https://core.telegram.org/mtproto/security_guidelines) to ensure user data and session keys remain protected.
5. **Licensing:** Comply with the GNU GPL license by publishing the source code of any modified builds you distribute.

**Reference Documentation:**
* [Telegram API Manuals](https://core.telegram.org/api)
* [MTProto Protocol Specifications](https://core.telegram.org/mtproto)

---

## Build Instructions

To support [reproducible builds](https://core.telegram.org/reproducible-builds), placeholder configuration files are included in the repository and must be replaced with your own keys before compiling.

### Prerequisites
* Android Studio (Latest Stable)
* Android SDK
* Android NDK (refer to `build.gradle` for the required version)

### Compilation Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Bogdan8266/BodyaGram.git
   ```

2. **Add signing keys:**
   Place your `release.keystore` file into the `TMessagesProj/config` directory.

3. **Configure keystore credentials:**
   Define the following properties in `gradle.properties`:
   * `RELEASE_KEY_PASSWORD`
   * `RELEASE_KEY_ALIAS`
   * `RELEASE_STORE_PASSWORD`

4. **Configure Firebase:**
   * Create a project in the [Firebase Console](https://console.firebase.google.com/).
   * Register two Android applications using the package names `org.telegram.messenger` and `org.telegram.messenger.beta` (or your custom application IDs).
   * Enable Firebase Cloud Messaging (FCM).
   * Download `google-services.json` and place it inside the `TMessagesProj` directory.

5. **Open in Android Studio:**
   Launch Android Studio and select **Open** (do not use *Import Project*) to load the repository.

6. **Set API credentials:**
   Open `TMessagesProj/src/main/java/org/telegram/messenger/BuildVars.java` and populate `APP_ID` and `APP_HASH` with the values obtained from `my.telegram.org`.

7. **Build the APK:**
   Select **Build > Make Project** or generate a signed APK/Bundle via the Build menu.

---

## Localization

Translations are managed through the official Telegram translation platform at [translations.telegram.org/en/android/](https://translations.telegram.org/en/android/).

---

<div align="center">

*Based on the official Telegram for Android source code.*  
*Modified for integration with the BodyaSync self-hosted ecosystem.*

</div>
