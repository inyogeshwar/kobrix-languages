# Kobrix Languages — Agent Guide (`AGENTS.md`)

- **Purpose:** Remote runtime translation packs for **Kobrix Code** (`com.kobrix.code`).
- **Index:** `index.json` (`format: kobrix-language-index`, `format_version: 1`).
- **Base keys:** `languages/en/en.json` — keep every language file's keys aligned with `en.json`.
- **RTL languages:** Set `"rtl": true` in `index.json` for Arabic (`ar`), Persian (`fa`), Urdu (`ur`), etc.
- **Zero rebuild needed:** Pushing to `main` makes updated packs instantly available inside the app via **Settings → Appearance → Language Packs → Refresh**.
- **Git privacy:** Commit using your GitHub noreply email.
