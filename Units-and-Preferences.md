# Units & Preferences

BlueDive lets you set your preferred **display** unit independently for each measurement type:

- **Depth**
- **Pressure**
- **Temperature**
- **Volume** (tank size)
- **Weight**

Each is set with its own segmented control in Settings, and a summary line shows your current combination at a glance, e.g. "Depth in m · Pressure in bar · Temperature in °C · Volume in L · Weight in kg."

## How this interacts with imported/synced dives
Changing your preferred display units does **not** alter the underlying data. Every dive stores its raw values in the unit it was originally recorded or imported in (see the per-dive metadata fields covered in [Adding a Dive Manually](Adding-a-Dive-Manually)). BlueDive converts and displays each dive using your current preference, so you can freely mix metric and imperial dive computers, imports, and manual entries in one logbook without any data loss or double-conversion.

## Related pages
- [Adding a Dive Manually](Adding-a-Dive-Manually)
- [Tank Templates](Tank-Templates)
