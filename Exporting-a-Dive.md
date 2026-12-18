# Exporting a Dive

Every dive can be exported individually, or your whole logbook can be exported at once, in several formats.

## Per-dive export
From a dive's detail screen, tap the share (export) button in the toolbar. Three export options are available: **Export Dive to XML**, **Export Dive to UDDF**, and **Export Dive to PDF**.

The same three exports are also offered from the dive list, without opening the dive: swipe right on a dive and tap **Options**, or use the dive's context menu (see [Dive Options](The-Main-Screen#dive-options)).

- **XML** — BlueDive's own format, saved as a `.bluedive` file. Tapping a `.bluedive` file anywhere on your device (Files app, Mail, AirDrop) opens it directly in BlueDive without an "Open With" prompt. This format round-trips cleanly between BlueDive installs and is the recommended way to back up or transfer individual dives. It also carries the species from your [species catalogue](Species-Catalogue-and-iNaturalist) that the dive's marine life is linked to, with their featured images, so importing the file on another device or into an empty logbook brings back those species and every sighting's link. Species that none of the exported sightings use are left out.
- **UDDF** — the open, cross-application Universal Dive Data Format (version 3.2.3), for interoperability with other dive-logging software. UDDF stores all measurements in SI units (metres, Kelvin, Pascal, cubic metres).
- **PDF** — a printable, formatted logbook page for the dive (see below).

Exported files are named automatically as `BlueDive_YYYY-MM-DD_SiteName.bluedive` (or `.uddf` / `.pdf`), using the dive's date and site name (or location if no site name is set). The date is the day the dive is shown on (in its recorded time zone, see [Dive Times & Time Zones](Dive-Times-and-Time-Zones)), always written in the Gregorian calendar with Western digits, whatever your region's calendar. Characters that aren't allowed in filenames are replaced with a hyphen (-).

Exporting opens a save dialog so you can choose where to store the file. **On Mac,** this is the standard save panel. See [BlueDive on Mac](BlueDive-on-Mac).

Dive photos are not included in XML or UDDF exports.

