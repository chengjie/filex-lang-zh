# Simplified Chinese language pack for filex

This community-maintained pack translates [filex](https://github.com/BRF-Tech/filex) into Simplified Chinese (`zh`). It contains translations only and requests no permissions. It has no executable code or runtime dependencies. BRF Tech does not maintain this translation.

## Installation

1. In the filex admin panel, go to **Plugins → Apps → Install an app → GitHub repository**.
2. Enter `chengjie/filex-lang-zh` and tag `v0.3.0`. You can also upload [filex-app.json](https://github.com/chengjie/filex-lang-zh/releases/download/v0.3.0/filex-app.json) directly.
3. Select Chinese in your account language settings.

If you already have `filexnas-lang-zh` installed, update the existing app. The app ID has stayed the same.

## Changes in 0.3.0

Simplified Chinese now covers the mobile and desktop interfaces supported by filex v0.75.0, including settings, notifications, tray menus and dialogs. New translations also cover document locks, bulk renaming, Nextcloud imports, AI search, file integrity checks and email verification. The WebDAV guidance reflects the new behavior of file locks and deleted files.

Compared with [v0.2.11](https://github.com/chengjie/filex-lang-zh/compare/v0.2.11...v0.3.0), this release adds 1,353 keys, revises 18 translations and removes one obsolete key.

## Compatibility and scope

| Catalogue | Applicable Chinese strings translated |
| --- | ---: |
| filex v0.75.0 | 9,072 / 9,072 |
| filex v0.75.0 with filexnas extensions | 9,328 / 9,328 |

The filex validator reports 256 extra keys on stock filex. These are for filexnas extensions and are ignored on stock installations. Both catalogues passed syntax, placeholder and plural checks. These counts apply to the versions listed above. Newer releases may show English for new strings.

The pack covers the file explorer, administration, public pages, server messages and client strings exposed by filex. Third-party apps such as Office editor and draw.io manage their own menus. The pack supports saved `zh-CN` and `zh-Hans` preferences and does not include a separate Traditional Chinese translation.

## Version numbering

The public 0.x series began at 0.1.0 and carried forward the previous 1.5.3 translations. If an older 1.x installation does not offer the update, you may need to uninstall that pack and install this version explicitly. Historical tags remain available.

## Maintenance

This repository distributes the manifest maintained in the filexnas project's `language-packs/zh/filex-app.json`. Each release is checked against the target catalogue with `scripts/i18n-validate.mjs --complete --plurals`. Automated checks cannot assess every phrase in context.

Please [report translation issues](https://github.com/chengjie/filex-lang-zh/issues) with the filex version, screen and suggested wording. Leave out private documents, credentials and sensitive screenshots.

## License

MIT. See [LICENSE](LICENSE) for the original notices.
