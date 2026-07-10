# Importing Dives via Bluetooth Sync

BlueDive can connect directly to a supported dive computer over Bluetooth (BLE) and download dives without a cable or a computer.

## Starting a sync
- **iOS**: tap **+** → **Add a dive (Bluetooth)**.
- **macOS**: click the antenna icon in the toolbar — labelled "Sync Bluetooth Dive Computer".

Make sure your dive computer is turned on and in Bluetooth transfer mode before scanning.

## Known vs. new devices
- **Known Dive Computers**: any device you've synced before appears in a list — tap it to scan and connect automatically.
- **Available Devices**: for first-time pairing, BlueDive scans for nearby Bluetooth devices and lists them as they're discovered. Select your model to download new dives; if BlueDive detects the wrong model, use the info button to correct it.
- "Download All Dives" only appears for known (previously synced) computers — sync a new device once first from this screen, then use the quick-sync option from the main screen afterwards.

## Fingerprints — how BlueDive avoids re-downloading everything
Each synced dive computer has a **fingerprint**: a bookmark of the last dive already downloaded. Normally, only dives newer than the last sync are fetched.

- **Download All Dives** clears that bookmark so the computer re-sends every dive from the beginning. Dives already in your logbook aren't duplicated — they're merged: the computer's recorded data is refreshed while your personal entries are kept.
  - **Refreshed from the computer**: depth, duration, temperatures, gas mixes, tank pressures, decompression data, dive profile, computer name, raw data, water type, and GPS coordinates.
  - **Kept from your logbook**: notes, buddy, divemaster, rating, dive type, conditions, site name and details, dive number, and surface interval. Tank volume, working pressure, material, and type are also preserved unless the computer explicitly reports them.
  - Clearing the fingerprint only affects the specific computer being synced — not your other paired devices.
- You can also manage fingerprints directly from **Settings → Sync Fingerprints** (see [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints)).

## Clock sync
Enable "Set dive computer clock" to automatically set the computer's internal clock to your device's current time and time zone right after a successful sync — useful for keeping dive timestamps accurate without manually adjusting the computer. This only applies to computers that support remote clock setting; on others, the option has no effect.

## After the download
BlueDive shows a summary: how many dives were imported, how many existing dives were updated (merged), and how many were skipped because they already existed in your logbook unchanged.

## Related pages
- [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints)
- [Supported Dive Computers](Supported-Dive-Computers)
- [Importing Dives From a File](Importing-Dives-From-File)
- [Merging Dives](Merging-Dives)
