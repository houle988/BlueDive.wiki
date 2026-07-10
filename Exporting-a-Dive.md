# Exporting a Dive

Every dive can be exported individually, or your whole logbook can be exported at once, in several formats.

## Per-dive export
From a dive's detail screen, three export options are available:

- **XML** — BlueDive's own XML format (the same format read back in by [Importing Dives From a File](Importing-Dives-From-File), so it round-trips cleanly between BlueDive installs, or serves as a backup of that single dive).
- **UDDF** — the open, cross-application Universal Dive Data Format (version 3.2.3), for interoperability with other dive-logging software. UDDF stores all measurements in SI units (metres, Kelvin, Pascal, cubic metres).
- **PDF logbook page** — a printable, formatted page for the dive (see below).

Exported files are named automatically as `BlueDive_YYYY-MM-DD_SiteName.ext`, using the dive's date and site name (or location if no site name is set). Characters that aren't allowed in filenames are replaced with a hyphen (-).

On macOS, exporting opens a native Save panel; on iOS, it opens the system file exporter/share sheet.

## Previewing the XML and UDDF content
Two extra tabs on the dive detail screen — **XML Export** and **UDDF Export** — let you inspect the exact content that would be generated for the dive before saving it. Each preview tab offers:

- **Copy** — copies the complete content to the clipboard, ready to paste elsewhere.
- **Save As** — writes the content to a file, just like the regular export.

The on-screen preview shows the full content for most dives. For very long dives, the preview is trimmed to the first 500 lines and tells you how many more lines exist; the Copy and Save As buttons always use the complete, untrimmed content.

## The PDF logbook page
The PDF export produces a single, richly formatted logbook page for the dive. It mirrors the look of a traditional paper logbook page and is well suited to printing or sharing with an instructor for a certification sign-off. Sections that have no data (for example equipment, when none was recorded) are simply left out, and measurements use your preferred units.

The page includes:

- **Branded header** — the BlueDive logo and name, the dive number, and a star rating when one has been set.
- **Dive Information** — date, time, maximum temperature, minimum temperature, air temperature, platform (entry type), primary dive type, and the trip the dive belongs to.
- **Site Details** — site name, location, country, visibility, weather, surface conditions, current, environment, body of water, difficulty, entry and exit GPS coordinates, and altitude.
- **Dive Profile** — a depth-over-time chart of your dive, with the deepest point marked and any gas-change points labelled. Shown only when profile data is available.
- **Dive Statistics** — maximum depth, average depth, duration, RMV (air-consumption) rate, surface interval, weights, and the dive computer's name and serial number.
- **Tanks** — tank type and material, gas mix, volume, and start, end, and used pressures. Multi-tank dives are summarised one line per tank.
- **Deco Info** — decompression algorithm, gradient factors (GF Low/High), CNS oxygen percentage, and whether it was a no-deco or decompression dive, along with any recorded decompression stops.
- **Equipment Used** — the gear items logged for the dive, colour-coded by category. Appears only when equipment was recorded.
- **Notes** — your written notes for the dive, sized automatically to fit the available space.
- **Signature footer** — signature lines for Diver, Buddies, Dive Master, and Skipper, plus a footer showing which version of BlueDive generated the page and when.

## Exporting your whole logbook
From the Dives tab toolbar/overflow menu:

- **Export All Dives to XML**
- **Export All Dives to UDDF**

Both only appear once you have at least one dive logged.

## Related pages
- [Importing Dives From a File](Importing-Dives-From-File)
- [Backing Up Your Data & iCloud Sync](Data-Backup-iCloud-Sync)
