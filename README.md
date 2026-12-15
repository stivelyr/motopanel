# MotoPanel

Full-screen electric motorcycle dashboard: universal Fardriver telemetry, embedded Android Auto projection, Navigation tab with OpenStreetMap live map + route planner, media control with artwork and animated synced lyrics.

Site: https://stivelyr.github.io/motopanel/

## Latest test build — v25

MotoPanel v1.4.0 native phase 2, v25 (versionCode 25, tests 474/474), 33,209,543 B.
SHA-256 `8a73cf41b1d43a8bb3b9cb0eee3e62cbc7104fb27bbab7dd88df6639fc0b9eb5`
Package `app.motopanel.navtheme.fieldtest` — installs over v24. Old v1.3.60 users: uninstall first (different key/package), back up data.

- Portrait Android Auto black-screen fix attempt (stable split/surface, decoder rebind on rotate) — phone proof pending
- Navigation tab: turn-by-turn there, nothing floating over projection; OSM live map, search, route planner, reroute
- Media redesign: artwork hero, blurred backdrop, seek, swipe cover/lyrics
- Lyrics: animated, borderless, synced/word; BetterLyrics, Unison, YouLyPlus, lrc.red, LRCLIB, KuGou, NetEase, QQ, lyrics.ovh, Musixmatch (own key); provider settings in Settings
- v25 lyrics: frame-driven smooth scroll/sweep, no blur on lines — smoothness phone proof pending

Download from the site (APK stored as split base64 parts under `downloads/`, reconstructed in browser; verify SHA-256 after download).
