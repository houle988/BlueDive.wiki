# Importing Dives via Bluetooth Sync

BlueDive can connect directly to a supported dive computer over Bluetooth (BLE) and download dives without a cable or a computer.

## Starting a sync
Tap **+** → **Add a dive (Bluetooth)**.

Make sure your dive computer is turned on and in Bluetooth transfer mode before scanning.

## The Sync screen

When the screen opens it does not scan automatically. Instead it shows your previously synced computers first, so you can reconnect with a single tap.

### Known Dive Computers
Any computer you've synced before appears under **Known Dive Computers**, showing its name, serial number, the diver's name (when known), and when it was last synced. Tap a device to connect to it directly. BlueDive first tries to reconnect using the exact Bluetooth pairing it remembers; if that pairing is no longer available, it automatically searches for the device and connects as soon as it appears.

To remove a computer from this list, swipe left on it (iOS) or use its context menu and choose **Delete**. You'll be asked to confirm. Removing a known computer clears its sync bookmark, so the next sync will re-download all of its dives.

### Searching for new devices
Below the known devices are two sync options and a **Search for Devices** button:
- If you have no previously synced computers, the button's description invites you to search for nearby Bluetooth devices.
- If you do have known computers, the button lets you search for a new or previously unpaired dive computer.

Tap **Search for Devices** to begin scanning. Discovered computers appear under **Available Devices** as they're found, with a running count. Tap your computer to connect and download new dives.

While scanning, the toolbar offers a **Cancel** button and a refresh button to restart the search. If nothing appears, a reminder is shown to make sure your computer is turned on and in Bluetooth transfer mode.

## Correcting the detected model

BlueDive tries to identify each discovered computer automatically. If it detects the wrong model, tap the **info** button on the device row (or use the row's **Change Model** context action) to open the model picker.

The picker is searchable and grouped by brand. It offers:
- **Auto-detect**, which keeps BlueDive's automatic identification and shows what it detected.
- The full list of supported models, which you can filter with the search field.

Once you choose a model override, the device row shows the corrected model name in the main line, a "Detected: …" subtitle in orange to remind you what was auto-detected, and the info button changes to an orange pencil. Selecting **Auto-detect** again removes the override.

## Connecting a device the app already knows under a different pairing

Sometimes a computer you've synced before shows up as a new, unrecognized device — for example after you delete and re-add its Bluetooth pairing in your phone's settings, or after reinstalling the app. When you tap such a device, BlueDive checks whether its name or model matches a computer you've already synced:

- **One match** — an **Update Bluetooth Pairing?** prompt appears, identifying the computer (by the diver's name and last sync date, or by model, serial, and last sync date). You can choose:
  - **Connect** — reconnect to your existing computer and link it to this new pairing, so its sync history and bookmark carry over.
  - **Connect as New Device** — treat it as a brand-new computer with its own separate history.
  - **Cancel** — do nothing.
- **Several matches** — a **Which device is this?** picker lists the matching computers (with diver name, model, serial, and last sync date). Pick the one you're connecting, or choose **Connect as New Device**.

This keeps your dive history and sync bookmark attached to the right computer even when its Bluetooth identity changes.

## Fingerprints — how BlueDive avoids re-downloading everything
Each synced dive computer has a **fingerprint**: a bookmark of the last dive already downloaded. Normally, only dives newer than the last sync are fetched.

### Download All Dives
**Download All Dives** clears that bookmark so the computer re-sends every dive from the beginning. Dives already in your logbook aren't duplicated — they're merged: the computer's recorded data is refreshed while your personal entries are kept.

- **Refreshed from the computer**: depth, duration, temperatures, gas mixes, tank pressures, decompression data, dive profile, computer name, raw data, water type, and GPS coordinates.
- **Kept from your logbook**: notes, buddy, divemaster, rating, dive type, conditions, site name and details, dive number, and surface interval. Tank volume, working pressure, material, and type are also preserved unless the computer explicitly reports them.
- Clearing the fingerprint only affects the specific computer being synced — not your other paired devices. If no serial number is available yet, there is no bookmark to reset, so nothing is cleared.

**Download All Dives** is only available for known (previously synced) computers. When you're syncing a brand-new device from the **Available Devices** list, the toggle is shown but disabled, with a reminder that you should sync the device once first and then use the option afterward from the known-devices list.

You can also manage fingerprints directly from **Settings → Sync Fingerprints** (see [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints)).

## Clock sync
**Sync device clock** is turned on by default. When enabled, BlueDive sets the computer's internal clock to your device's current time and time zone immediately after a successful sync — useful for keeping dive timestamps accurate without manually adjusting the computer. This only applies to computers that support remote clock setting; on others, the option has no effect and the sync proceeds normally.

You can read more about all sync options by tapping the **info** button in the toolbar, which opens a **Sync Options** help sheet describing clock sync, Download All Dives, and how to re-download only dives newer than a specific point by overriding the sync fingerprint in **Settings → Bluetooth Import → Sync Fingerprints** (see [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints)).

## The sync in progress

The top of the screen shows the current stage with an icon and status text:
- **Searching** while scanning for computers.
- **Connecting** while establishing the link.
- **Downloading**, with a progress bar and a running count of dives downloaded.
- **Importing** while saving dives to your logbook.

A **Close** button is available during the Downloading stage if you need to abort a stalled transfer — tapping it cancels the connection and returns you to the scanner. The button is not available during Connecting or Importing.

To keep the transfer from being interrupted, your screen stays awake while a sync is active.

Once the dives have been downloaded, BlueDive asks whether you want to import them, showing how many dives it found. Choose **Import** to add them, or **Cancel** to discard the download.

## After the download
BlueDive shows a summary of the sync:
- how many dives were **imported** (new to your logbook),
- how many existing dives were **updated** (merged, in Download All Dives mode),
- how many were **already in your logbook** and skipped unchanged.

If there were no new dives, you'll see **No New Dives** and a note that your logbook is up to date.

If something goes wrong while *connecting to* or *downloading from* your dive computer, a **Sync Error** screen explains the problem and lets you **Retry** or **Close**. Retrying here restarts the sync from scanning, so it reconnects and downloads again. When a diagnostic log was recorded for that sync — that is, when [BLE Diagnostic Logging](Settings-Overview) was turned on *before* you connected — this screen also offers **Save Diagnostic Log**, so you can share everything the app exchanged with your dive computer for troubleshooting.

If the download succeeded but *saving* the dives to your logbook failed, the **Import Dives** confirmation reappears with a note that the previous save failed. Because the downloaded dives are still held for the session, tapping **Import** again retries the save immediately — there's no need to reconnect or download again. **Cancel** discards the downloaded dives.

## Related pages
- [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints)
- [Supported Dive Computers](Supported-Dive-Computers)
- [Importing Dives From a File](Importing-Dives-From-File)
- [Merging Dives](Merging-Dives)
