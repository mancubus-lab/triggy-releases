## TriggyApp 1.0.0

First public release. TriggyApp forwards SMS and app notifications (Viber, banking apps and more) to a Telegram chat, channel or topic that you control.

### Highlights
- Rules: source (SMS, a specific app, or any app), sender or chat name filter, keyword include and exclude lists, title, tags, aliases.
- Reliable delivery: retry queue with backoff, rate-limit notice, optional background service, restarts after a reboot.
- Private by design: no server, no analytics. The bot token and rules are encrypted on the phone and excluded from backups.
- RCS chats are covered through the messaging app's notifications, without sending plain SMS twice.

### Install
1. Download `TriggyApp-1.0.0.apk` and allow installing from this source when Android asks.
2. Create a bot with @BotFather, paste its token in the app, grant SMS permission and notification access.
3. Add a rule and press "Send test message".

Requires Android 6.0 or newer.

### Verify the download
SHA-256 of `TriggyApp-1.0.0.apk`:

```
1bd1ee842c3e2f96e38780f9ba830e102de8b2f6a41b7dd71e02895822bcbdce
```

Signing certificate SHA-256: `e7b37a2a51cefb480bd3c9fcbe415f43b2d6389d954f555dbde36732667b62b9`

Privacy policy: [mancubus-lab.com/triggy/privacy](https://mancubus-lab.com/triggy/privacy/)
