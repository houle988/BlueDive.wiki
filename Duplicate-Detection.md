# Duplicate Detection

When importing dives — whether from a file or over Bluetooth — BlueDive tries to avoid creating duplicate entries for a dive you've already logged.

## How matching works
- Where an import format provides a unique dive identifier, BlueDive matches incoming dives against your existing logbook using that identifier.
- For files without identifiers (older MacDive exports, hand-edited logs, or manual entries), BlueDive falls back to matching on other available dive data.
- During Bluetooth sync specifically, matching also relies on each device's stored fingerprint — see [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints).

## What happens on a match
Depending on the import mode:
- **Already-in-logbook dives** are normally **skipped** entirely, so nothing is overwritten.
- In **Download All Dives** mode (Bluetooth) or when re-importing a file, matched dives are **merged** instead of skipped or duplicated: the computer/file's recorded dive data is refreshed, while your personal edits are preserved. See the "Refreshed vs. kept" breakdown in [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync).

## After an import
BlueDive reports a summary of the outcome — how many dives were newly imported, how many existing dives were updated (merged), and how many were skipped as already present — so you can see at a glance whether anything unexpected happened.

## Related pages
- [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
- [Importing Dives From a File](Importing-Dives-From-File)
- [Merging Dives](Merging-Dives)