### What XML and UDDF exports contain
- **Duration** — both formats write the dive's own duration: the dive time recorded by the dive computer or imported file, to the second when the dive has one, else its minutes. The length of the recorded profile, which is often longer because many computers keep logging at the surface, isn't used, so exporting and importing a dive again keeps its duration unchanged. An XML export also records whether the dive time is known to the second, so a dive logged in whole minutes is imported back in whole minutes; UDDF has a single duration in seconds, so the same dive comes back from a UDDF file shown with seconds (for example "45m 00s").
- **Surface pressure** — written in both formats when the dive has one.
- **Start time and time zone** — an XML export writes the dive's start time with its recorded time zone, so importing it on another device, or in another time zone, shows the same time and day. A UDDF export writes the start time with its UTC offset (for example `2026-03-10T10:00:00-04:00`); a dive without a recorded time zone is written in UTC, as before. See [Dive Times & Time Zones](Dive-Times-and-Time-Zones).
- **Tide** — an XML export writes the **Tide Height** and **Tide State** you entered (see [Dive Detail — Conditions Tab](Dive-Conditions-Tab)). UDDF has no tide element, so a UDDF export leaves them out.
- **Current** — a UDDF export writes the current with UDDF's own keywords (for example **Weak** as `mild-current`), so other apps read it. Earlier versions didn't write it at all.
- **Gas names** — a UDDF export names each gas mix by its gas type (Air, Nitrox, Oxygen, Trimix, Heliox or Hypoxic), as the Gas tab does: a mix with 98% oxygen or more and no helium is named Oxygen.
- **CCR setpoints** — written in both formats: in UDDF, at each setpoint change, with each switch between closed circuit and open circuit (bailout) marked. A dive whose dive types include "Semi-Rebreather" or "PSCR" is marked as semi-closed circuit in UDDF.
- **Heart rate** — written in both formats on each profile sample that has one. An XML export writes it exactly as stored; UDDF writes it to 4 decimal places, which keeps a whole-number heart rate unchanged (see [Dive Detail — Overview Tab](Dive-Detail-Overview-Tab#heart-rate)).
- **TTS and RBT** — an XML export writes the time to surface and remaining bottom time of each profile sample, exactly as stored, so a round trip loses nothing. UDDF has no time-to-surface value, so a UDDF export writes the remaining bottom time only.
- **Notes** — an XML export keeps your notes exactly as typed. A UDDF export writes each dive's notes as a single paragraph with their line breaks, blank lines and indentation, as Subsurface does, so a UDDF round trip keeps the whole note and Subsurface imports all of it, not only the first line.

## The PDF logbook page
The PDF export produces a richly formatted logbook page for the dive — a single page, unless long notes continue onto further pages (see **Notes** below). It mirrors the look of a traditional paper logbook page and is well suited to printing or sharing with an instructor for a certification sign-off. Only the **Dive Profile** and **Equipment Used** sections are ever fully left out when they have no data; every other section always appears, showing an em dash (—) for a missing value or, for Notes specifically, the placeholder text "No notes." Measurements use your preferred units.

The page includes:

- **Branded header** — the BlueDive logo and name, the dive number, and a star rating when one has been set.
- **Dive Information** — date, time, maximum temperature, minimum temperature, air temperature, entry type, primary dive type, and the trip the dive belongs to (grouped with your trip settings in Settings → Dive Sequence → Trips, see [Dive Trips](Dive-Trips); an em dash when the dive's group has fewer dives than **Minimum dives per trip**). The date and time are those shown on the dive, in its recorded time zone. A dive with a heart rate also gets a **Heart Rate** field: the average of the readings, then the lowest and highest (for example "108 bpm (90–127)"), as on the Overview tab; the PDF's profile chart doesn't draw the heart rate.
- **Site Details** — site name, location, country (followed by its flag when the name is a known country, for example "Egypt 🇪🇬"), visibility, weather, surface conditions (labelled "Conditions"), current, wind, wind direction, water type (labelled "Environment"), body of water, difficulty, entry and exit GPS coordinates, altitude, the surface pressure recorded by the dive computer or imported file (labelled "Surface Pressure", in bar), and the tide you entered ("Tide Height" and "Tide State").
- **Dive Profile** — a depth-over-time chart of your dive, with the deepest point marked and any gas-change points labelled. Depth gridlines and time labels fall on round values (for example 0, 10, 20 m and 0, 10, 20 min), with each time label centred under its gridline. Shown only when profile data is available. For dives with decompression data, the chart also shows the same decompression-ceiling band and mandatory-stop diamond markers as the in-app chart's Deco overlay — including respecting **Hide early-cleared decompression stops** in Settings → Dive Profile, if turned on.
- **Dive Statistics** — maximum depth, average depth (both shown as 0.0 rather than left blank for a manually-entered dive with no depth recorded), duration (to the second when the dive computer or imported file recorded the dive time, for example "1h 08m 34s"), RMV (air-consumption) rate, surface interval, weights, and the dive computer's name and serial number.
- **Tanks** — for a single-tank dive: tank type and material, gas mix, volume, and start, end, and used (consumed) pressures, each in its own row. Multi-tank dives are summarized one compact line per tank instead (type, gas, volume, and start→end pressure) — the material and a separate used-pressure figure are only shown in the single-tank layout. A twinset's volume is per cylinder, followed by the pair's total in parentheses (for example "12.9 L (25.8 L)"), as on the Gas tab.
- **Deco Info** — decompression algorithm, gradient factors (GF Low/High), oxygen exposure, and the dive type ("Deco dive" or "No-deco") always appear. The oxygen exposure is calculated from the profiles as on the [Deco & O₂ tab](Dive-Deco-O2-Tab): **CNS O₂ (calc.)** at the end of the dive (the dive computer's **CNS O₂** when it can't be calculated), **CNS 24 h**, the dive's **OTU**, and the OTU against its NOAA limit — **OTU Today** against the single-day limit for one day of diving, or **OTU Series** against the total for the days in a row, with the number of days. On several days in a row, an extra **OTU Today** field shows the day's OTU against the daily average, coloured green, yellow or red as on the tab; the recorded decompression stops (type, depth, and duration) are listed only for decompression dives that recorded them.
- **Equipment Used** — the gear items logged for the dive, colour-coded by category. Appears only when equipment was recorded.
- **Notes** — your written notes for the dive; shows "No notes" when you haven't written any. Notes that don't fit the space left on the first page are first printed smaller, down to a minimum size. Notes too long even at that size are printed at the normal size and continue on extra pages titled **NOTES (CONTINUED)**, each with the same header and signature footer as the first page, so every page identifies the dive and can be signed; when the first page has no room left at all, the notes start on page 2. When **Settings → Dive Profile → Format notes as Markdown** is on, the notes are printed with their Markdown formatting (headings, bold and italic, lists, quotes, code, tables and links), as on the dive's Notes tab.
- **Signature footer** — signature lines for Diver, Buddies, Dive Master, and Skipper, each falling back to a placeholder ("Solo Diver," "No buddy," "No dive master," "No skipper") when that field is blank, plus a footer showing which version of BlueDive generated the page and when.

## Exporting your whole logbook
From the more options menu (**•••**) in the Dives tab toolbar:

- **Export All Dives to XML** — saves a `.bluedive` file containing your entire logbook, including the species your sightings are linked to.
- **Export All Dives to UDDF**

Both only appear once you have at least one dive logged. They export every dive in the logbook, for every diver, whatever diver filter or other filters are active. The file is named `BlueDive_Export_YYYY-MM-DD.bluedive` (or `.uddf`), using the date of the export, always written in the Gregorian calendar with Western digits, whatever your region's calendar.

A progress overlay appears during the export — first a spinner while BlueDive prepares the file, then a progress bar ("X of N dives exported") as each dive is processed. On iPhone and iPad, the save dialog opens once the file is ready; **on Mac,** the save panel opens first and the export runs after you choose where to save.

To take your dives into a spreadsheet instead, use **Export CSV** on the Statistics dashboard, which saves one row per dive it shows — see [Statistics Dashboard](Statistics-Dashboard#exporting-to-csv).

When you import a BlueDive file that carries species, the import options include an **Import Species** switch (on by default): on, species missing from your catalogue are created from the file; off, sightings are linked only to species you already have. See [Importing Dives From a File](Importing-Dives-From-File).

## Related pages
- [Importing Dives From a File](Importing-Dives-From-File)
- [Species Catalogue and iNaturalist](Species-Catalogue-and-iNaturalist)
- [Backing Up & Restoring Your Data & iCloud Sync](Data-Backup-iCloud-Sync)
