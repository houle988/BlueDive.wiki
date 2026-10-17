# Dive Detail — Site Details Tab

The **Site Details** tab (map pin icon) on a dive's detail screen gathers everything about *where* the dive took place — the site name, its location and country, the type of water, difficulty, GPS coordinates, altitude, and a small map showing the entry and exit points.

## What's shown

The tab presents a single **Site Details** card. Each row has an icon, a label, and a value. Rows always appear even when a value hasn't been recorded — in that case the value shows as an em dash (—).

- **Dive Site** — the name of the site.
- **Country** — the country the site is in, shown next to a flag emoji and a coloured circle for quick recognition.
- **Location** — a free-form location description (for example a region, town, or nearby landmark). This is separate from the country and the site name.
- **Difficulty** — the difficulty rating for the site, on a scale of 1 to 10: 1 Very Easy, 2 Easy, 3 Easy-Moderate, 4 Moderate, 5 Moderate, 6 Moderate-Challenging, 7 Challenging, 8 Very Challenging, 9 Expert, 10 Extreme. In the edit sheet each choice is shown with its number (for example, "7 — Challenging").
- **Water Type** — Freshwater, Saltwater, or Brackish water (EN13319).
- **Body of Water** — the kind of water body, such as River, Ocean, or Lake.
- **Coordinates (entry)** — the GPS latitude and longitude of the entry point, shown to six decimal places.
- **Coordinates (exit)** — the GPS latitude and longitude of the exit point, shown to six decimal places. This is useful for drift and shore dives where you surface somewhere other than where you entered.
- **Altitude** — the altitude of the site, shown in feet or metres depending on your unit preference.

**On Mac:** in a wide window, the card's rows are laid out in two columns. See [BlueDive on Mac](BlueDive-on-Mac).

## The map

When the dive has entry and/or exit coordinates, a small map appears at the bottom of the card. Every pin on this map — and on the full-screen map, and in the GPS coordinate picker described below — uses the same style: a tinted circle with a white outline over a precisely-pointed triangle marker.

- When **both entry and exit** coordinates are recorded, the map shows a green pin for entry and an orange pin for exit and frames both so you can see the path between them. The pins are labelled "Entry" and "Exit" rather than the site name.
  - When the two points are recorded at the **exact same spot**, a single combined purple pin labelled "Entry & exit" is shown instead of two pins stacked on top of each other.
  - When the two points are close together but not identical, both pins are drawn at their true positions under a single "Entry & exit" label (since they're too close together to read as separate markers), with the entry pin always rendered in front of the exit pin so it's never hidden.
- When only **one** set of coordinates is recorded — either entry or exit — the site is shown with a single pin: green for an entry-only coordinate, orange for an exit-only coordinate, labelled with the site name (or "Entry"/"Exit" when no site name is set). This includes dives that only recorded a GPS point for where you surfaced, not where you started.

The **Coordinates (entry)** and **Coordinates (exit)** rows above the map use the same icons and colours as the map markers — a green down-arrow for entry, an orange up-arrow for exit, and the combined purple up/down icon on both rows when entry and exit share the exact same coordinate.

### Opening the map full screen

The small map on the tab is a preview and can't be zoomed on its own. Tap it — or the expand button in its top-right corner — to open the site map full screen (titled **Site Map**). There you can pinch to zoom, drag to pan, use the location, compass, and scale controls, and switch between **Standard**, **Hybrid**, and **Satellite** views from the map-style menu — so it's easy to see exactly where a dive site sits, even relative to nearby islands and coastline, without jumping to another app. Tap **Close** to return to the tab.

If the dive has neither entry nor exit coordinates, the map is not shown. The coordinate, altitude, and other detail rows still appear, showing an em dash where a value is missing.

## Where this data comes from and where it's used

The site name and GPS coordinates are what place this dive's pins on the [Dive Map View](Dive-Map-View), so keeping them accurate here keeps the map accurate too.

## Editing

Use the pencil button at the top to open the edit sheet for the Site Details tab. You can fill in or update any of the fields listed above.

The coordinate and altitude fields show rounded values, but a field you don't touch keeps its stored value at full precision when you save — editing one field never rounds the others.

### Setting GPS coordinates by dropping a pin

In the **GPS Coordinates (Entry)** and **GPS Coordinates (Exit)** sections, a **Pick on Map** button opens a full-screen map (titled **Set Entry Coordinates** or **Set Exit Coordinates**) with a fixed pin at its centre. Drag the map underneath until the pin sits where you want it — the coordinates readout at the bottom updates live — then tap **Save**. Saving in the picker only fills in the Latitude/Longitude fields in the edit sheet; the change is only applied to the dive once you save the edit sheet itself. The dive's other coordinate (entry when you're setting exit, or vice versa), if already set, is shown as a reference pin on the picker's map. The picker also has its own map-style menu (Standard, Hybrid, Satellite).

If a coordinate is already set for the field you're editing, the picker opens centred on it and Save is available immediately, but you're asked to confirm before it's replaced. When placing a brand-new coordinate, the picker instead opens centred on the dive's other coordinate (or on a wide world view if neither is set yet), and Save stays disabled until you've actually moved the map, so it can't accidentally save an arbitrary starting position as if it were a real GPS fix.

When editing the exit coordinate, a **Same as Entry** button is also shown — greyed out until an entry coordinate exists, and enabled once it does — to copy the entry coordinate onto the exit field in one tap, handy when you entered and exited at the same spot. If an exit coordinate is already set, you're asked to confirm before it's replaced.

For dives that carry raw dive-computer data, a **Reset** button also appears in each GPS section's header. It's only enabled for dives synced from a Shearwater computer whose raw data contains a recoverable entry or exit GPS point, and restores that field to the exact coordinate the computer originally reported — useful for undoing a manual edit or a pick made in the map picker.

### Copy from Existing Site

When at least one other dive in your logbook has a site name, the edit sheet starts with a **Copy from Existing Site** section. It lets you pick a site you've already logged and copy its details into the edit sheet in one tap — useful when you revisit a site.

1. Tap the **Search sites…** field — before you type anything, it suggests your 3 most recently dived sites. Start typing to search by site name, location, or country instead; results narrow as you type.
2. Toggle **Include GPS Coordinates (Entry & Exit)** (on by default) to control whether entry and exit coordinates are also copied.
3. Tap **Copy Site Information** to fill the edit sheet's fields with the selected site's details, then tap **Save** to keep them.

Fields copied include: site name, country, location, difficulty, water type, and body of water. When the GPS toggle is on, entry and exit coordinates and altitude are also copied.

## Related pages

- [Dive Detail — Overview Tab](Dive-Detail-Overview-Tab)
- [Dive Detail — Conditions Tab](Dive-Conditions-Tab)
- [Dive Map View](Dive-Map-View)
