# Suyori

A self-hosted media platform for discovering, organizing, and watching anime, shows, and movies.

Suyori separates your watch library from your media sources. Keep anime, TV shows, and movies cleanly organized with accurate metadata and watch history, connect your preferred trackers and media providers through plugins, and watch across desktop, mobile, and the browser.

> **Pre-alpha development:** Suyori is under active development and not yet ready for general deployment. Our current focus is delivering a fully verified end-to-end Anime vertical slice (multi-user OIDC login, PostgreSQL persistence across restarts, bidirectional AniList sync, and real browser playback). Follow live progress on the public [Suyori Roadmap](https://github.com/orgs/suyori-project/projects/1).

## What Suyori Aims to Do

- **Keep media types distinct:** Anime uses entry-based ordering and sequel links (like AniList and AniDB) instead of forcing cours into mismatched seasons, while shows and movies keep their own dedicated libraries.
- **Sync cleanly with external trackers:** Track watching, rewatching, paused, completed, dropped, and plan-to-watch states without losing progress or letting partial trackers overwrite your list.
- **Stay modular and extensible:** Connect metadata services, trackers, indexers, storage, subtitles, and playback helpers as independent plugins.
- **Play directly when possible:** Prioritize original quality, styled subtitles, chapters, and HDR, using optional server-side remuxing or transcoding only when a device genuinely needs it.
- **Configure declaratively:** Manage instances through versioned configuration files rather than fragile click-through admin panels.

## Explore

- [Roadmap](https://github.com/orgs/suyori-project/projects/1) — Public issue tracker and current milestone status.
- [Documentation](https://github.com/suyori-project/docs) — Overview, operator concepts, and developer guides.
- [Contracts](https://github.com/suyori-project/contracts) — Pre-release v1 API protocols and configuration schemas for building plugins and clients.
- [Contributing](https://github.com/suyori-project/.github/blob/main/CONTRIBUTING.md) — How to participate, report issues, and submit pull requests.
