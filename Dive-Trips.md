# Dive Trips

Open this screen from the **more options menu** (three-dot button) in the Dives tab toolbar (**My Trips**). BlueDive automatically groups your dives into **Trips** — there is no manual trip creation. Whenever you open the screen, your dives are organized on the fly, so a brief **Organizing trips…** indicator may appear before your trips are shown.

## How trips are grouped

BlueDive builds trips purely from the timing of your dives:

- Your dives are sorted by date, and any run of dives where each dive is **within 7 full days of the previous one** is grouped into a single trip — a gap of 7 days and several hours still counts as within the window, since only whole elapsed days are compared.
- A gap of **8 or more full days** between two consecutive dives starts a new trip.

Because grouping is based on time gaps alone, dives at different destinations that fall within the same window are still combined into one trip. Location is used only to give each trip a friendly name — it does not affect how dives are grouped.

Each trip is named after the location that appears most often among its dives, followed by the year of the trip's first dive (for example, **Cozumel 2026**) — a trip that runs over New Year carries the earlier year. Trips are listed with the most recent first.

## Filtering by diver

A **diver filter** is available in the toolbar (**on Mac**, it is the first button in the bar at the bottom of the sheet). Choose a diver to show only that person's trips, or choose **All Divers** to see everyone's.

When the selected diver has no dives at all, the screen names them directly (for example "No Trips for Anna"), explaining that no trips were found for the selected diver.

## The trips overview

At the top of the screen, a summary banner shows totals across all the trips currently displayed:

- **Trips** — the number of trips.
- **Destinations** — the number of distinct locations.
- **Dives** — the total number of dives.

Below the banner, each trip appears as a card.

### Trip cards

Every trip card has:

- A **header image**. If any dive in the trip has photos, the cover is the earliest photo of the first dive that has one. Otherwise the card shows a coloured gradient chosen consistently for the trip's most-common dive site (not the trip's title location).
- The **trip name** and its **date range** overlaid on the header.
- A row of four quick stats:
  - **Dives** — the number of dives in the trip.
  - **Total** — the combined underwater time.
  - **Max** — the deepest depth reached, in your preferred depth unit. Trips that mix dives imported in metres and in feet are compared correctly.
  - **Sites** — the number of distinct dive sites.
- An **average star rating** row, shown only when at least one dive in the trip is rated. It displays five stars filled to match the trip's average, the numeric average out of 5, and a chevron indicating the card can be tapped.

Tap any card to open the trip's detail view.

**On Mac:** trip cards are arranged in a grid (usually two per row). See [BlueDive on Mac](BlueDive-on-Mac).

## Trip details

The trip detail view opens as a sheet and is organized into three parts. **On Mac,** it opens inside the My Trips sheet instead, with a Back button to return to the list, and its hero stats sit beside Highlights.

### Hero stats

A grid of six stats summarizing the whole trip:

- **Dives** — total dives in the trip.
- **Underwater** — combined dive time.
- **Trip Duration** — the span of the trip in days.
- **Avg. Depth** — the average of each dive's maximum depth, in your preferred depth unit (dives imported in metres and in feet are combined correctly).
- **Sites** — the number of distinct dive sites.
- **Avg. RMV** — your average respiratory minute volume across the trip, when gas-consumption data is available, shown in litres per minute (L/min), or in cubic feet per minute when your pressure unit is psi — as on the Statistics dashboard. An asterisk (*) means some of the trip's dives were not recorded in bar and litres, so their RMV is calculated from other units; a note under the stats says so. When it cannot be calculated, this stat shows **Avg. Rating** (the average star rating of the rated dives, or a dash when no dive is rated) instead.

### Highlights

A **🏆 Highlights** section calls out standout dives from the trip:

- **Deepest Dive** — the dive with the greatest maximum depth, with its site and depth.
- **Longest Dive** — the dive with the greatest duration, with its site and time. When the dive computer or the imported file recorded the dive time to the second, the time includes the seconds (for example "1h 08m 34s"), and dives with the same minutes are ranked by their seconds.
- **Best Dive** — the highest-rated dive, with its site and star rating (shown only when at least one dive is rated).

### All dives

A **🤿 All Dives** section lists every dive in the trip in chronological order, with the total count shown in the heading. Tap any dive to open its full detail view.

## Empty state

Until you have logged dives, this screen shows **No Trips**, explaining that your dives will automatically organize into trips here.

## Getting around

The screen is titled **✈️ My Trips**. Use **Close** in the toolbar to dismiss it, and **Close** in the trip detail sheet to return to the trips overview. On Mac, a dive or trip opened inside My Trips also has a close button, so you can close My Trips without going back first.

## Related pages

- [Statistics Dashboard](Statistics-Dashboard)
- [Dive Calendar Heatmap](Dive-Calendar-Heatmap)
