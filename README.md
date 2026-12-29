# FORTIS TEMPLE — Personal Training & Nutrition Log (v6)

## What's Fixed & New in v6
- **No Duplicate Sessions:** Clicking **Mark Session Complete** for the same date & split updates that day's existing entry instead of creating a second duplicate session.
- **Local Timezone Dates:** Uses your device's local date (`YYYY-MM-DD`) instead of UTC so late-evening workouts export on the right day.
- **Day-Wise Auto Downloads:**
  - **Export Today (Daily)** always includes today's live workout & food log (even if you haven't clicked Complete yet).
  - **Export Last 7 Days (Weekly)** and **Export Last 30 Days (Monthly)** automatically download **separate day-wise JSON files** (one file per date).
- **Food Weight Unit Selector (`g` / `oz`):** Every food row now has a numeric weight box plus a **`g` / `oz`** dropdown that recalculates `kcal` live when you switch units.
