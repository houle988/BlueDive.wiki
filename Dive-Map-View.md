# Dive Map View

The **Map** tab plots your dives on a world map. Dives that share roughly the same on-screen spot are grouped into a single clustered pin so the map stays readable, and the grouping updates automatically as you zoom in and out.

## What gets shown on the map

Only dives that have valid GPS coordinates for the currently selected coordinate mode are plotted. A dive is left off the map when it has no coordinates, or its coordinates are empty or invalid. Adding location data to a dive on its [Site Details](Dive-Site-Details-Tab) tab will make it appear.

You can choose which set of coordinates the map uses:

- **Entry** plots each dive at its entry point.
- **Exit** plots each dive at its exit point, which is useful for drift or shore dives where you surface somewhere different from where you started.

Switch between the two using the **Entry / Exit** selector at the top of the screen. Dives that lack coordinates for the mode you pick are not plotted in that mode.

## Pins and clusters

- A single dive appears as a flag pin labelled with its site name. The pin carries the **diver's initials** (up to two letters) in a cyan badge when the dive has a named diver, so you can see who logged the site at a glance; dives with no diver name show an orange pin with a flag icon instead.
- When two or more pins would overlap on screen, they are combined into a numbered cluster pin (for example, a pin showing "5"). When every dive in a cluster belongs to the same named diver, the cluster shows that diver's initials in cyan instead of the count.

Clusters are based on how close pins sit together at your current zoom level, not on whether a site has been dived more than once. Because of this, zooming out can merge nearby dives into one cluster, and zooming in can split a cluster back into separate pins. Two dives logged at exactly the same site will stay grouped until you zoom in far enough to separate them, and dives at different sites that happen to look close together when zoomed far out can share a cluster.

## Working with clusters

Tapping a cluster does one of two things depending on how far in you are zoomed:

- If the dives in the cluster are still spread out on screen, the map zooms in to frame them. Tap again once they separate to keep drilling down.
- If the dives are already very close together, or you are already zoomed in tightly, a list card appears instead.

The cluster list card shows a header with the number of dives at the location (and the site name when every dive in the cluster shares the same one), followed by each dive with its **date**, **max depth**, and **duration**. Tap any dive in the list to open its summary card.

## The dive summary card

Tapping a single pin, or a dive within a cluster list, brings up a summary card with:

- The **site name**.
- The **location and country**, shown with a location marker icon when the dive has GPS coordinates. If no name or country is recorded, it reads "Unknown location."
- A **fish icon** when marine life was logged on the dive.
- A **camera icon** when photos are attached to the dive.
- **Max Depth**, **Duration**, and **Date**.
- A **View Details** button that opens the dive's full [detail view](Dive-Detail-Overview-Tab).

Close the card with the X button in its top corner.

## Filtering the map

Use the filter button in the top toolbar to narrow which dives are plotted. The filter sheet offers the same options as the Dives tab, including year, gas type, depth range, rating, country, dive type, tag, and marine life. When one or more filters are active, a count badge appears on the filter button and only matching dives are shown. See [Filtering Dives](Filtering-Dives) for details.

A **diver filter** is also available so you can focus on a single diver's dives across the map. The filter options offered in the sheet are drawn from the dives that currently have coordinates, so they reflect what is actually plottable.

## Map style and view controls

The map's built-in controls let you jump to your current location, read the compass, and check the scale. The ellipsis menu in the toolbar adds:

- **Standard Map**, **Hybrid View**, and **Satellite View** map styles.
- **Global View**, which frames all your plotted dives at once.
- **Reset**, which returns the map to a centred world view.

## Related pages

- [Dive Detail — Site Details Tab](Dive-Site-Details-Tab)
- [Dive Detail — Overview Tab](Dive-Detail-Overview-Tab)
- [Filtering Dives](Filtering-Dives)
