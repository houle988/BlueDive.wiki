# Importing Dives From a File

Besides live Bluetooth sync, BlueDive can import a dive log file exported from another app.

## Opening a file directly
You can open a supported dive file without using the in-app import button. Tap the file anywhere on your device — in the Files app, as a Mail or Messages attachment, or received over AirDrop — and it opens in BlueDive immediately.

**On Mac:** double-click the file in Finder, or Control-click it and choose **Open With → BlueDive**. The file is imported in the BlueDive window that is already open; a new window opens only when none is open.

If BlueDive is already running on another tab, it switches to the **Dives** tab so you can see the import screen or any error message, then moves on to the right tab for gear, certification, insurance and species files. Each file is imported once, even with several BlueDive windows open on a Mac.

Supported for direct open:
- **BlueDive dive logs** (`.bluedive`) — tap to import, same **Import Options** sheet as the in-app picker
- **Garmin FIT** (`.fit`) — activity files from Garmin dive computers and wearables
- **UDDF** (`.uddf`) — Universal Dive Data Format
- **Subsurface** (`.ssrf`) — Subsurface dive log files

Gear, certification, and insurance files exported by BlueDive (`.bluedive`) can also be opened this way — tapping them takes you straight to the Equipment or Documents tab and starts the correct import flow. A species catalogue file opens the Marine Life tab's catalogue import (see [Species Catalogue & iNaturalist](Species-Catalogue-and-iNaturalist)), and a sync fingerprint file starts the fingerprint import (see [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints)). If you have hidden the tab such a file belongs to (Equipment, Documents or Marine Life) in **Settings → Appearance & Language → Main Tabs**, the file is not imported: a message says the tab is hidden and asks you to show it again, then open the file again.

## Starting an import from within the app
On the **Dives** tab, tap **+** → **Import**.

This opens a file picker (on Mac, the standard Open panel). Choose a single file to import — each import handles one file at a time, so repeat the steps if you have more than one file to bring in.

