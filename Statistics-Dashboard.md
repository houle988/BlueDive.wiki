# Statistics Dashboard

Opened from the **more options menu** (three-dot button) in the Dives tab toolbar (**Stats**), this screen aggregates numbers across your whole logbook — or across a filtered subset, so you can focus on a specific year, gas type, country, and more (there's no trip-based filter here specifically — see [Dive Trips](Dive-Trips) for trip grouping). The number of active filters is shown right on the filter button in the toolbar.

## Filtering what you see

The dashboard has its own filtering controls in the toolbar, and every statistic updates to match.

- **Diver filter**: A diver filter button is always shown in the toolbar, at any diver count (on Mac, it is the first button in the bar at the bottom of the dashboard). Choose a diver to limit every statistic to their dives, or **All Divers** to combine everyone. All numbers below reflect only the selected diver's dives. If the selected diver has no dives and no other filter is on, the dashboard names them directly (for example "No Dives for Anna") instead of the statistics.
- **Filter button**: Tap the filter icon (top right) to open the filter panel. From there you can narrow the dashboard by:
  - Year
  - Country
  - Dive type
  - Tag
  - Buddy
  - Gas type
  - Marine life (match any or all of the species you choose)
  - Minimum and maximum depth
  - Minimum rating

  Year, country, dive type, tag, buddy and gas type each have an **Include / Exclude** switch, so you can, for example, show every dive *except* a given country, buddy or gas type. The gas filter looks at every tank on a dive, so a deco or stage gas counts too, but not a drysuit inflation bottle (see [Filtering Dives](Filtering-Dives)). The filter icon itself turns orange whenever at least one filter is in effect (cyan otherwise), with a small orange badge showing how many filters are currently active.

  The year, country, dive type, tag, buddy, gas and marine life options list only values found in the selected diver's dives. These filters belong to the dashboard alone — they don't affect the Dives tab or the Map — and they are cleared every time you close the dashboard.

If no dives match the filters you've set, the dashboard shows a **"No Dives Match Filters"** message instead of the statistics. Clear or adjust your filters to bring the numbers back.

## Sections

### Overview

A grid of six lifetime totals summarizing your logbook (or the filtered subset):

- **Dives** — the total number of dives.
- **Total Time** — combined bottom time across all dives.
- **Sites** — the number of distinct dive sites you've visited. Site names that differ only in capitals or extra spaces ("Blue Hole" and "blue hole ") count as one site, and dives without a site name are not counted. Diver Profile and the trip details count sites the same way.
- **Consecutive Days** — your longest streak of consecutive days spent diving. Days, months and years count each dive on the date your dive computer recorded, wherever you view your logbook (see [Dive Times & Time Zones](Dive-Times-and-Time-Zones)).
- **Countries** — the number of distinct countries where you've dived.
- **Air Consumed** — the total volume of air consumed across all dives, shown in your preferred volume unit.

If you have no dives yet, a friendly empty state appears in place of the dashboard.

### Recent Activity

A bar chart showing how many dives you logged in each of your six most recent months that contain dives (months with no dives are skipped rather than shown as empty bars), with the count displayed above each bar. This gives you a quick sense of how active you've been recently. When there's nothing to plot, the section shows **"No dive data to display"**

### Trends

A chart showing how one measure of your diving changes over time. Choose the period with the **Weeks | Months | Years** picker: the card's title follows it (**12-Week Trends**, **12-Month Trends** or **12-Year Trends**), with one point per week, month or year. BlueDive remembers the period you chose; **Months** is the default. Choose the measure with the chips above the chart: **RMV**, **SAC**, **Duration**, **Max Depth**, **Average Depth**, or **Water Temperature**. BlueDive remembers the last one you chose. A chip is dimmed and can't be chosen when no dive in the period has a value for it.

- **Period**:
  - **Months**: when a year is selected in the dashboard's filters, the chart shows January to December of that year; otherwise (including when a year is excluded), it shows the last 12 months, up to the current month.
  - **Weeks**: the 12 weeks ending with the week of the latest dive shown, never after the current week. Weeks start on the first day of the week of your region.
  - **Years**: the 12 years ending with the year of the latest dive shown, never after the current year. Years isn't offered while a year is selected in the filters: the chart then shows that year's months until you clear the year filter.

  The period covered is shown at the top right of the card (below the title when both don't fit on one line). The diver filter and all the other filters apply, just as for the rest of the dashboard.
- **Averages**: each point is the average of that week's, month's or year's dives — for example, a Max Depth point is the average of the month's maximum depths, not the deepest dive of the month. Dives without a value for the chosen measure (or with a depth, duration, RMV or SAC of 0) are left out of the average, and periods without any value have no point. A dive counts in the week, month or year of its date as your dive computer recorded it (see [Dive Times & Time Zones](Dive-Times-and-Time-Zones)).
- **Details**: touch and drag across the chart (or hover over it on Mac) to see the week, month or year, its average and the number of dives it is based on.
- **Scale**: the axis uses round steps that fit the values, and depth starts at 0.
- **RMV**: as in the RMV tile, an asterisk (*) note appears when a point's average includes dives imported in units other than bar and litres.

When there are no dives in the period, the card shows **"No dives in this period."**; when the dives in the period have no value for the chosen measure, it shows **"No values for this metric in this period."**

### Bottom Time

Your average dive duration, along with your longest and shortest dives (dives with no recorded duration are left out of Shortest). When the dive computer or the imported file recorded the dive time to the second, the longest and shortest dives show it with its seconds (for example "1h 08m 34s"), and dives with the same minutes are ranked by their seconds. Tap the longest or shortest value to open that dive's details.

### Surface Interval

The average surface interval between your dives, plus your longest and shortest intervals. Tap the longest or shortest value to open the associated dive.

### Depth

Your average depth, along with **Max** (your deepest dive) and **Min** (your shallowest dive, by maximum depth). Tap the max or min value to jump to that dive. Dives without a recorded average depth are excluded from the average calculation, so the figure always reflects only dives where average depth was actually measured.

### Temperature

Your average water temperature, plus your warmest and coldest dives. **Warmest** shows the highest temperature recorded on any dive and **Coldest** the lowest, taken from each dive's recorded maximum and minimum temperatures. Tap the warmest or coldest value to open the corresponding dive.

### RMV (Respiratory Minute Volume)

A measure of how much gas you breathe, useful for gauging your air consumption efficiency over time. This section shows your average RMV along with your **best** and **worst** dives:

- **Best** is your most efficient dive — the lowest RMV value.
- **Worst** is your least efficient — the highest RMV value.

RMV is shown in litres per minute (L/min), or in cubic feet per minute when your pressure unit is psi. If any dive included in the average was imported in units other than bar and litres, the average is marked with an asterisk (*), and a note under the RMV and SAC tiles explains it.

Tap the best or worst value to open that dive.

With a large logbook, the RMV and SAC tiles may show a spinner for a moment after the rest of the dashboard appears; the dashboard can be used meanwhile, and the values fill in as soon as they are calculated. When the dashboard updates (for example after you edit a dive), the tiles keep their values with a small spinner until the new ones are ready.

### SAC (Surface Air Consumption)

The standard metric for comparing gas consumption across dives with different depths and tanks. It is shown in your pressure unit per minute (for example bar/min or psi/min). As with RMV, this section shows your average along with your **best** (lowest) and **worst** (highest) dives. Tap either to open the associated dive.

For a twinset, SAC is calculated with the volume of the pair, as RMV is: for example, a twinset of 2 × 12 L breathed from 200 to 100 bar in 40 minutes at 20 m gives 0.83 bar/min. Before BlueDive 2.3, twinset dives showed twice their real SAC.

### Favourite Sites

Your five most-dived sites, ranked from most to least, each with its location, country, and a dive count. Sites are grouped the same way as the **Sites** count, and each is shown with its most used spelling. Tap any site to open a list of every dive you logged there (within the current filter), and from that list you can open any individual dive. If no sites have been recorded, the section shows **"No sites recorded"**

### At a Glance

A single **Species Seen** card showing the total number of distinct marine life species recorded across your dives. A sighting linked to your [species catalogue](Species-Catalogue-and-iNaturalist) counts as its species, so two names linked to the same species count once; a sighting not in the catalogue is counted by its name, ignoring capitals.

## Exporting to CSV

Tap the **Export CSV** button (the share icon) in the toolbar to save the dives the dashboard is showing — with the diver filter and all filters applied — as a CSV file you can open in a spreadsheet such as Numbers or Excel. The file is named **BlueDive-Statistics-** followed by today's date (for example `BlueDive-Statistics-2026-12-03.csv`), always written in the Gregorian calendar with Western digits, whatever your region's calendar.

The file has one row per dive, oldest first, with these columns:

- **Date** — the date and time of the dive.
- **Dive Number**
- **Diver**
- **Site**
- **Location**
- **Country**
- **Max Depth** and **Average Depth** — in your depth unit.
- **Duration (min)** — the dive's duration in whole minutes.
- **Duration (s)** — the dive time in seconds as recorded by the dive computer or the imported file; empty when the dive has none.
- **Water Temperature** — in your temperature unit.
- **RMV** — in L/min, or cu ft/min when your pressure unit is psi.
- **SAC** — in your pressure unit per minute.
- **RMV Estimated** — **Yes** when the RMV was calculated from units other than bar and litres (the dives marked with an asterisk in the app), otherwise **No**.

The column titles are in the app's language and include the units (for example "Max Depth (m)"). Values the dive does not have are left empty, never estimated. So that every spreadsheet reads the file the same way, whatever your region: the file is UTF-8 and comma-separated, numbers always use "." as the decimal separator with no thousands separator, and dates are written as year-month-day and 24-hour time (for example "2026-10-27 10:15"), as the dive computer recorded them (see [Dive Times & Time Zones](Dive-Times-and-Time-Zones)). A site, location, country or diver name starting with "=", "+", "-" or "@" gets a leading apostrophe in the file, so a spreadsheet doesn't treat it as a formula; the dive itself is not changed.

For a large logbook, a progress card shows how many dives have been exported, with a **Cancel** button. Closing the dashboard also cancels the export. If the file can't be saved, an **Export Failed** message appears. **On Mac**, you choose where to save the file first, then it is written; on iPhone and iPad, the file is prepared first, then you choose where to save it.

## On Mac

In a wide window, the dashboard uses the extra width: Bottom Time, Surface Interval, and Depth sit in one row, with Temperature, RMV, and SAC in the next; **Favourite Sites** sits beside **At a Glance**; the Recent Activity chart grows with the window; and the Trends chips fit on one row. When the window is narrow, the iPhone/iPad layout is used instead. The diver filter, **Export CSV** and filter buttons are in the bar at the bottom of the dashboard. A dive you open from the dashboard has a close button, so you can close the dashboard without going back first. See [BlueDive on Mac](BlueDive-on-Mac).

## Tips

- Most statistics values are interactive: tapping a highlighted value (such as your deepest dive or longest surface interval) opens that dive so you can see the full details behind the number.
- All values respect your unit preferences (depth, temperature, pressure, and volume), so the dashboard always matches the units you use elsewhere in the app. Times and durations follow the app's language.
- Combine the diver picker and filters to answer specific questions, such as "What was my average depth on nitrox in Canada last year?"

## Related pages
- [Filtering Dives](Filtering-Dives)
- [Diver Profile](Diver-Profile)
- [Dive Trips](Dive-Trips)
