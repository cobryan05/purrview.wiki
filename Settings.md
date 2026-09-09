# Settings

The gear icon in the top nav. App-wide, not tied to a specific dataset or
image.

- **Storage** — thumbnail cache usage/clearing, timelapse frame purging,
  storage sweep; how many model/training-artifact versions to keep
- **Hotkeys** — the canvas hotkey reference/panel
- **Service status** — health of the backend services (db, inference, tasks,
  stream)

Most storage limits here are soft caps (e.g. thumbnail cache eviction is
oldest-mtime-first once you're over the configured size) — check here first
if disk usage looks higher than expected.
