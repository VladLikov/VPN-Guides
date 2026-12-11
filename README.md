# ВПН — и точка: instructions

Instructions shown in the iPhone and iPad app. The Mac app hides its Instructions section while no guide lists `mac`. The apps download `manifest.json` and the Markdown files it lists from this repository and keep a bundled copy for offline use.

## manifest.json

```json
{
  "id": "action-button",
  "devices": ["iphone"],
  "localizations": {
    "en": { "title": "…", "subtitle": "…", "file": "guides/en/action-button.md" },
    "ru": { "title": "…", "subtitle": "…", "file": "guides/ru/action-button.md" }
  }
}
```

- `id` stays the same across edits: Spotlight, Handoff and the bundled copy use it.
- `devices` lists where the instruction is shown: `iphone`, `ipad`, `mac`. Without the key it is shown everywhere.
- `localizations` has one entry per app language. The app picks its own language, then English.
- Each guide lives in `guides/<language>/<id>.md`.

After changing the guides, refresh the bundled copy in the app (`script/update_bundled_guides.py`).
