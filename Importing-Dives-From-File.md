# Importing Dives From a File

Besides live Bluetooth sync, BlueDive can import a dive log file exported from another app.

## Starting an import
- **iOS**: tap **+** → **Import**.
- **macOS**: click the "Import Dives" button in the toolbar.

This opens a file picker. Choose a single file to import — each import handles one file at a time, so repeat the steps if you have more than one file to bring in.

## Supported formats
BlueDive auto-detects the file format for you — you do not need to tell it which format you are importing:
1. **BlueDive XML** — files previously exported by BlueDive itself (see [Exporting a Dive](Exporting-a-Dive)).
2. **UDDF** (Universal Dive Data Format) — an open, cross-application dive log standard.
3. **MacDive XML** — exported logs from the MacDive app. Since MacDive is no longer actively maintained, BlueDive is built partly as a modern alternative that can inherit an existing MacDive logbook.

If a file doesn't match any of these, you'll see an "Unrecognised file format" message explaining that MacDive XML, BlueDive XML, and UDDF are the supported formats.

## The import options screen
After you pick a file, BlueDive shows an import screen before the dives are added. What it contains depends on the file format:

- **MacDive XML** files are ambiguous about units, so the screen is titled **Import Units** and includes unit pickers (described below) along with an **Import Gear** toggle.
- **BlueDive XML** and **UDDF** files already carry their own units, so the screen is titled **Import Options** and shows only the **Import Gear** toggle. No unit pickers appear because the units are read directly from the file.

In every case you can confirm with **Import** or back out with **Cancel**.

### Import Gear toggle
The **Import Gear** toggle decides whether equipment items listed in the file are brought in alongside the dives. It is on by default and works for all three formats. When it's on, gear from the file is added and linked to the imported dives; when it's off, only the dives are imported. MacDive gear types are mapped to BlueDive's own equipment categories — see [Equipment & Gear List](Equipment-Gear-List).

## Choosing units for MacDive imports
Because MacDive XML files don't reliably record which unit system they use, the **Import Units** screen lets you set units before importing:

- BlueDive scans the start of the file for a unit tag and, when it finds one, detects **Metric**, **Imperial**, or **Canadian** automatically. A banner shows the detected system.
- Use **Apply All** to switch every unit to the detected system at once, or use the **Auto** control on any individual unit to match just that one to what was detected.
- If no unit tag is found, the banner tells you so, and you'll need to set each unit manually.

You can set the following units, either individually or all at once:

| Unit | Available options |
| --- | --- |
| Distance / Depth | Meters (m), Feet (ft) |
| Temperature | Celsius (°C), Fahrenheit (°F), Kelvin (°K) |
| Pressure | Bar, PSI, Pascal (Pa) |
| Volume / Tank Size | Liters (L), Cubic Feet (ft³) |
| Weight | Kilograms (kg), Pounds (lb) |

BlueDive XML and UDDF files don't show these pickers — their units are already known and applied automatically.

## Matching existing dives
When importing, BlueDive tries to match incoming dives against ones you already have (by identifier where available, or by other matching data for older exports and manual logs that have no identifier) so the same dive isn't duplicated on repeated imports — see [Duplicate Detection](Duplicate-Detection).

## Related pages
- [Duplicate Detection](Duplicate-Detection)
- [Exporting a Dive](Exporting-a-Dive)
- [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
