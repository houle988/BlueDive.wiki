# Dive Trips

Open this screen from the **more options menu** (three-dot button) in the Dives tab toolbar (**My Trips**). BlueDive automatically groups your dives into **Trips** — there is no manual trip creation. Whenever you open the screen, your dives are organized on the fly, so a brief **Organizing trips…** indicator may appear before your trips are shown.

## How trips are grouped

BlueDive builds trips from the timing of your dives and, if you choose, their country:

- Your dives are sorted by date, and a dive joins the trip of the previous dive when it starts **no more than 3 days** after it (the default). Only whole elapsed days are compared, so a gap of 3 days and several hours still counts as within the window; a gap of 4 or more full days starts a new trip.
- The gap is measured between consecutive dives, not from the start of the trip, so regular diving every few days (at home, for example) keeps extending the same trip.
- When **New trip when the country changes** is on, a dive in a different country from the trip's earlier dives also starts a new trip, even within the gap. Countries are compared as typed, ignoring upper/lower case and surrounding spaces. A dive without a country never starts a new trip, and never lets dives in two different countries share one.

These rules are set in **Settings → Dive Sequence → Trips**:

- **Maximum days between dives** — from 1 to 30 days (default 3).
- **New trip when the country changes** — off by default.
- **Minimum dives per trip** — from 1 to 10 (default 1). Once your dives are grouped, a group with fewer dives than this is not shown as a trip, so single local dives, for example, no longer appear as trips. The minimum never changes how dives are grouped: a group is shown whole or not at all. With the default of 1, every group is a trip.

My Trips regroups your dives as soon as any of these settings changes, and the **Trip** field of the PDF logbook follows the same settings (see [Exporting a Dive](Exporting-a-Dive)); it shows **—** for a dive whose group has fewer dives than the minimum. The settings are kept on each device and are not synced through iCloud, so set them on each device you use.

Before BlueDive 2.2, the gap was fixed at 7 days and the country was never considered; if you never change the setting, your trips regroup with the new 3-day default.

Each trip is named after the location that appears most often among its dives, followed by the year of the trip's first dive, from the date its dive computer recorded (for example, **Cozumel 2026**) — a trip that runs over New Year carries the earlier year. Empty locations are skipped: when none of the trip's dives has a location, the trip is named after its most common dive site, then its main country, and as a last resort simply **Trip**. When two names are equally common, the one that appears first wins, so a trip keeps the same name from one opening to the next. Trips are listed with the most recent first.

## Filtering by diver

A **diver filter** is available in the toolbar (**on Mac**, it is the first button in the bar at the bottom of the sheet). Choose a diver to show only that person's trips, or choose **All Divers** to see everyone's.

When the selected diver has no dives at all, the screen names them directly (for example "No Trips for Anna"), explaining that no trips were found for the selected diver. When the diver has dives but every group has fewer dives than the minimum, the screen says so (for example "No trip has at least 3 dives.") and tells you where to change the minimum.

## The trips overview

At the top of the screen, a summary banner shows totals across all the trips currently displayed (dives in groups below the minimum are not counted):

- **Trips** — the number of trips.
- **Destinations** — the number of distinct locations.
- **Dives** — the total number of dives.

Below the banner, each trip appears as a card.

### Trip cards

Every trip card has:

- A **header image**. If any dive in the trip has photos, the cover is the earliest photo of the first dive that has one. Otherwise the card shows a coloured gradient chosen consistently for the trip's most-common dive site (not the trip's title location).
- The **trip name** and its **date range** overlaid on the header.
- The trip's **countries** under the dates, each with its flag when the name is a known country (for example "🇪🇬 Egypt"). A trip in several countries shows the two with the most dives, followed by "+N" for the others (for example "🇩🇪 Germany · 🇨🇭 Switzerland +1"). Countries are shown exactly as typed in your dives, so they are not translated. VoiceOver reads every country, without the flags.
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
