# Telegram Notifier — Chat Notifications for TDLib

**Telegram Notifier** is an independent Android app that turns messages in the
Telegram chats you choose into local notifications. It is built on
[TDLib](https://core.telegram.org/tdlib), the open-source client library that
Telegram publishes for third-party clients.

This repository holds the signed APK builds. There is no source code here.

## What it does

- Sign in with your own Telegram account, then pick the chats, groups, channels,
  or bots you want to be notified about.
- Choose the direction: incoming messages, your own outgoing messages, or both.
- Add filters to skip the notifications you do not want.
- Tap a notification to open the message in an installed Telegram client.
- Works for muted chats, work groups, and channels you only read: they stay quiet
  in your messenger, while this app raises a normal Android notification when a
  matching message arrives.

## Install / update

1. Open [Releases](../../releases) and download the APK from the latest version.
2. Open the file and allow installs from this source if Android asks.
3. Install over the existing version: the APK is signed with the same key as the
   previous builds, so settings and data are kept.

Builds are `arm64-v8a` only, which covers every current phone. If Android refuses
to install an update over an older build signed with a different key, uninstall
the old app first; your selected chats and filters are stored on the device and
will need to be set up again.

## Status of the Google Play listing

The app **is not available on Google Play** at the moment: the listing is
suspended. Updates are published here instead. This repository is the official
update channel until the Play listing is restored.

## Privacy

- Notifications are created on the device. There is no developer-operated server,
  no analytics, no ads, and no crash-reporting SDK.
- The connection to Telegram goes directly from your phone to Telegram's servers.
- Diagnostic logs stay local, are size-bounded and redacted, and are shared only
  if you export them yourself.
- Message text is hidden on the lock screen.

The app needs a foreground service to stay connected and to deliver notifications
promptly. Android shows a persistent notification for that service, and you can
stop it at any time from the app or from Android settings.

## Disclaimer

This is **not** the official Telegram app. It is not affiliated with, endorsed by,
or connected to Telegram Messenger LLP. "Telegram" is a trademark of its
respective owner and is used here only to describe what the app connects to.
