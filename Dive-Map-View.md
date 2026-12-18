# Dive Map View

The **Map** tab plots your dives on a world map. Dives that share roughly the same on-screen spot are grouped into a single clustered pin so the map stays readable, and the grouping updates automatically as you zoom in and out.

## What gets shown on the map

Only dives that have valid GPS coordinates for the currently selected coordinate mode are plotted. A dive is left off the map when it has no coordinates, or its coordinates are empty or invalid. Adding location data to a dive on its [Site Details](Dive-Site-Details-Tab) tab will make it appear.

You can choose which set of coordinates the map uses:

- **Entry** plots each dive at its entry point.
- **Exit** plots each dive at its exit point, which is useful for drift or shore dives where you surface somewhere different from where you started.

Switch between the two using the full-width **Entry / Exit** selector just above the map, below the toolbar. Dives that lack coordinates for the mode you pick are not plotted in that mode.

## Pins and clusters

- A single dive appears as a pin labelled with its site name. The pin carries the **diver's initials** (up to two letters) in a cyan badge when the dive has a named diver, so you can see who logged the site at a glance; dives with no diver name show an orange pin with a flag icon instead.
- When two or more pins would overlap on screen, they are combined into a numbered cluster pin showing the count of dives at that spot — cyan when every dive in the cluster belongs to the same named diver, orange when the cluster mixes divers (or none are named).

Clusters are based on how close pins sit together at your current zoom level, not on whether a site has been dived more than once. Because of this, zooming out can merge nearby dives into one cluster, and zooming in can split a cluster back into separate pins. Two dives logged at genuinely identical coordinates never separate into individual pins no matter how far you zoom — tapping that cluster always opens the list card instead. Dives at merely nearby (not identical) coordinates do separate once you zoom in far enough, and dives at different sites that happen to look close together when zoomed far out can share a cluster.

## Working with clusters

Tapping a cluster normally zooms the map in to frame its dives, so tapping repeatedly drills down until the pins separate. A list card appears instead of zooming when the dives are all at (or extremely close to) the exact same spot, or when the map is already zoomed in as far as it can go — and it also opens automatically if a zoom attempt turns out not to actually separate the pins.

The cluster list card shows a header with the number of dives at the location (and the site name when every dive in the cluster shares the same one) and its own **X** close button, followed by each dive, newest first, with a leading badge — cyan initials for a named diver, an orange flag otherwise, matching the map pins — plus its **date**, **max depth**, and **duration**. Up to three dives are shown before the list scrolls (five on Mac). Tap any dive in the list to open its summary card, or close the list with its **X** button or by tapping an empty area of the map.

## The dive summary card

Tapping a single pin, or a dive within a cluster list, brings up a summary card with:

- The **site name**.
- The **location and country**, shown with a location marker icon when the dive has GPS coordinates. If no name or country is recorded, it reads "Unknown location."
- A **fish icon** when marine life was logged on the dive (VoiceOver reads it as "Has marine life sightings").
- A **camera icon** when photos are attached to the dive.
- **Max Depth**, **Duration**, and **Date**, each shown as a coloured badge like those in the dive list.
- A **View Details** button that opens the dive's full [detail view](Dive-Detail-Overview-Tab).

Close the card with the X button in its top corner, or tap an empty area of the map.

**On Mac:** the dive card and the cluster list card are kept to a readable width and centred at the bottom of the map, rather than stretching across the whole window. See [BlueDive on Mac](BlueDive-on-Mac).

## Filtering the map

Use the filter button in the top toolbar to narrow which dives are plotted. Like every main tab, the Map toolbar also has the diver filter, Settings, and iCloud sync status buttons at its leading edge. The filter sheet offers the same options as the Dives tab: date (a year or any range of days), country, dive type, tag, buddy, gas type, marine life, depth range, and rating. Country, dive type, tag, buddy, and gas type each have an **Include / Exclude** switch, so you can also plot every dive *except* those matching a value — for example, every dive without a particular buddy. When one or more filters are active, a count badge appears on the filter button and only matching dives are shown. See [Filtering Dives](Filtering-Dives) for details.

A **diver filter** is also available so you can focus on a single diver's dives across the map. The filter options offered in the sheet are drawn from every diver's dives that have coordinates for the current Entry/Exit mode, so they reflect what is actually plottable; they are not narrowed to the selected diver. Map filters are separate from the Dives tab's and are cleared when you quit the app.

## Map style and view controls

The map's built-in controls let you jump to your current location, read the compass, and check the scale. The ellipsis menu in the toolbar adds:

- **Global View**, which frames all your plotted dives at once (and your own location, when it is shown on the map).
- **Reset**, which returns the map to a large default region (not literally the whole globe) centred slightly north of the equator.
- **Standard**, **Hybrid**, and **Satellite**, under the **Map Style** heading.

## Related pages

- [Dive Detail — Site Details Tab](Dive-Site-Details-Tab)
- [Dive Detail — Overview Tab](Dive-Detail-Overview-Tab)
- [Filtering Dives](Filtering-Dives)
