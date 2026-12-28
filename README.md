# MyNotification

MyNotification is a searchable, on-device inbox for Android messaging notifications. It groups notifications by app and conversation so you can find a message preview after you dismiss it from the notification shade. No separate account is required.

[Download the latest Android APK](https://github.com/du-52/MyNotification-releases/releases/latest) · [Browse all releases](https://github.com/du-52/MyNotification-releases/releases)

**Supported apps** include WhatsApp, Telegram, Messenger, Instagram, Microsoft Teams, Discord, and WeChat.

## Get started

1. On a device running Android 7.0 (API 24) or later, open the latest release and download the `.apk` file under **Assets**.
2. Open the APK and follow the Android installation prompts. If prompted, allow installation from the browser or file manager you used.
3. Open MyNotification and grant **Notification access** in Android settings. This permission lets the app read notification content, which may include sensitive information.
4. Select the apps you want to capture in MyNotification settings. To verify capture, have someone send you a message that produces a new Android notification, then open the corresponding app entry in MyNotification.

## What gets saved

Capture starts once notification access is enabled. MyNotification reads the previews that Android delivers. It cannot import earlier conversations or recover text that the messaging app omitted from a preview. If a conversation produces no notification, there is no new entry to save.

A saved preview can remain in the inbox even if the sender later withdraws the message. Use the retention settings to limit how long entries are kept, or delete individual entries from the conversation timeline. You can also set a PIN to lock the inbox when you leave the app.

## How it works

| Component | Responsibility |
| --- | --- |
| Android notification listener | A Kotlin `NotificationListenerService` filters incoming events by source app and extracts available sender, group, message, and timestamp fields. |
| Local storage | `NotificationStore` encrypts notification records with AES-256-GCM using a key managed by Android Keystore. Records stay in the app's private storage. |
| React Native interface | A native module exposes saved records and settings to the inbox, search view, and conversation timelines. |

Notification capture and search run locally. Optional media access lets MyNotification look for associated files on the device. A notification preview alone does not guarantee that the original attachment is available.

## Releases and updates

This repository distributes Android APKs through GitHub Releases and hosts the [update manifest](./version.json). The app fetches the manifest from GitHub and compares its `version` field with the installed version. When a newer release is available, you can open the download link from `apkUrl` and install the update through Android.
