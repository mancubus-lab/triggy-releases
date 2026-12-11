# Agent notes

- PUBLIC repository: releases of TriggyApp only. The source lives in the private `mancubus-lab/triggy-app`.
- Never commit source code, keys, `keystore.properties`, tokens, chat ids or personal data here.
- APKs and checksums are release assets, not commits (`.gitignore` keeps them out); the local folder
  also keeps a copy of every published APK.
- `RELEASE_NOTES_<version>.md` is the body of the GitHub release `v<version>`; publish with
  `gh release create v<version> TriggyApp-<version>.apk TriggyApp-<version>.apk.sha256 --repo mancubus-lab/triggy-releases --title "TriggyApp <version>" --notes-file RELEASE_NOTES_<version>.md`.
- Before publishing, check the APK hash against its `.sha256` file and the signing certificate against the README.
