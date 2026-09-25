# One-Line Dungeon legacy URL compatibility

The canonical website is https://onelinedungeon.calimanu.com/, hosted on Cloudflare Workers Static Assets.

This GitHub Pages repository stays enabled because released apps and App Store metadata contain these URLs. Its HTML pages use immediate browser redirects plus visible fallback links. Keep the repository, Pages deployment and existing paths. The old root opens support; privacy and terms open their corresponding documents.

Current website source is in the app project, `Website/public`. Hosting config: `Website/wrangler.jsonc`.

Migration date: 25 September 2026. Pre-migration commit for rollback: `5c22b45d342d28729ebd0b5d4dc597c4941678a5`.
