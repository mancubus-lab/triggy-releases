# TriggyApp releases

Signed Android builds of **TriggyApp**, a small app by [Mancubus Lab](https://mancubus-lab.com/)
that forwards the SMS and app notifications you choose to your own Telegram chat, channel or topic.

- Download: [latest release](https://github.com/mancubus-lab/triggy-releases/releases/latest)
- About the app and how to install it: [mancubus-lab.com/triggy](https://mancubus-lab.com/triggy/)
- Privacy policy: [mancubus-lab.com/triggy/privacy](https://mancubus-lab.com/triggy/privacy/)

This repository holds only the releases; the source code is private.

## Verify a download

Every release carries `TriggyApp-<version>.apk` and `TriggyApp-<version>.apk.sha256`.

```powershell
(Get-FileHash .\TriggyApp-1.2.0.apk -Algorithm SHA256).Hash.ToLower()
```

All releases are signed with the same key. Signing certificate SHA-256:

```
e7b37a2a51cefb480bd3c9fcbe415f43b2d6389d954f555dbde36732667b62b9
```

Check it with `apksigner verify --print-certs TriggyApp-<version>.apk`.

## If Android blocks the install

Google Play Protect may warn about or block apps installed outside Google Play that ask for SMS
and notification access. Choose *More details* > *Install anyway*. If there is no such option,
pause Play Protect scanning for the install, or install from a computer with
`adb install TriggyApp-<version>.apk`.
