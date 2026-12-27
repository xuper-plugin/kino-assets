# kino-assets

Shared images for the plugins of this account (welcome cards, banners). Served from
`https://raw.githubusercontent.com/xuper-plugin/kino-assets/main/...`.

- `telegram/welcome-tv-2.jpg` (1280×720, TV: the QR opens https://t.me/Kinoapptv)
- `telegram/welcome-phone.jpg` (900×1200, phone)

Replacing a file here changes it in every plugin that shows it, with no plugin release. Keep the same names and sizes.

## `config.json`: the switch

`telegram.enabled` turns the whole Telegram announcement on or off in every plugin (the welcome pop-up and the floating button).
- `welcome` / `button`: each part on its own.
- `welcomeVersion`: raise it (1 → 2) to show the welcome once more to everyone, even to people who already closed it.
- `url`, `imageTv`, `imagePhone`: what it opens and shows (https only).
- `exclude`: plugin ids that never show it (e.g. `["megavideo"]`).

A plugin that cannot read this file and never read it before shows nothing.
