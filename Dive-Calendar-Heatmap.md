# Dive Calendar Heatmap

Opened from the **more options menu** (three-dot button) in the Dives tab toolbar (**Calendar**). It presents one year of your diving activity as a set of month-by-month calendars, with each day shaded to reflect how much diving you did that day. It's a fast way to spot diving patterns — how consistently you dive across a season, busy stretches, and gaps in your logging.

## What's shown

The view focuses on a single year at a time and is organized top to bottom as follows:

- **Year selector** at the top, with left and right arrows to move between years. The view opens on the current calendar year, even if it has no dives yet — use the arrows to jump to a year that does. The arrows themselves only ever jump to years that contain dives; an arrow is dimmed when there is no earlier or later year with dives to move to.
- **Current streak** capsule (a flame icon and a day count, such as "1 day" or "12 days"), shown beside the year selector when you have an active streak of consecutive diving days ending today. It stays hidden when there is no active streak.
- **Year summary** row with three totals for the selected year:
  - **Dives** — the number of dives logged that year.
  - **Time** — total time underwater for the year, shown as minutes, or as hours and minutes once it reaches a full hour (for example, "42min" or "1h 20min"), written in the app's language.
  - **Sites** — the number of distinct dive sites visited that year.
- **Legend** explaining how to read the calendars (see below).
- **Monthly calendars** for every month of the selected year, from January through December. Each month is shown as its own small calendar grid with weekday headers. Weeks start on Monday, and the Saturday and Sunday column headers are tinted cyan.

**On Mac:** the months are shown side by side, as many per row as fit at a readable width (usually two), and the year summary and legend share one line when there is room. See [BlueDive on Mac](BlueDive-on-Mac).

## Reading a day cell

Each day is a cell showing the day number. Days with no dives appear plain. Days with dives are filled with colour, and the fill gets more intense as the day gets busier:

- A single dive shallower than 20 m (66 ft) shows a lighter blue.
- A single dive of 20 m (66 ft) or deeper shows a stronger blue.
- Two dives on the day show a light cyan.
- Three or more dives on the day show a full cyan.

Each dive is placed on the day of its date as your dive computer recorded it, so it stays on that day wherever you view your logbook (see [Dive Times & Time Zones](Dive-Times-and-Time-Zones)). Streaks count those days too.

Inside each dive day, small markers indicate how many dives were logged: one to four dots for one to four dives, and a single solid bar for five or more dives.

**Today** is always outlined with a cyan ring so you can find the current date at a glance.

## The legend

The legend has two parts:

- A **Less → More** colour scale showing the shading levels, plus a swatch identifying the **Today** outline.
- A **dive-count key** showing what the dot and bar markers mean: one to four dots stand for one to four dives on a day, and a bar stands for five or more.

## Opening a day's dives

Every day that has dives is tappable. Tapping it opens a sheet listing all of that day's dives, with the date as the title. From that list you can tap any dive to open its full details. Days without dives are not tappable.

## Month headers

Each month is labelled with its name. When a month contains dives, a small cyan badge next to the name shows how many dives you logged that month.

## Filtering by diver

A diver filter is available in the toolbar (**on Mac**, it is the first button in the bar at the bottom of the sheet). Choosing a diver limits the calendars, the streak, and all year totals to that diver's dives. If the selected diver has no dives, the view names them directly (for example "No Dives for Anna") instead of the calendars.

## Related pages

- [Statistics Dashboard](Statistics-Dashboard)
- [Dive Trips](Dive-Trips)
