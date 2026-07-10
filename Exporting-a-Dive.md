# Exporting a Dive

Every dive can be exported individually, or your whole logbook can be exported at once, in several formats.

## Per-dive export
From a dive's detail screen, three export options are available:

- **XML** — BlueDive's own XML format (the same format read back in by [Importing Dives From a File](Importing-Dives-From-File), so it round-trips cleanly between BlueDive installs, or serves as a backup of that single dive).
- **UDDF** — the open, cross-application Universal Dive Data Format, for interoperability with other dive-logging software.
- **PDF logbook page** — a printable, formatted page for the dive (see below).

Exported files are named automatically as `BlueDive_YYYY-MM-DD_SiteName.ext`, using the dive's date and site name (or location if no site name is set), with unsafe filename characters stripped.

On macOS, exporting opens a native Save panel; on iOS, it opens the system file exporter/share sheet.

Two hidden tabs on the dive detail screen — **XML Export** and **UDDF Export** — let you preview the exact XML/UDDF content that would be generated for that dive before saving it.

## The PDF Logbook page
The PDF export generates a formatted logbook page for the dive, including:
- A BlueDive-branded header with dive number and star rating
- Dive info (date, times, diver, depth, duration)
- Site details
- The dive profile chart
- Conditions and gas information

This mirrors the look of a traditional paper logbook page, suitable for printing or sharing with an instructor for a certification sign-off.

## Exporting your whole logbook
From the Dives tab toolbar/overflow menu:
- **Export All Dives to XML**
- **Export All Dives to UDDF**

Both only appear once you have at least one dive logged.

## Related pages
- [Importing Dives From a File](Importing-Dives-From-File)
- [Backing Up Your Data & iCloud Sync](Data-Backup-iCloud-Sync)
