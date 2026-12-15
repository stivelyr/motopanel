# MotoPanel

Full-screen electric motorcycle dashboard: universal Fardriver telemetry, embedded Android Auto projection, Navigation tab with OpenStreetMap live map + route planner, media control with artwork and animated synced lyrics.

Site: https://stivelyr.github.io/motopanel/

## Latest test build — v26

MotoPanel v1.4.0 native phase 2, v26 (versionCode 26, tests 477/477), 33,136,766 B.
SHA-256 `c70fd092193f053eed14ddc4befc67cfad8458baaedf6f56cda79131016c35f0`
Package `app.motopanel.navtheme.fieldtest` — installs over v25. Old v1.3.60 users: uninstall first (different key/package), back up data.

- Portrait Android Auto black-screen fix attempt (stable split/surface, decoder rebind on rotate) — phone proof pending
- Navigation tab: turn-by-turn there, nothing floating over projection; OSM live map, search, route planner, reroute
- Media redesign: artwork hero, blurred backdrop, seek, swipe cover/lyrics
- Lyrics: animated, borderless, synced/word; BetterLyrics, Unison, YouLyPlus, lrc.red, LRCLIB, KuGou, NetEase, QQ, lyrics.ovh, Musixmatch (own key); provider settings in Settings
- v25 lyrics: frame-driven smooth scroll/sweep, no blur on lines — smoothness phone proof pending
- v26: portrait AA smaller — 45% split default (Compact 40% / Large 58%), corrected Auto DPI so AA rail/icons shrink, dashboard fills portrait area; Android Auto advanced settings (resolution/fps/DPI + portrait DPI/margins/codec/audio/mic/touch calibration/EV/diagnostics copy/reset) in Settings -> Navigation

Download the single APK from GitHub Releases: https://github.com/stivelyr/motopanel/releases/download/v26/MotoPanel-v1-4-0-native-phase2-v26-debug.apk (verify SHA-256 after download).