## Supported formats
BlueDive auto-detects the file format for you — you do not need to tell it which format you are importing:
1. **BlueDive** (`.bluedive`) — files previously exported by BlueDive itself (see [Exporting a Dive](Exporting-a-Dive)). Files exported by BlueDive 2.0 also carry the marine life species their sightings are linked to, with the species' pictures, so importing them on another device or into an empty logbook brings back those catalogue species and every sighting's link (see **Import Species** below).
2. **Garmin FIT** (`.fit`) — activity files recorded directly by a Garmin dive computer or wearable. The importer captures the full dive profile: depth, temperature, NDL, decompression stops, tank pressures, gas mixes, gas switches, CNS load, GPS entry/exit coordinates, water type, and decompression model with gradient factors. Multi-dive files are supported — each session in the file is imported as a separate dive. If the Garmin device is registered in your Gear list with a diver name, that diver is automatically assigned to the imported dives even when the file itself contains no profile name. Each dive keeps the dive number the watch gave it, unless **Continue Numbering** is on (see below). The dive type comes from the watch's dive mode: CCR diving gives **Rebreather**, single-gas and multi-gas diving **Open Circuit**, gauge **Gauge**, and apnea diving or apnea hunting **Freediving**; a file without a diving mode gets no dive type. A gas marked "backup only" on the watch (for example a CCR bailout) that was never breathed is kept as a gas-only tank, after the tanks breathed during the dive; an unbreathed gas that was only enabled is still left out. Dives imported earlier are unchanged. The dive computer's name and serial number are those of the watch itself, never those of a paired tank transmitter; when the file doesn't name the product, BlueDive names the known Descent models (including the Descent G2 and X10, and the Asia versions of the Mk2, Mk2s and G1) and any other Garmin product simply "Garmin". Garmin dives imported before BlueDive 2.2.1 have no dive number from the watch; delete such a dive, then import its file again to get it. The dive's start time is the local time shown on the watch, as with every other import, so FIT dives line up with dives downloaded over Bluetooth. Garmin dives imported with an earlier version of BlueDive keep their previous time; delete the dive first, then import the file again to correct its time (see [Duplicate Detection](Duplicate-Detection#garmin-fit-dives-from-an-earlier-version) for what happens if you import it again without deleting it). A FIT file that doesn't record the watch's local time offset keeps the time converted from UTC.
3. **UDDF** (Universal Dive Data Format) — an open, cross-application dive log standard. The current is read from UDDF's keywords into BlueDive's own choices (for example `mild-current` becomes **Weak**); a value UDDF doesn't define is kept as written. Dives imported before BlueDive 2.3 keep the keyword as it was imported until you edit their conditions. A start time written with a UTC offset (for example `2026-03-10T10:00:00-04:00`) keeps that offset as the dive's time zone; a time in UTC (`Z`) records none.
4. **MacDive XML** — exported logs from the MacDive app. Since MacDive is no longer actively maintained, BlueDive is built partly as a modern alternative that can inherit an existing MacDive logbook.
5. **Subsurface** (`.ssrf`, or a Subsurface `.xml` export) — dive logs from the Subsurface app, imported directly with no conversion needed. Like UDDF, Subsurface files are always metric. Decompression information is read too: the dive is flagged as a decompression dive, its mandatory stops are listed in the **Decompression & Algorithm** card of the [Deco & O₂ tab](Dive-Deco-O2-Tab) and in the exported PDF's **DECO INFO** section, and the profile chart's **Deco** overlay shades the deco phases. Values are read exactly as stored in the file — BlueDive doesn't recalculate them. Subsurface's older version-2 format isn't supported; if you see a message about it, re-export from Subsurface 4.6 or later.

If a file doesn't match any of these, you'll see an "Unrecognised file format" message.

## Dive time, setpoints, surface pressure, TTS and RBT
These values are imported as the file stores them:

- **Dive time** — MacDive XML, UDDF, Subsurface and Garmin FIT files record the dive time in seconds, and the imported dive keeps it to the second: its **Duration** shows, for example, "1h 08m 34s", while the dive list shows the minutes, rounded to the nearest minute (30 seconds round up). A BlueDive file brings back the seconds only for dives that had a dive time in seconds when they were exported with BlueDive 2.1 or later; its other dives, and every dive in a file from an earlier version, are imported in whole minutes. Because UDDF has only one duration, a dive logged in whole minutes (for example a manual 45-minute dive) comes back from a UDDF export with seconds ("45m 00s") — the same time, written differently. Use a BlueDive file to move dives between BlueDive logbooks exactly as they are.
- **CCR setpoints** — read from Subsurface (on CCR and PSCR dives), UDDF and BlueDive files, sample by sample. Bailouts to open circuit are followed, so no setpoint is carried into the open-circuit part of the dive. From Subsurface files, BlueDive also reads the PPO₂ the dive computer recorded itself.
- **Surface pressure** — read from UDDF, Subsurface (from the dive's first dive computer) and BlueDive files, and shown in bar as **Surface Pressure** in the dive's Conditions tab (see [Dive Detail — Conditions Tab](Dive-Conditions-Tab)). A value outside 0.4–1.2 bar isn't imported. MacDive XML and Garmin FIT files carry no surface pressure.

- **Time to surface (TTS) and remaining bottom time (RBT)** — read sample by sample from Garmin FIT (time to surface and air time remaining), Subsurface and BlueDive files; UDDF files carry RBT only, as the format has no time-to-surface value. MacDive XML files carry neither. They appear in the Samples tab and the chart's tooltip (see [Dive Detail — Samples Tab](Dive-Samples-Tab)). In Subsurface files, an RBT of 0 means the computer reported none, so it isn't saved.
- **Heart rate** — read from UDDF, Subsurface, Garmin FIT and BlueDive files, on the samples where the file has one, and shown on the profile chart, in the Overview tab's **HEART RATE** card and in the Samples tab's **HR** column (see [Dive Detail — Overview Tab](Dive-Detail-Overview-Tab#heart-rate)). Garmin FIT files give the heart rate the watch recorded (from the wrist or a chest strap). Subsurface writes a heart rate only when it changes, so BlueDive carries each value forward to the following samples until the next one, as Subsurface means it. A reading of 0 (no belt paired) isn't imported. MacDive XML files carry none, but the [MacDive migration script](Migrating-From-MacDive) can add it from MacDive's raw dive computer data.

Dives imported with an earlier version of BlueDive keep what that version saved; to bring in these values, delete those dives and import the file again.

## Exporting a FIT file from the Garmin Dive app

To send a dive from your Garmin device to BlueDive, use the **Garmin Dive** app (not Garmin Connect):

1. Open **Garmin Dive** and tap the dive you want to export to open its detail screen.
2. Tap the **three-dot menu** (⋯) near the top of the screen.
3. Choose **Export Dive as FIT File**.
4. A share sheet appears with a list of apps. Scroll through the list and tap **BlueDive**. If BlueDive isn't immediately visible, scroll to the end of the list and tap **More** — you'll find it there.
5. BlueDive opens and the import flow begins automatically.

## The import options screen
After you pick a file, BlueDive shows an import screen before the dives are added. What it contains depends on the file format:

- **MacDive XML** files are ambiguous about units, so the screen is titled **Import Units** and includes unit pickers (described below) along with an **Import Gear** toggle.
- **BlueDive**, **UDDF**, and **Subsurface** files already carry their own units (Subsurface, like UDDF, is always metric), so the screen is titled **Import Options** and shows the **Import Gear** toggle — plus an **Import Species** toggle for BlueDive files that carry marine life species. No unit pickers appear because the units are read directly from the file.
- **Garmin FIT** files show the same **Import Options** screen with only the **Continue Numbering** switch — no unit pickers and no gear toggle, since FIT files don't include equipment data.

MacDive XML, UDDF, Subsurface and Garmin FIT imports also show the **Continue Numbering** switch (described below); BlueDive files always keep their dive numbers and don't show it.

In every case you can confirm with **Import** or back out with **Cancel**.

### Continue Numbering switch
The **Continue Numbering** switch ("Number the dives after the diver's highest dive number instead of keeping the file's numbers") decides how the imported dives are numbered:

- **On** — the imported dives are numbered after the highest dive number of their diver, in date order. A dive is numbered with its diver: the diver named in the file, else the diver of its dive computer in your Equipment list; a dive with neither is numbered with your dives that have no diver (Subsurface files never name a diver). Dives older than your logbook's newest dive are numbered after it too; to put every dive back in date order, use **Renumber dives** in **Settings → Dive Sequence** (dives without a diver name are not renumbered; see [Settings Overview](Settings-Overview#dive-sequence)).
- **Off** — the dives keep the numbers in the file. Dives the file gives no number are still numbered in date order.

Whether the switch starts on is set in **Settings → File Import → Continue numbering from my logbook**: **Off**, **On**, or **Last Used** (the default), which keeps the choice you made for your last import and starts on. The choice is recorded when you tap **Import**. This setting is also a step of **Getting Started** (Settings → About → Getting Started). File imports never run automatic dive sequencing: surface intervals and numbers of your other dives are not changed.

### Import Gear toggle
The **Import Gear** toggle decides whether equipment items listed in the file are brought in alongside the dives. It is on by default and appears for BlueDive, UDDF, Subsurface, and MacDive imports. When it's on, gear from the file is added and linked to the imported dives; when it's off, only the dives are imported. Gear already in your logbook is matched first by its BlueDive identifier, then by its name and category together with its serial number — or, for an item without a serial number, its diver. In a BlueDive file, items with identifiers of their own stay separate records even when they share a name and serial number — for example two regulators of the same model — so each dive stays linked to the right one, and a gear file and a dive file can be imported in either order. MacDive gear types are mapped to BlueDive's own equipment categories — see [Equipment & Gear List](Equipment-Gear-List).

### Import Species toggle
The **Import Species** toggle ("Add the file's species missing from the catalogue") appears only for BlueDive dive files that carry species. It is on by default.

- **On** — each sighting is linked to the matching species in your catalogue (the same species, or one known by one of its names); a species your catalogue doesn't have yet is created from the file, with its picture. Newly created species also take matching sightings already in your logbook, and are looked up on iNaturalist in the background when iNaturalist lookups are turned on.
- **Off** — sightings are linked only to species you already have, and no species is created.

Species already in your catalogue are never changed by an import. Imports from MacDive XML, UDDF, Subsurface and Garmin FIT never create species; their sightings are linked by name to species you already have. See [Species Catalogue & iNaturalist](Species-Catalogue-and-iNaturalist).

## Choosing units for MacDive imports
Because MacDive XML files don't reliably record which unit system they use, the **Import Units** screen lets you set units before importing:

- BlueDive scans the start of the file for a unit tag and, when it finds one, detects **Metric**, **Imperial**, or **Canadian** automatically. A banner shows the detected system, and every unit picker is already pre-set to match it — each shows a green **Auto** checkmark to confirm.
- If you change a unit by hand, its **Auto** control turns into a yellow "restore" button for just that field; **Apply All** resets every unit back to the detected system in one tap. It changes only the units and leaves the **Import Gear** and **Continue Numbering** switches as they are.
- If no unit tag is found, the banner tells you so, and you'll need to set each unit manually.

You can set the following units, either individually or all at once:

| Unit | Available options |
| --- | --- |
| Distance / Depth | Metres (m), Feet (ft) |
| Temperature | Celsius (°C), Fahrenheit (°F), Kelvin (°K) |
| Pressure | Bar, PSI, Pascal (Pa) |
| Volume / Tank Size | Litres (L), Cubic Feet (ft³) |
| Weight | Kilograms (kg), Pounds (lb) |

BlueDive, UDDF, Subsurface and Garmin FIT files don't show these pickers — their units are already known and applied automatically.

## Import progress
A progress bar ("X of N dives imported") appears during the import so you can track how far along the process is; a spinner covers the initial file-parsing step before the bar starts moving.

## Time zone
Each imported dive records the time zone its start time was read in, so it shows the same time and day on any device and in any time zone: the time zone of the device that imports MacDive XML, Subsurface and UDDF files without an offset; the offset written in a UDDF file; for Garmin FIT, the time zone of the importing device when the watch recorded its local time (otherwise none); and, for a BlueDive file, the time zone the dive had when it was exported (none for files from earlier versions). See [Dive Times & Time Zones](Dive-Times-and-Time-Zones).

## Weather and photos
File imports don't fetch the weather. To fill in the weather of imported dives that have GPS coordinates, use **Settings → Online Services → Update Weather for All Dives** — see [Online Weather](Online-Weather).

Dive photos are added separately with **+** → **Import Photos** — see [Dive Photos](Dive-Photos).

## Matching existing dives
When importing, BlueDive tries to match incoming dives against ones you already have (by identifier where available, or by other matching data for older exports and manual logs that have no identifier) so the same dive isn't duplicated on repeated imports — see [Duplicate Detection](Duplicate-Detection).

## Migrating a MacDive library with the conversion script

Besides MacDive's own XML export, a free conversion script reads your MacDive library directly and carries over more: computer data, critters as catalogue species, gear and certifications. See [Migrating From MacDive](Migrating-From-MacDive).

## Related pages
- [Migrating From MacDive](Migrating-From-MacDive)
- [Duplicate Detection](Duplicate-Detection)
- [Exporting a Dive](Exporting-a-Dive)
- [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
- [Species Catalogue & iNaturalist](Species-Catalogue-and-iNaturalist)
- [Dive Photos](Dive-Photos)
- [Online Weather](Online-Weather)
- [Dive Times & Time Zones](Dive-Times-and-Time-Zones)
