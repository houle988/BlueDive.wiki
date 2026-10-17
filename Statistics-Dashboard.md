# Statistics Dashboard

Opened from the **more options menu** (three-dot button) in the Dives tab toolbar (**Stats**), this screen aggregates numbers across your whole logbook — or across a filtered subset, so you can focus on a specific year, gas type, country, and more (there's no trip-based filter here specifically — see [Dive Trips](Dive-Trips) for trip grouping). The number of active filters is shown right on the filter button in the toolbar.

## Filtering what you see

The dashboard has its own filtering controls in the toolbar, and every statistic updates to match.

- **Diver filter**: A diver filter button is always shown in the toolbar, at any diver count. Choose a diver to limit every statistic to their dives, or **All Divers** to combine everyone. All numbers below reflect only the selected diver's dives. If the selected diver has no dives and no other filter is on, the dashboard names them directly (for example "No Dives for Anna") instead of the statistics.
- **Filter button**: Tap the filter icon (top right) to open the filter panel. From there you can narrow the dashboard by:
  - Year
  - Gas type
  - Minimum and maximum depth
  - Minimum rating
  - Country
  - Dive type
  - Tag
  - Marine life (match any or all of the species you choose)

  Several of these support an "exclude" option so you can, for example, show every dive *except* a given country or gas type. The gas filter looks at every tank on a dive, so a deco or stage gas counts too (see [Filtering Dives](Filtering-Dives)). The filter icon itself turns orange whenever at least one filter is in effect (cyan otherwise), with a small orange badge showing how many filters are currently active.

  The year, country, dive type, tag, gas and marine life options list only values found in the selected diver's dives. These filters belong to the dashboard alone — they don't affect the Dives tab or the Map — and they are cleared every time you close the dashboard.

If no dives match the filters you've set, the dashboard shows a **"No Dives Match Filters"** message instead of the statistics. Clear or adjust your filters to bring the numbers back.

## Sections

### Overview

A grid of six lifetime totals summarizing your logbook (or the filtered subset):

- **Dives** — the total number of dives.
- **Total Time** — combined bottom time across all dives.
- **Sites** — the number of distinct dive sites you've visited. Site names that differ only in capitals or extra spaces ("Blue Hole" and "blue hole ") count as one site, and dives without a site name are not counted. Diver Profile and the trip details count sites the same way.
- **Consecutive Days** — your longest streak of consecutive days spent diving.
- **Countries** — the number of distinct countries where you've dived.
- **Air Consumed** — the total volume of air consumed across all dives, shown in your preferred volume unit.

If you have no dives yet, a friendly empty state appears in place of the dashboard.

### Recent Activity

A bar chart showing how many dives you logged in each of your six most recent months that contain dives (months with no dives are skipped rather than shown as empty bars), with the count displayed above each bar. This gives you a quick sense of how active you've been recently. When there's nothing to plot, the section shows **"No dive data to display"**

### Bottom Time

Your average dive duration, along with your longest and shortest dives (dives with no recorded duration are left out of Shortest). Tap the longest or shortest value to open that dive's details.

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

### SAC (Surface Air Consumption)

The standard metric for comparing gas consumption across dives with different depths and tanks. It is shown in your pressure unit per minute (for example bar/min or psi/min). As with RMV, this section shows your average along with your **best** (lowest) and **worst** (highest) dives. Tap either to open the associated dive.

### Favourite Sites

Your five most-dived sites, ranked from most to least, each with its location, country, and a dive count. Sites are grouped the same way as the **Sites** count, and each is shown with its most used spelling. Tap any site to open a list of every dive you logged there (within the current filter), and from that list you can open any individual dive. If no sites have been recorded, the section shows **"No sites recorded"**

### At a Glance

A single **Species Seen** card showing the total number of distinct marine life species recorded across your dives. A sighting linked to your [species catalogue](Species-Catalogue-and-iNaturalist) counts as its species, so two names linked to the same species count once; a sighting not in the catalogue is counted by its name, ignoring capitals.

## On Mac

In a wide window, the dashboard uses the extra width: Bottom Time, Surface Interval, and Depth sit in one row, with Temperature, RMV, and SAC in the next; **Favourite Sites** sits beside **At a Glance**; and the Recent Activity chart grows with the window. When the window is narrow, the iPhone/iPad layout is used instead. A dive you open from the dashboard has a close button, so you can close the dashboard without going back first. See [BlueDive on Mac](BlueDive-on-Mac).

## Tips

- Most statistics values are interactive: tapping a highlighted value (such as your deepest dive or longest surface interval) opens that dive so you can see the full details behind the number.
- All values respect your unit preferences (depth, temperature, pressure, and volume), so the dashboard always matches the units you use elsewhere in the app. Times and durations follow the app's language.
- Combine the diver picker and filters to answer specific questions, such as "What was my average depth on nitrox in Canada last year?"

## Related pages
- [Filtering Dives](Filtering-Dives)
- [Diver Profile](Diver-Profile)
- [Dive Trips](Dive-Trips)
