# Migrating From MacDive

You can move your MacDive logbook to BlueDive in two ways:

- **MacDive's own XML export** — export from MacDive (**File → Export → XML**) and import the file in BlueDive (see [Importing Dives From a File](Importing-Dives-From-File)). Quick, but limited to what MacDive puts in its XML.
- **The conversion script** — described on this page. It reads your MacDive library directly and carries over much more.

## What the conversion script carries over

The free script **macdive_to_bluedive.py** reads your MacDive database together with a MacDive XML export of the same library, and writes BlueDive files ready to import. It carries over:

- dives with their gear, tanks, profile samples, events and gas switches;
- your critters, as species in BlueDive's catalogue (name, species, category, size, notes and picture), with every sighting linked to its species — including critters tagged on photos;
- the data your dive computer originally downloaded into MacDive, when MacDive kept it: the script decodes it and uses the computer's own profile, dive time, maximum depth, tank pressures, decompression stops and gas switches when they agree with MacDive's values. Since BlueDive 2.2, it also adds the time to surface (TTS) and remaining bottom time (RBT) the computer recorded, which MacDive's XML export doesn't carry, so a migrated dive shows them in the Samples tab and the chart's tooltip like a dive downloaded over Bluetooth. Since BlueDive 2.4, it also adds the heart rate the computer recorded (for example with a heart rate belt), only on the samples where the computer reported it, as the Bluetooth download does (see [Dive Detail — Overview Tab](Dive-Detail-Overview-Tab#heart-rate));
- gear, gear groups and service history, certifications, or the whole critter catalogue, each as its own file.

Values are copied as stored in MacDive and are never converted. One exception: MacDive's XML export writes an NDL of 0 on every sample for a computer that records no NDL; since BlueDive 2.4, the script leaves such an NDL out (a 0 among real NDL readings is kept). In BlueDive, a dive whose NDL is 0 on every sample — such as one migrated with an earlier version of the script — counts as having no NDL on the profile chart, and its stored zeros are left as they are. Distance, temperature, pressure and volume units are detected from the XML export's unit setting: **Metric** (metres, °C, bar, litres), **Canadian** (feet, °C, psi, cubic feet) or **Imperial** (feet, °F, psi, cubic feet).

