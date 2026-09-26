# Statistics Dashboard

Opened from the **more options menu** (three-dot button) in the toolbar (**Stats**), this screen aggregates numbers across your whole logbook — or across a filtered subset, so you can focus on a specific year, gas type, country, and more (there's no trip-based filter here specifically — see [Dive Trips](Dive-Trips) for trip grouping). The number of active filters is shown right on the filter button in the toolbar.

## Filtering what you see

The dashboard has its own filtering controls at the top of the screen, and every statistic updates to match.

- **Diver filter**: A diver filter button is always shown in the toolbar, at any diver count. Choose a diver to limit every statistic to their dives, or **All Divers** to combine everyone. All numbers below reflect only the selected diver's dives. If the selected diver has no dives, the dashboard names them directly (for example "No Dives for Anna") instead of the statistics.
- **Filter button**: Tap the filter icon (top right) to open the filter panel. From there you can narrow the dashboard by:
  - Year
  - Gas type
  - Minimum and maximum depth
  - Minimum rating
  - Country
  - Dive type
  - Tag
  - Marine life (match any or all of the species you choose)

  Several of these support an "exclude" option so you can, for example, show every dive *except* a given country or gas type. The filter icon itself turns orange whenever at least one filter is in effect (cyan otherwise), with a small orange badge showing how many filters are currently active.

If no dives match the filters you've set, the dashboard shows a **"No Dives Match Filters"** message instead of the statistics. Clear or adjust your filters to bring the numbers back.

## Sections

### Overview

A grid of six lifetime totals summarising your logbook (or the filtered subset):

- **Dives** — the total number of dives.
- **Total Time** — combined bottom time across all dives.
- **Sites** — the number of distinct dive sites you've visited.
- **Consecutive Days** — your longest streak of consecutive days spent diving.
- **Countries** — the number of distinct countries where you've dived.
- **Air Consumed** — the total volume of air consumed across all dives, shown in your preferred volume unit.

If you have no dives yet, a friendly empty state appears in place of the dashboard.

### Recent Activity

A bar chart showing how many dives you logged in each of your six most recent months that contain dives (months with no dives are skipped rather than shown as empty bars), with the count displayed above each bar. This gives you a quick sense of how active you've been recently. When there's nothing to plot, the section shows **"No dive data to display"**

### Bottom Time

Your average dive duration, along with your longest and shortest dives. Tap the longest or shortest value to open that dive's details.

### Surface Interval

The average surface interval between your dives, plus your longest and shortest intervals. Tap the longest or shortest value to open the associated dive.

### Depth

Your average depth, along with your maximum (deepest) and minimum (shallowest) depths. Tap the max or min value to jump to that dive. Dives without a recorded average depth are excluded from the average calculation, so the figure always reflects only dives where average depth was actually measured.

### Temperature

Your average water temperature, plus your warmest and coldest dives. Tap the warmest or coldest value to open the corresponding dive.

### RMV (Respiratory Minute Volume)

A measure of how much gas you breathe, useful for gauging your air consumption efficiency over time. This section shows your average RMV along with your **best** and **worst** dives:

- **Best** is your most efficient dive — the lowest RMV value.
- **Worst** is your least efficient — the highest RMV value.

If any dive included in the average wasn't recorded natively in bar and litres, the average RMV is marked with an asterisk (*) — this isn't limited to a logbook that mixes metric and imperial dives; a logbook that's entirely imperial shows the same asterisk, since none of those dives are natively bar and litres either.

Tap the best or worst value to open that dive.

### SAC (Surface Air Consumption)

The standard metric for comparing gas consumption across dives with different depths and tanks. As with RMV, this section shows your average along with your **best** (lowest) and **worst** (highest) dives. Tap either to open the associated dive.

### Favourite Sites

Your five most-dived sites, ranked from most to least, each with its location, country, and a dive count. Tap any site to open a list of every dive you logged there (within the current filter), and from that list you can open any individual dive. If no sites have been recorded, the section shows **"No sites recorded"**

### At a Glance

A single **Species Seen** card showing the total number of distinct marine life species recorded across your dives.

## Tips

- Most statistics values are interactive: tapping a highlighted value (such as your deepest dive or longest surface interval) opens that dive so you can see the full details behind the number.
- All values respect your unit preferences (depth, temperature, pressure, and volume), so the dashboard always matches the units you use elsewhere in the app.
- Combine the diver picker and filters to answer specific questions, such as "What was my average depth on nitrox in Canada last year?"

## Related pages
- [Filtering Dives](Filtering-Dives)
- [Diver Profile](Diver-Profile)
- [Dive Trips](Dive-Trips)
