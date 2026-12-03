# AGENTS.md - Heart Beat Play web/API

Read this before editing `/Volumes/htdocs/CarrotMusic`.

## HeartbeatPlay app UI labels

- `/Volumes/htdocs/CarrotMusic/app-ui-labels.json` is the full manifest of static UI keys used by CarrotMusicApp. Keys must use the `music_app.*` prefix.
- `api.php?action=app_labels&lang=<lang>` serves the resolved app label bundle. It must read `music_app_lang_key` and `music_app_lang_label`; do not mix app labels into the shared `text_label` table.
- Adding, renaming, or removing a static Android UI label requires updating the manifest in the same task. Removed manifest keys are marked `unused` on sync and must not be hard-deleted automatically.
- Keep dynamic music content (song names, artists, albums, genres, lyrics and countries) outside the UI-label bundle.
- Schema changes belong only in `/Volumes/htdocs/CarrotAdmin/install.php` and `/Volumes/htdocs/CarrotAdmin/includes/schema.php`.
- Do not sync or deploy the production manifest/database unless the user explicitly requests deployment; report pending sync work instead.

Follow the workspace-level `/Volumes/htdocs/AGENTS.md` rules for all other work.
