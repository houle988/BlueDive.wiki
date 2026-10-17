# Importing Dives From a File

Besides live Bluetooth sync, BlueDive can import a dive log file exported from another app.

## Opening a file directly
You can open a supported dive file without using the in-app import button. Tap the file anywhere on your device — in the Files app, as a Mail or Messages attachment, or received over AirDrop — and it opens in BlueDive immediately.

**On Mac:** double-click the file in Finder, or Control-click it and choose **Open With → BlueDive**.

Supported for direct open:
- **BlueDive dive logs** (`.bluedive`) — tap to import, same **Import Options** sheet as the in-app picker
- **Garmin FIT** (`.fit`) — activity files from Garmin dive computers and wearables
- **UDDF** (`.uddf`) — Universal Dive Data Format
- **Subsurface** (`.ssrf`) — Subsurface dive log files

Gear, certification, and insurance files exported by BlueDive (`.bluedive`) can also be opened this way — tapping them takes you straight to the Equipment or Documents tab and starts the correct import flow. A species catalogue file opens the Marine Life tab's catalogue import (see [Species Catalogue & iNaturalist](Species-Catalogue-and-iNaturalist)), and a sync fingerprint file starts the fingerprint import (see [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints)).

## Starting an import from within the app
On the **Dives** tab, tap **+** → **Import**.

This opens a file picker (on Mac, the standard Open panel). Choose a single file to import — each import handles one file at a time, so repeat the steps if you have more than one file to bring in.

## Supported formats
BlueDive auto-detects the file format for you — you do not need to tell it which format you are importing:
1. **BlueDive** (`.bluedive`) — files previously exported by BlueDive itself (see [Exporting a Dive](Exporting-a-Dive)). Files exported by BlueDive 2.0 also carry the marine life species their sightings are linked to, with the species' pictures, so importing them on another device or into an empty logbook brings back those catalogue species and every sighting's link (see **Import Species** below).
2. **Garmin FIT** (`.fit`) — activity files recorded directly by a Garmin dive computer or wearable. The importer captures the full dive profile: depth, temperature, NDL, decompression stops, tank pressures, gas mixes, gas switches, CNS load, GPS entry/exit coordinates, water type, and decompression model with gradient factors. Multi-dive files are supported — each session in the file is imported as a separate dive. If the Garmin device is registered in your Gear list with a diver name, that diver is automatically assigned to the imported dives even when the file itself contains no profile name. The dive's start time is the local time shown on the watch, as with every other import, so FIT dives line up with dives downloaded over Bluetooth. Garmin dives imported with an earlier version of BlueDive keep their previous time; delete the dive first, then import the file again to correct its time (see [Duplicate Detection](Duplicate-Detection#garmin-fit-dives-from-an-earlier-version) for what happens if you import it again without deleting it). A FIT file that doesn't record the watch's local time offset keeps the time converted from UTC.
3. **UDDF** (Universal Dive Data Format) — an open, cross-application dive log standard.
4. **MacDive XML** — exported logs from the MacDive app. Since MacDive is no longer actively maintained, BlueDive is built partly as a modern alternative that can inherit an existing MacDive logbook.
5. **Subsurface** (`.ssrf`, or a Subsurface `.xml` export) — dive logs from the Subsurface app, imported directly with no conversion needed. Like UDDF, Subsurface files are always metric. Decompression information is read too: the dive is flagged as a decompression dive, its mandatory stops are listed in the Gas tab's **Decompression & Algorithm** card and in the exported PDF's **DECO INFO** section, and the profile chart's **Deco** overlay shades the deco phases. Values are read exactly as stored in the file — BlueDive doesn't recalculate them. Subsurface's older version-2 format isn't supported; if you see a message about it, re-export from Subsurface 4.6 or later.

If a file doesn't match any of these, you'll see an "Unrecognised file format" message.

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
- **Garmin FIT** files show the same **Import Options** screen with only **Import** and **Cancel** — no unit pickers and no gear toggle, since FIT files don't include equipment data.

In every case you can confirm with **Import** or back out with **Cancel**.

### Import Gear toggle
The **Import Gear** toggle decides whether equipment items listed in the file are brought in alongside the dives. It is on by default and appears for BlueDive, UDDF, Subsurface, and MacDive imports. When it's on, gear from the file is added and linked to the imported dives; when it's off, only the dives are imported. MacDive gear types are mapped to BlueDive's own equipment categories — see [Equipment & Gear List](Equipment-Gear-List).

### Import Species toggle
The **Import Species** toggle ("Add the file's species missing from the catalogue") appears only for BlueDive dive files that carry species. It is on by default.

- **On** — each sighting is linked to the matching species in your catalogue (the same species, or one known by one of its names); a species your catalogue doesn't have yet is created from the file, with its picture. Newly created species also take matching sightings already in your logbook, and are looked up on iNaturalist in the background when iNaturalist lookups are turned on.
- **Off** — sightings are linked only to species you already have, and no species is created.

Species already in your catalogue are never changed by an import. Imports from MacDive XML, UDDF, Subsurface and Garmin FIT never create species; their sightings are linked by name to species you already have. See [Species Catalogue & iNaturalist](Species-Catalogue-and-iNaturalist).

## Choosing units for MacDive imports
Because MacDive XML files don't reliably record which unit system they use, the **Import Units** screen lets you set units before importing:

