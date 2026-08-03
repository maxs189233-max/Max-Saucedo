# The Bulk Log

A single-page web app for tracking a lean bulk: daily calories/protein, a weekly
workout split, and weigh-ins. Built as a static HTML/CSS/JS app with no
dependencies or build step — all data is saved locally in the browser via
`localStorage`.

## Features

- **Nutrition** — quick-add common meals or log custom ones, tracked against a
  2800 kcal / 140g protein daily target with progress bars.
- **Fitness** — a fixed 7-day workout split (push/pull/legs + accessory +
  rest days) with a checklist per exercise, and 3x/week body-weight logging.
- **History** — day/week/month/all-time views with average calories/protein,
  a per-day calorie bar chart, and a full log table.

## Running it

No install or build required — it's a single static file.

```bash
# open directly
open index.html          # macOS
xdg-open index.html      # Linux

# or serve it locally
python3 -m http.server 8000
# then visit http://localhost:8000
```

It also works as an installable iOS/Android home-screen app (it includes
`apple-mobile-web-app` meta tags and a theme color) — open it in a mobile
browser and use "Add to Home Screen."

## Customizing

Everything is configured near the top of the `<script>` in `index.html`:

- `CAL_TARGET` / `PRO_TARGET` — daily calorie and protein goals.
- `WORKOUTS` — the 7-day split, keyed by day of week (0 = Sunday).
- `QUICK` — the quick-add meal presets.

## Data

All entries (meals, completed exercises, weigh-ins) are stored in the
browser's `localStorage` under the key `bulklog`. Nothing is sent to a
server, so data is local to the browser/device it's used on.
