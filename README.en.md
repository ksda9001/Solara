# Solara (光域)

[简体中文](README.md)

A modern lightweight web player with responsive desktop/mobile layouts backed by Cloudflare Pages Functions for access control, proxy requests, and cover-art color extraction.

![Interface preview](Preview.gif)

The current implementation depends on upstream music-service availability and authorization. Only play or download audio you have the rights to use. This documentation review did not call a music service, play/download media, or deploy the site.

## Features

- Light and dark glass-style themes, including colors derived from current cover art.
- Refined portrait mobile layout and responsive desktop controls.
- Search and provider selection with pagination and queue management.
- Browser-local queue and favorites, with list/track repeat and shuffle preferences.
- Synchronized lyric view, controls for supported lock-screen media sessions, and a debug-log panel.
- Queue and favorites import/export for backup or migration.
- Quality-selection and authorized download controls where available from the provider.
- A lightweight Cloudflare Pages Functions backend and optional password gate.

## Deployment and configuration

The original project recommends Cloudflare Pages as a static-site host with Functions. Fork or clone the repository, configure a Pages project from that source, and review its Functions settings and logs. No deployment was performed during this documentation update.

- API base configuration lives in [js/index.js](js/index.js), at API.baseUrl. The current code points to the local proxy path.
- The EXPLORE_RADAR_GENRES list in the same file controls the categories used by the exploratory playlist feature.
- [functions/_middleware.ts](functions/_middleware.ts) and [functions/api/login.ts](functions/api/login.ts) support the optional password gate. In a deployment, the historical README uses a PASSWORD environment variable; keep the value out of source control.
- The browser stores queue/favorite data and preferences locally. Export needed lists before clearing browser storage. Switching browsers or storage scopes does not automatically transfer local data.

## Layout

| Path | Purpose |
| --- | --- |
| [index.html](index.html), [login.html](login.html) | Player and sign-in pages |
| [css](css) | Desktop/mobile layouts and common styling |
| [js/index.js](js/index.js) | Player state, controls, search, exploration, and local storage |
| [js/mobile.js](js/mobile.js) | Mobile interaction |
| [functions](functions) | Password middleware, login, proxy, palette processing |

## Troubleshooting

If search or playback is unavailable, distinguish an upstream service outage from local UI or configuration issues. The application does not provide its own music rights, catalog availability, or service uptime guarantee. Preserve exports before clearing storage. The [Chinese README](README.md) includes interface screenshots and additional historical notes.

## Credits

- GD音乐台 (music.gdstudio.xyz), credited in the original README for its API.
- Linux.do user 牛就是牛 (@ufoo) for [the original inspiration](https://linux.do/t/topic/942415).

## License

The original README declares **CC BY-NC-SA**, requiring attribution, non-commercial use, and share-alike terms. It does not contain a separate license file or specify a license version; consult the project's original terms. Third-party music, cover art and service content are not automatically licensed by this project's code license.