Each dive time is carried over to the second: the dive computer's own dive time when its original data agrees with MacDive, otherwise MacDive's. BlueDive keeps the seconds and lists the dive in whole minutes (30 seconds and more round up; see [Importing Dives From a File](Importing-Dives-From-File#dive-time-setpoints-surface-pressure-tts-and-rbt)).

Not carried over: rebreather set-point switches (they are counted in the log).

### Dive times and time zones

Since BlueDive 2.3, the script reads the time zone MacDive saved with each dive and writes it into the BlueDive file, so BlueDive shows each dive at the same time and on the same day as MacDive, wherever you open your logbook, and each dive keeps the summer or winter time it was logged with (see [Dive Times & Time Zones](Dive-Times-and-Time-Zones)).

- A dive whose MacDive time zone is a fixed offset (such as `GMT+0200`), or a name your Mac's time zone list doesn't know, keeps that offset.
- A dive MacDive saved without a time zone, or with one the script can't read (or whose offset isn't a whole quarter hour within ±14 hours), uses your Mac's time zone, as before.
- Many dives MacDive downloaded from Shearwater computers carry the time zone "GMT"; they keep that moment, so BlueDive shows them at the time MacDive does.

Dives you migrated with an earlier version of the script aren't changed. To give them a time zone, use **Settings → Data Management → Review Older Dive Times** with your MacDive XML export (see [Dive Times & Time Zones](Dive-Times-and-Time-Zones)).

### The dive computer reader

To decode your dive computer's original data, the script uses the same reader built into BlueDive for Bluetooth downloads (its copy of libdivecomputer), so migrated dives are read exactly like dives downloaded from your computer. The first time you run an updated script, it downloads and prepares the reader, which needs an internet connection, and replaces the copy it kept from an earlier version; it downloads it again whenever BlueDive's copy is updated on GitHub (run from a BlueDive checkout, it uses that checkout's copy instead, without a download). If you're offline on that first run, your dives are still migrated, with their profiles taken from the MacDive XML export instead of the computer's original data; run the script again once you're online to get it.

## Before you start

- **Quit MacDive**, so its latest changes are saved to its database and MacDive and the script never use it at the same time. The script opens the database read-only and never changes it; with the command line, you can also work on a **copy** of the database file.
- **Back up BlueDive** if it already holds dives (**Settings → Data Management → Backup database**, see [Backing Up & Restoring Your Data & iCloud Sync](Data-Backup-iCloud-Sync)).
- If you logged dives in other time zones (trips abroad), migrate with the script rather than with MacDive's XML export: the export carries no time zone, so dives from another time zone would end up out of order, with wrong surface intervals (see [Dive times and time zones](#dive-times-and-time-zones) above).

## What you need

- A Mac with **Python 3.8** or later (no additional packages are needed). If Terminal answers `python3: command not found`, or macOS offers to install the command line developer tools, install Apple's command-line tools with `xcode-select --install`; they include Python. This free package doesn't need Xcode or an Apple ID. If the installer says the software isn't available from the Software Update server (mostly on beta versions of macOS), download **Command Line Tools for Xcode** from [developer.apple.com/download/all](https://developer.apple.com/download/all/) instead (sign in with a free Apple ID).
- Your MacDive database file: the `.sqlite` file of your MacDive library, usually in `~/Library/Application Support/MacDive/`. In Finder, choose **Go → Go to Folder…** and paste that path to find it.
- For dives: a MacDive XML export of the **same** library (in MacDive, **File → Export → XML**).
- Optional, for decoding your dive computer's original data: the Xcode command-line tools (`xcode-select --install`) and an internet connection the first time. The script then downloads and builds the decoding library itself and keeps it in `~/Library/Caches/BlueDive/macdive_to_bluedive/`; later runs use that copy, even offline. Without the tools, the conversion still works and simply uses MacDive's values.

Download the script from the [Scripts folder of the BlueDive repository](https://github.com/houle988/BlueDive/tree/main/Scripts). The top of the script, and `python3 macdive_to_bluedive.py --help`, describe every option in detail.

## Using the wizard (easiest)

In Terminal, run the script without any options: type `python3 ` (with a space), drag the script into the Terminal window, and press Return.

```
python3 macdive_to_bluedive.py
```

The wizard asks one question at a time; press Return to accept the suggested answer:

1. **MacDive database** — found by itself in `~/Library/Application Support/MacDive/` and read where it is, read-only (or from a temporary copy, deleted at the end, when SQLite cannot open it read-only — for example when its `-wal` file is missing). If MacDive is open, the wizard asks you to quit it first.
2. **What to convert** — gear, certifications, the species catalogue and dives (all by default).
3. **MacDive XML export** (for dives) — the newest exports on your Desktop and in Documents and Downloads are listed (not their subfolders); you can also drag the file into the Terminal window.
4. **Options** — the weight unit you used in MacDive, what your critters' **Species** field holds and the unit of their sizes. If there is no **Critter Images** folder next to the database, the wizard asks whether to choose the folder of your critter pictures. For dives, two options stay off unless you turn them on: leaving out tanks MacDive stored twice, and, for rebreather divers, matching the computer's cylinders to MacDive's tanks by role and gas (which can give an existing tank the computer's pressures) and adding the ones MacDive didn't keep (see `--drop-duplicate-tanks` and `--import-unmatched-tanks` in [Running it](#running-it)).
5. **Folder** — a new **BlueDive Migration** folder on your Desktop by default.

Before converting, the wizard shows the same conversion as command lines, which you can keep to run it again or to ask for help. It then writes `Gear.bluedive`, `Certifications.bluedive`, `Species.bluedive` and `Dives.bluedive` (with `Dives.log`) and lists the order in which to import them (see [Importing the files](#importing-the-files)).

macOS may ask whether Terminal may access your Desktop, Documents or Downloads folder: allow it so the wizard can find your export and save the files.

## Quick start (command line)

1. In MacDive, choose **File → Export → XML** and save the export (for example `MacDive-Export.xml`), then quit MacDive.
2. Copy the MacDive `.sqlite` database file into a working folder (for example a folder named `MacDive Migration` on your Desktop), together with the XML export and the script. If MacDive's **Critter Images** folder sits next to the database, copy it too, or use `--critter-images` (see below).
3. Open **Terminal** and go to that folder: type `cd ` (with a space), drag the folder into the Terminal window, and press Return.
4. Run the conversions you need (see [Running it](#running-it)).
5. Import the files in BlueDive (see [Importing the files](#importing-the-files)).

## Running it

Run, for example (replace `MacDive.sqlite` with your database file's name):

```
python3 macdive_to_bluedive.py MacDive.sqlite dives.xml --export dives --weight-unit kg --macdive-xml MacDive-Export.xml
python3 macdive_to_bluedive.py MacDive.sqlite gear.xml --export gears --weight-unit kg
python3 macdive_to_bluedive.py MacDive.sqlite certs.xml --export certifications
python3 macdive_to_bluedive.py MacDive.sqlite species.bluedive --export species
```

If MacDive's critter **Species** field holds group or common names rather than scientific names, add `--critter-species omit` to the dives and species commands:

```
python3 macdive_to_bluedive.py MacDive.sqlite dives.xml --export dives --weight-unit kg --macdive-xml MacDive-Export.xml --critter-species omit
```

| Option | What it does |
|---|---|
| `--export dives` / `gears` / `certifications` / `species` | What to convert (default: `dives`). |
| `--weight-unit kg` or `lbs` | The weight unit you used in MacDive (required for dives and gear). It can't be detected from the database; a weight that names its own unit (e.g. "9 kg") keeps it. |
| `--macdive-xml PATH` | Your MacDive XML export (required for dives). It must come from the same MacDive library. |
| `--import-unmatched-tanks` | For rebreather divers (off by default): on CCR/SCR dives whose computer marks its cylinders as oxygen or diluent, matches them to MacDive's tanks by role and gas, gives each tank the computer's pressures, and adds the cylinders MacDive never imported (an oxygen cylinder as 100 % O₂). Added cylinders have no size or working pressure, because the computer doesn't record them. |
| `--drop-duplicate-tanks` | Off by default: leaves out tanks that are exact copies of an earlier tank on the same dive (same MacDive tank, gas, size, working pressure, material and type, neither with a pressure) — rows MacDive stored twice. Tanks with a pressure are always kept. Two real stages of the same tank and gas logged without pressures look the same and would be left out too. |
| `--critter-species scientific` or `omit` | Whether MacDive's critter **Species** field holds scientific names (default) or group/common names to leave out. |
| `--critter-size-unit cm` or `in` | The unit of your critters' average size as MacDive shows it (default: cm). |
| `--critter-images PATH` | MacDive's **Critter Images** folder, if it isn't next to the database file — for example `--critter-images "$HOME/Library/Application Support/MacDive/Critter Images"`. |
| `--schema` | Lists the database's tables and columns without converting anything — useful when reporting a problem (`python3 macdive_to_bluedive.py MacDive.sqlite --schema`). |

## Reading the results

- **On screen**, the script ends with a summary: how many dives it matched to the XML export, how many dives got TTS and RBT from the computer's original data, the reasons any were not matched (for example `no_match` or `depth_mismatch`), how many species it wrote, and any critter pictures it could not find.
- **For dives**, it also writes a log file next to the output (for example `dives.log`). It describes each dive's sources — which values came from MacDive's database, the XML export or the dive computer's original data — the units used, and any values the computer's data replaced.
- TTS, RBT and heart rate come only from the computer's original data. A dive without it, or whose original data doesn't agree with MacDive and so keeps MacDive's own profile, has none of them. The log notes how many samples of each dive got a heart rate, or that the computer's data had one that wasn't used. RBT also needs air integration with gas time remaining turned on in the computer (on Shearwater, **GTR**).
- A dive the script can't match to the XML export is still converted from the database; it only lacks what the XML export provides, such as MacDive's profile samples (the computer's original data can still provide a profile).

## Importing the files

- **Dives** — import the dives file with **+** → **Import** on the Dives tab. It already carries every species its sightings use, so keep **Import Species** on to create them.
- **Gear** — import it from the Equipment tab (see [Equipment & Gear List](Equipment-Gear-List)).
- **Certifications** — import it from the Documents tab (see [Certifications](Certifications)).
- **Species** — needed only for critters that no dive uses: import it with **Marine Life → … → Import Catalogue…**, before or after the dives. A species already in your catalogue is never duplicated or changed.

You can also import every file with **+** → **Import** on the Dives tab (on a Mac, double-clicking a `.bluedive` file works too): gear, certifications and species files are sent to their own tab. If you have hidden that tab (**Settings → Appearance & Language → Main Tabs**), show it again before importing its file.

## Running it again

You can re-run the script and import again, for example after correcting something in MacDive. Each dive carries MacDive's own ID, so BlueDive recognizes the dives it already has and shows them as duplicates instead of adding them silently (see [Duplicate Detection](Duplicate-Detection)). Species are never duplicated.

## Troubleshooting

- **`python3: command not found`** — install the command-line tools with `xcode-select --install`, then try again.
- **"No such file or directory"** — Terminal isn't in the folder holding the files, or a name is misspelled. Use `cd` as in the quick start, or drag each file into the Terminal window to insert its full path.
- **Many dives not matched** — check that the XML export comes from the same MacDive library as the database, and that you exported it after your last changes in MacDive.
- **Critter pictures missing** — point `--critter-images` at MacDive's **Critter Images** folder.
- **Weights look wrong** — re-run with the `--weight-unit` you actually used in MacDive.

## Related pages
- [Importing Dives From a File](Importing-Dives-From-File)
- [Duplicate Detection](Duplicate-Detection)
- [Species Catalogue & iNaturalist](Species-Catalogue-and-iNaturalist)
- [Equipment & Gear List](Equipment-Gear-List)
- [Certifications](Certifications)
- [Backing Up & Restoring Your Data & iCloud Sync](Data-Backup-iCloud-Sync)
