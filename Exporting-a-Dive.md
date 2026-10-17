# Exporting a Dive

Every dive can be exported individually, or your whole logbook can be exported at once, in several formats.

## Per-dive export
From a dive's detail screen, tap the share (export) button in the toolbar. Three export options are available: **Export Dive to XML**, **Export Dive to UDDF**, and **Export Dive to PDF**.

- **XML** — BlueDive's own format, saved as a `.bluedive` file. Tapping a `.bluedive` file anywhere on your device (Files app, Mail, AirDrop) opens it directly in BlueDive without an "Open With" prompt. This format round-trips cleanly between BlueDive installs and is the recommended way to back up or transfer individual dives. It also carries the species from your [species catalogue](Species-Catalogue-and-iNaturalist) that the dive's marine life is linked to, with their featured images, so importing the file on another device or into an empty logbook brings back those species and every sighting's link. Species that none of the exported sightings use are left out.
- **UDDF** — the open, cross-application Universal Dive Data Format (version 3.2.3), for interoperability with other dive-logging software. UDDF stores all measurements in SI units (metres, Kelvin, Pascal, cubic metres).
- **PDF** — a printable, formatted logbook page for the dive (see below).

Exported files are named automatically as `BlueDive_YYYY-MM-DD_SiteName.bluedive` (or `.uddf` / `.pdf`), using the dive's date and site name (or location if no site name is set). Characters that aren't allowed in filenames are replaced with a hyphen (-).

Exporting opens a save dialog so you can choose where to store the file. **On Mac,** this is the standard save panel. See [BlueDive on Mac](BlueDive-on-Mac).

Dive photos are not included in XML or UDDF exports.

## The PDF logbook page
The PDF export produces a single, richly formatted logbook page for the dive. It mirrors the look of a traditional paper logbook page and is well suited to printing or sharing with an instructor for a certification sign-off. Only the **Dive Profile** and **Equipment Used** sections are ever fully left out when they have no data; every other section always appears, showing an em dash (—) for a missing value or, for Notes specifically, the placeholder text "No notes." Measurements use your preferred units.

The page includes:

- **Branded header** — the BlueDive logo and name, the dive number, and a star rating when one has been set.
- **Dive Information** — date, time, maximum temperature, minimum temperature, air temperature, entry type, primary dive type, and the trip the dive belongs to.
- **Site Details** — site name, location, country, visibility, weather, surface conditions (labelled "Conditions"), current, wind, wind direction, water type (labelled "Environment"), body of water, difficulty, entry and exit GPS coordinates, and altitude.
- **Dive Profile** — a depth-over-time chart of your dive, with the deepest point marked and any gas-change points labelled. Shown only when profile data is available. For dives with decompression data, the chart also shows the same decompression-ceiling band and mandatory-stop diamond markers as the in-app chart's Deco overlay — including respecting **Hide early-cleared decompression stops** in Settings → Dive Profile, if turned on.
- **Dive Statistics** — maximum depth, average depth (both shown as 0.0 rather than left blank for a manually-entered dive with no depth recorded), duration, RMV (air-consumption) rate, surface interval, weights, and the dive computer's name and serial number.
- **Tanks** — for a single-tank dive: tank type and material, gas mix, volume, and start, end, and used (consumed) pressures, each in its own row. Multi-tank dives are summarized one compact line per tank instead (type, gas, volume, and start→end pressure) — the material and a separate used-pressure figure are only shown in the single-tank layout.
- **Deco Info** — decompression algorithm, gradient factors (GF Low/High), CNS oxygen percentage, and the dive type ("Deco dive" or "No-deco") always appear; the recorded decompression stops (type, depth, and duration) are listed only for decompression dives that recorded them.
- **Equipment Used** — the gear items logged for the dive, colour-coded by category. Appears only when equipment was recorded.
- **Notes** — your written notes for the dive, sized automatically to fit the available space; shows "No notes" when you haven't written any.
- **Signature footer** — signature lines for Diver, Buddies, Dive Master, and Skipper, each falling back to a placeholder ("Solo Diver," "No buddy," "No dive master," "No skipper") when that field is blank, plus a footer showing which version of BlueDive generated the page and when.

## Exporting your whole logbook
From the more options menu (**•••**) in the Dives tab toolbar:

- **Export All Dives to XML** — saves a `.bluedive` file containing your entire logbook, including the species your sightings are linked to.
- **Export All Dives to UDDF**

Both only appear once you have at least one dive logged. They export every dive in the logbook, for every diver, whatever diver filter or other filters are active. The file is named `BlueDive_Export_YYYY-MM-DD.bluedive` (or `.uddf`), using the date of the export.

A progress overlay appears during the export — first a spinner while BlueDive prepares the file, then a progress bar ("X of N dives exported") as each dive is processed. On iPhone and iPad, the save dialog opens once the file is ready; **on Mac,** the save panel opens first and the export runs after you choose where to save.

When you import a BlueDive file that carries species, the import options include an **Import Species** switch (on by default): on, species missing from your catalogue are created from the file; off, sightings are linked only to species you already have. See [Importing Dives From a File](Importing-Dives-From-File).

## Related pages
- [Importing Dives From a File](Importing-Dives-From-File)
- [Species Catalogue and iNaturalist](Species-Catalogue-and-iNaturalist)
- [Backing Up Your Data & iCloud Sync](Data-Backup-iCloud-Sync)
