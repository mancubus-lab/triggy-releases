## TriggyApp 1.1.0

A big update focused on control, reliability and ease of use.

### New
- **Backup:** export your rules, chats and (optionally) the bot token to a passphrase-protected file and import it on another phone. Save it to Google Drive, Telegram or anywhere via the system file picker. Exporting asks for your screen lock first.
- **Message control:** keyword matching modes (contains, whole words, regular expression), hide card numbers and one-time codes, custom message layouts, send to several chats, quiet hours delivered without a sound.
- **Health check:** the app shows whether the notification listener is connected and when the last message arrived, and warns in the background notification if it disconnects. Tap a failed delivery to see what to do.
- **Easy start:** a "Get started" checklist, a collapsing Access card, a searchable app picker with icons.
- **Russian** interface (follows the system language).
- **RCS chats** are forwarded through the messaging app's notifications without sending plain SMS twice.
- **Update check** (optional, once a day) and a **privacy mode** that hides the app from screenshots and recent apps.

### Better
- Faster delivery (expedited sending), retries while no token is saved, Telegram's `retry_after` is honoured, readable error messages, receive time in every message, rate-limit notice with a skipped count.
- Targets Android 15 (SDK 35); backups are excluded so the token never leaves the phone by accident.

### Install and update
Download `TriggyApp-1.1.0.apk` and open it. This version is signed with the same key as 1.0.0, so it installs over it and keeps your settings.

### Verify the download
SHA-256 of `TriggyApp-1.1.0.apk` is in `TriggyApp-1.1.0.apk.sha256`. Signing certificate SHA-256: `e7b37a2a51cefb480bd3c9fcbe415f43b2d6389d954f555dbde36732667b62b9`.

Privacy policy: [mancubus-lab.com/triggy/privacy](https://mancubus-lab.com/triggy/privacy/)
