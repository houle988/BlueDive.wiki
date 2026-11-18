# Dive Computer Sync & Fingerprints

A diagnostic screen for reviewing the sync state of every dive computer you've synced with BlueDive. It lets you inspect the "fingerprint" BlueDive stores for each device and, if needed, correct that fingerprint by hand.

To open it, go to **Settings → Bluetooth Import** and tap **Sync Fingerprints**. The same card also has **Export Fingerprints** and **Import Fingerprints**, described [below](#exporting-and-importing-fingerprints). The screen opens as a panel over Settings; tap **Close** in the top corner to return.

This is an advanced tool intended for troubleshooting. Everyday syncing does not require you to visit this screen at all — fingerprints are created and updated automatically.

## What a fingerprint is

Each time you sync a dive computer and it actually has at least one new dive to send, BlueDive stores a "fingerprint" — a bookmark of the newest dive already downloaded — so future syncs only fetch dives that are new. A fingerprint is saved automatically after the first successful sync with a device, and refreshed after every later sync that downloads something new; a sync that finds nothing new doesn't touch it. There is nothing to configure to start using them.

Fingerprints are kept per device and are tied to the computer's serial number, so each dive computer you've synced has its own independent bookmark. With iCloud sync turned on, they sync between your devices and come back after you reinstall the app. With iCloud sync off, they are stored only on this device and are deleted with the app, so keep an exported copy. Fingerprints can also be saved to a file and imported on another device (see below).

## What you'll see

At the top of the screen is a summary showing how many devices are registered: **No devices registered**, **1 device registered**, or the total count.

If you've never completed a sync, the screen shows an empty state explaining that fingerprints are saved automatically after the first successful sync.

Once you have synced at least one device, each registered computer appears as a row you can tap to expand. The collapsed row shows:

- The device name, or **Unknown Device** if BlueDive couldn't identify it.
- The device's serial number, or **No serial** if none is available.
- The device family (for example, the general model group the computer belongs to), when BlueDive has recorded it.

## Viewing a device's details

Tap a device row to expand it. The expanded view adds:

- **Updated** — the date and time the fingerprint was last saved, which corresponds to your most recent sync with that computer that actually found a new dive to download. A sync that connects successfully but finds nothing new doesn't update this.
- **Model ID** — a technical identifier for the exact model, shown only when BlueDive has one on record.
- **Fingerprint** — the raw fingerprint itself, shown as a string of hexadecimal characters. A dash appears here if no fingerprint has been stored yet. You can scroll this value sideways if it is long.

Tap the row again to collapse it.

## Overriding a fingerprint

Below the fingerprint value is an **Override (hex)** field. This lets you replace the stored fingerprint by typing in a new value by hand. It's meant for troubleshooting cases where the automatic bookmark needs to be corrected.

To change a fingerprint:

1. Expand the device row.
2. The current fingerprint is pre-filled in the **Override (hex)** field as hexadecimal characters.
3. Edit the value, or clear it and type a new one. Only hexadecimal characters are valid, and the value must contain a complete, even number of characters. Spaces are ignored.
4. Tap **Save**. The button briefly shows **Saved** to confirm, and the **Updated** time changes to the current time.

If the value can't be read as valid hexadecimal, BlueDive shows an **Invalid hex** warning and nothing is changed. Correct the value and try again.

Setting the fingerprint to a value that no longer matches any dive on the computer will cause the next sync to re-download more dives than usual. Only change this if you understand the effect on your next sync. The field can't be left empty — an empty or invalid value is rejected with an **Invalid hex** warning instead of clearing the fingerprint.

### Finding a fingerprint from a specific dive

If you want to set the sync bookmark to a particular point in time — so the next sync re-downloads only dives newer than that one — you can copy the fingerprint directly from any dive in your logbook:

1. If the dive screen doesn't show a **Samples** tab, turn on **Samples** in **Settings → Dive Profile → Dive Detail Tabs** — the tab is hidden by default (see [Dive Detail — Samples Tab](Dive-Samples-Tab)).
2. Open the dive in your logbook.
3. Tap the **Samples** tab (waveform icon).
4. The **Fingerprint** section shows the hexadecimal value associated with that dive. Tap the copy button at the top-right of the section to copy it.
5. Paste that value into the **Override (hex)** field on the Sync Fingerprints screen and tap **Save**.

The next sync with that computer will download only dives recorded after the one whose fingerprint you set.

## Exporting and importing fingerprints

You can keep a copy of your sync fingerprints in a file, or bring them to a device that doesn't have them (for example a new iPhone, or a Mac with iCloud sync turned off), so its first sync with each dive computer doesn't re-download the computer's whole history.

### Export Fingerprints
In **Settings → Bluetooth Import**, tap **Export Fingerprints**. BlueDive saves every stored fingerprint to a file named **BlueDive_Fingerprints_YYYY-MM-DD.bluedive**, using a save sheet on iPhone and iPad and the standard save panel on Mac. The button is greyed out while no fingerprint is stored. The file lists each dive computer's serial number, name, model information, fingerprint and last-updated date.

### Import Fingerprints
Tap **Import Fingerprints** and choose a fingerprint file — or simply open the file from Files, Finder, Mail or AirDrop, which starts the same import. A **Review Import** screen lists the dive computers in the file:

- **New — will be imported**: computers not stored on this device yet.
- **Already imported — will be skipped**: computers already stored, recognized by their serial number.

Tap the import button at the bottom (for example **Import 2 New Items**) to add the new computers, or **Cancel** to back out; a confirmation then tells you how many fingerprints were imported. An existing fingerprint is never changed or deleted by an import, and the imported values are stored exactly as they are in the file. The new fingerprints are used from the next sync with each computer. A file containing an invalid fingerprint or model ID is rejected as a whole, and nothing is imported.

## Making a device sync everything again

The Sync Fingerprints screen is view-and-edit only; it does not remove devices. To make a dive computer re-download all of its dives from scratch, you have two options: use **Download All Dives** on the known-device row when starting a sync (it re-downloads everything and merges matched dives without creating duplicates — see [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync)), or remove it from your known devices from the **Sync** screen:

1. Open the **Sync** screen (the Bluetooth import scanner).
2. In the **Known Dive Computers** list, swipe left on the device you want to reset, or press and hold it (on a Mac, Control-click or right-click it), and choose **Delete**.
3. Confirm in the **Delete Dive Computer** prompt. It reminds you that the next sync will re-download all dives from that computer.

Removing a device deletes its stored fingerprint, so the next time you sync that computer there's no bookmark to resume from and every dive is downloaded again. Your other paired devices are unaffected.

## Filter unused (phantom) tanks

In the same **Bluetooth Import** settings section, a **Filter unused tanks** toggle addresses a known quirk with several dive computer brands: **Aqualung, Apeks, Oceanic, Sherwood, HW OSTC, Cressi, DeepSix, Crest, Genesis, Scorpena, Deepblu, Oceans, and McLean** report *all* configured gas slots on the computer, even if only one was actually used on a given dive.

- **Disabled** (the default): every gas slot the computer reports is imported as-is.
- **Enabled**: phantom/unused tanks are filtered out, so only gas mixes actually used during the dive are imported.

Leave it off if you genuinely carry configured-but-unused tanks, like a pony bottle or bailout cylinder, that you want reflected in the import.

## Related pages

- [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
- [Supported Dive Computers](Supported-Dive-Computers)
