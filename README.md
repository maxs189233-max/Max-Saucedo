# The Bulk Log

A single-page web app for tracking a lean bulk: daily calories/protein, a weekly
workout split, and weigh-ins. Built as a static HTML/CSS/JS app with no
dependencies or build step — all data is saved locally in the browser via
`localStorage`.

## Features

- **Food Log** — iOS-style day strip for the current week, goal rings
  (2800 kcal / 140g protein / 350g carbs / 90g fat), and meals organized into
  Breakfast / Lunch / Dinner / Snack sections. Add food via quick-add presets
  or a custom form (bottom sheet, opened from any meal or the floating +
  button), with per-item and per-meal macro chips and a Nutrient Totals
  summary. All values accept decimals, and tapping a logged food reopens
  the sheet to edit it in place.
- **Insights** — dashboard cards: logging streak, calorie balance with 7-day
  average, stacked macro bar chart by day, weight trend line, and
  days-goal-met trackers for calories and protein.
- **Fitness** — a 7-day muscle-gain plan (Push / Pull / Legs / Upper /
  Lower + Core with rest days) with a per-day exercise checklist, weigh-in
  logging, a calisthenics log (pull-ups, push-ups, dips, squats, sit-ups,
  lunges, burpees — rep entries accumulate into per-exercise day totals,
  with best-day / all-time stats and a 7-day chart each), and a weekly
  plan overview.
- **History** — week / month / year views with average calories and
  protein, days logged, weight change, calisthenics rep totals, a
  color-coded calorie chart, a full log list, and weekly progress photos
  (compressed and stored on-device in IndexedDB, with a full-screen
  viewer and delete).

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

- `CAL_TARGET` / `PRO_TARGET` / `CARB_TARGET` / `FAT_TARGET` — daily goals.
- `PLAN` — the 7-day workout plan, keyed by day of week (0 = Sunday).
- `QUICK` — the quick-add food presets (with full macros).

## Data

All entries (meals, completed exercises, weigh-ins) are stored in the
browser's `localStorage` under the key `bulklog`. Nothing is sent to a
server, so data is local to the browser/device it's used on.