- BlueDive scans the start of the file for a unit tag and, when it finds one, detects **Metric**, **Imperial**, or **Canadian** automatically. A banner shows the detected system, and every unit picker is already pre-set to match it — each shows a green **Auto** checkmark to confirm.
- If you change a unit by hand, its **Auto** control turns into a yellow "restore" button for just that field; **Apply All** resets every unit back to the detected system in one tap.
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

## Weather and photos
File imports don't fetch the weather. To fill in the weather of imported dives that have GPS coordinates, use **Settings → Online Services → Update Weather for All Dives** — see [Online Weather](Online-Weather).

Dive photos are added separately with **+** → **Import Photos** — see [Dive Photos](Dive-Photos).

## Matching existing dives
When importing, BlueDive tries to match incoming dives against ones you already have (by identifier where available, or by other matching data for older exports and manual logs that have no identifier) so the same dive isn't duplicated on repeated imports — see [Duplicate Detection](Duplicate-Detection).

## Migrating a MacDive library with the conversion script

Besides MacDive's own XML export, BlueDive offers a free conversion script, **macdive_to_bluedive.py**, that reads your MacDive library directly and writes BlueDive files ready to import. Because it reads MacDive's database as well as its XML export, it carries over more than the XML export alone, including:

- dives with their gear, tanks, profile samples, events and gas switches;
- your critters, as species in BlueDive's catalogue (name, species, category, size, notes and picture), with every sighting linked to its species — including critters tagged on photos;
- the data your dive computer originally downloaded into MacDive, when MacDive kept it: the script decodes it and uses the computer's own profile, dive time, maximum depth, tank pressures, decompression stops and gas switches when they agree with MacDive's values;
- gear, gear groups and service history, certifications, or the whole critter catalogue, each as its own file.

Values are copied as stored in MacDive and are never converted; distance, temperature, pressure and volume units are detected from the XML export.

### What you need
- A Mac with **Python 3.8** or later (no additional packages are needed). Run the script on the same Mac where you'll import into BlueDive, because dates are written in that Mac's time zone.
- Your MacDive database file (the `.sqlite` file of your MacDive library, usually in the `MacDive` folder of your user Library's Application Support folder).
- For dives: a MacDive XML export of the same library (in MacDive, **File → Export → XML**).
- Optional, for decoding your dive computer's original data: the Xcode command-line tools (install them with `xcode-select --install` in Terminal) and an internet connection the first time — the script then downloads and builds the decoding library itself. Without them, the conversion still works; it simply uses MacDive's values.

Download the script from the [Scripts folder of the BlueDive repository](https://github.com/houle988/BlueDive/tree/main/Scripts). The top of the script, and `python3 macdive_to_bluedive.py --help`, describe every option in detail.

### Running it
Open Terminal in the folder containing the script and run, for example:

```
python3 macdive_to_bluedive.py MacDive.sqlite dives.xml --export dives --weight-unit kg --macdive-xml MacDive-Export.xml
python3 macdive_to_bluedive.py MacDive.sqlite gear.xml --export gears --weight-unit kg
python3 macdive_to_bluedive.py MacDive.sqlite certs.xml --export certifications
python3 macdive_to_bluedive.py MacDive.sqlite species.bluedive --export species
```

| Option | What it does |
|---|---|
| `--export dives` / `gears` / `certifications` / `species` | What to convert (default: `dives`). |
| `--weight-unit kg` or `lbs` | The weight unit you used in MacDive (required for dives and gear). It can't be detected from the database; a weight that names its own unit (e.g. "9 kg") keeps it. |
| `--macdive-xml PATH` | Your MacDive XML export (required for dives). It must come from the same MacDive library. |
| `--import-unmatched-tanks` | For rebreather divers (off by default): on CCR/SCR dives whose computer marks its cylinders as oxygen or diluent, matches them to MacDive's tanks by role and gas, gives each tank the computer's pressures, and adds the cylinders MacDive never imported (an oxygen cylinder as 100 % O₂). Added cylinders have no size or working pressure, because the computer doesn't record them. |
| `--critter-species scientific` or `omit` | Whether MacDive's critter **Species** field holds scientific names (default) or group/common names to leave out. |
| `--critter-size-unit cm` or `in` | The unit of your critters' average size as MacDive shows it (default: cm). |
| `--critter-images PATH` | MacDive's **Critter Images** folder, if it isn't next to the database file. |
| `--schema` | Lists the database's tables and columns, without converting anything. |

For dives, the script also writes a log file next to the output, describing each dive's sources and any values it replaced, with a summary at the end of the run.

### Importing the files
- **Dives** — import the dives file with **+** → **Import** on the Dives tab. It already carries every species its sightings use, so keep **Import Species** on to create them.
- **Gear** — import it from the Equipment tab (see [Equipment & Gear List](Equipment-Gear-List)).
- **Certifications** — import it from the Documents tab (see [Certifications](Certifications)).
- **Species** — needed only for critters that no dive uses: import it with **Marine Life → … → Import Catalogue…**, before or after the dives. A species already in your catalogue is never duplicated or changed.

## Related pages
- [Duplicate Detection](Duplicate-Detection)
- [Exporting a Dive](Exporting-a-Dive)
- [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
- [Species Catalogue & iNaturalist](Species-Catalogue-and-iNaturalist)
- [Dive Photos](Dive-Photos)
- [Online Weather](Online-Weather)
