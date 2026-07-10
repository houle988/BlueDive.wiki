# Duplicate Detection

When importing dives — whether from a file or over Bluetooth — BlueDive tries to avoid creating duplicate entries for a dive you've already logged.

## How matching works

BlueDive compares each incoming dive against the dives already in your logbook using one of two approaches:

- **Same dive computer ID** — where the import contains a unique identifier for a dive, BlueDive matches incoming dives against your logbook using that identifier. This is the most reliable match.
- **Same date, depth and duration** — for dives without an identifier (older MacDive exports, hand-edited logs, or manual entries), BlueDive falls back to comparing the dive's date, maximum depth, and duration.

During Bluetooth sync, matching also relies on each device's stored fingerprint. See [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints) for details.

## The Duplicates Detected review

When BlueDive finds one or more dives in a file that already appear in your logbook, it shows a **Duplicates Detected** review before anything is imported, so you stay in control of what gets added.

At the top, a summary card gives you the counts at a glance:

- **In file** — the total number of dives contained in the file.
- **Duplicates** — how many of those dives already exist in your logbook.
- **New** — how many dives are not yet in your logbook.

If the file has a name, it is shown beneath the counts so you can confirm you're reviewing the right import.

Below the summary, BlueDive lists every dive it flagged as already in your logbook. Each entry shows:

- The dive site name.
- The date and time of the dive.
- The maximum depth and duration.
- The dive number from your logbook, when one exists.
- The reason it was matched — either "Same dive computer ID" or "Same date, depth and duration."

When there are many duplicates, only the first few are shown at first. Use **See All** to expand the full list and **Show Less** to collapse it again.

## Choosing what to do

The review offers three choices:

- **Skip Duplicates and Import the Rest** — adds only the new dives and leaves your existing dives untouched, so nothing is overwritten. When every dive in the file is already in your logbook, this option instead reads "Skip — Nothing New to Import" and there is nothing to add.
- **Import All Anyway** — imports every dive in the file, including the ones flagged as duplicates. This creates a second copy of each matched dive, so use it only when you intentionally want the duplicates added.
- **Cancel** — closes the review without importing anything.

Because "Import All Anyway" creates additional copies rather than combining dives, importing the same file more than once can leave you with repeated entries. To combine information from a duplicate into an existing dive instead, import only the new dives and then combine the entries yourself. See [Merging Dives](Merging-Dives).

## Related pages

- [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
- [Importing Dives From a File](Importing-Dives-From-File)
- [Merging Dives](Merging-Dives)
- [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints)
