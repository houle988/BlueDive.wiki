# Importing Dives From a File

Besides live Bluetooth sync, BlueDive can import a dive log file exported from another app.

## Starting an import
- **iOS**: tap **+** → **Import**.
- **macOS**: click the "doc.badge.plus" icon in the toolbar — labelled "Import Dives".

This opens a file picker; choose one or more files to import.

## Supported formats
BlueDive auto-detects the file format for you — it does not need to be told which format you're importing:
1. **BlueDive XML** — files previously exported by BlueDive itself (see [Exporting a Dive](Exporting-a-Dive)).
2. **UDDF** (Universal Dive Data Format) — an open, cross-application dive log standard.
3. **MacDive XML** — exported logs from the MacDive app, identified by its DOCTYPE declaration. Since MacDive is no longer actively maintained, BlueDive is built partly as a modern alternative that can inherit an existing MacDive logbook.

If a file doesn't match any of these, you'll see an "Unrecognised file format" error explaining that MacDive XML, BlueDive XML, and UDDF are the supported formats.

## Choosing units for MacDive imports
MacDive XML files are ambiguous about units, so before importing one, BlueDive shows a **unit format picker**:
- It scans the start of the file for a `<units>` tag and, if found, detects **Metric**, **Imperial**, or **Canadian** automatically and pre-selects matching values for distance, temperature, pressure, volume, and weight.
- If no `<units>` tag is found, you'll need to set each unit manually.
- You can also choose "Apply All" to apply a full unit system at once, or set units individually.
- A toggle lets you choose whether to **import gear** listed in the file alongside the dives (MacDive gear types are mapped to BlueDive's own equipment categories — see [Equipment & Gear List](Equipment-Gear-List)).

## Matching existing dives
When importing, BlueDive tries to match incoming dives against ones you already have (by identifier where available, or other matching data for older exports/manual logs without identifiers) so the same dive isn't duplicated on repeated imports — see [Duplicate Detection](Duplicate-Detection).

## Related pages
- [Duplicate Detection](Duplicate-Detection)
- [Exporting a Dive](Exporting-a-Dive)
- [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
