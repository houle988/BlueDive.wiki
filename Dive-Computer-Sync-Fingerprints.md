# Dive Computer Sync & Fingerprints

A diagnostic screen for reviewing the sync state of every dive computer you've synced with BlueDive. It lets you inspect the "fingerprint" BlueDive stores for each device and, if needed, correct that fingerprint by hand, change the model BlueDive uses for the computer, or mark it as a backup dive computer.

To open it, go to **Settings → Bluetooth Import** and tap **Sync Fingerprints**. The same card also has **Export Fingerprints** and **Import Fingerprints**, described [below](#exporting-and-importing-fingerprints). The screen opens as a panel over Settings; tap **Close** in the top corner to return.

This is an advanced tool intended for troubleshooting. Everyday syncing does not require you to visit this screen at all — fingerprints are created and updated automatically.

## What a fingerprint is

Each time you sync a dive computer and it actually has at least one new dive to send, BlueDive stores a "fingerprint" — a bookmark of the newest dive already downloaded — so future syncs only fetch dives that are new. A fingerprint is saved automatically after the first successful sync with a device, and refreshed after every later sync that downloads something new; a sync that finds nothing new doesn't touch it. There is nothing to configure to start using them.

Fingerprints are kept per device and are tied to the computer's serial number, so each dive computer you've synced has its own independent bookmark. With iCloud sync turned on, they sync between your devices and come back after you reinstall the app. With iCloud sync off, they are stored only on this device and are deleted with the app, so keep an exported copy. Fingerprints can also be saved to a file and imported on another device (see below).

## What you'll see

At the top of the screen is a summary showing how many devices are registered: **No devices registered**, **1 device registered**, or the total count.

If you've never completed a sync, the screen shows an empty state explaining that fingerprints are saved automatically after the first successful sync.

Once you have synced at least one device, each registered computer appears as a row showing:

- The device name, or **Unknown Device** if BlueDive couldn't identify it.
- The device's serial number, or **No serial** if none is available. This screen shows it in the form BlueDive stores and compares it (8 hexadecimal characters for a computer downloaded over Bluetooth), which can differ from the decimal number your computer shows; **Edit Dive Computer** and the Sync screen show it the way the computer does (see [Serial numbers](Supported-Dive-Computers#serial-numbers)).
- The device family (for example, the general model group the computer belongs to), when BlueDive has recorded it.

Tap a row to open the **Edit Dive Computer** sheet for that computer.

## Editing a dive computer

The **Edit Dive Computer** sheet opens from this screen, or from the **Sync** screen by swiping right on a computer under **Known Dive Computers** (or choosing **Edit** in its context menu). It lets you correct how BlueDive knows a computer without deleting it and downloading all its dives again. It shows:

- **Dive Computer** — the computer's name, **Serial** (shown the way the computer shows it) and **Last Synced** (the date and time of the most recent sync that found a new dive to download, or, for a backup dive computer, of its last sync). The name can't be typed: it follows the model.
- **Model** — the model BlueDive uses to communicate with the computer. Tap it to choose another one from the searchable list of supported models; change it only if the detected model is wrong. When the model's family is known, a **Device Family** row below it shows it. Dives you download from this computer from then on are named after the model you choose: this is how to tell BlueDive you own a Shearwater **Tern TX** or a Scubapro **G2 Console**, which can't be told apart from the Tern and the G2 over Bluetooth (see [Models that share a model number](Supported-Dive-Computers#models-that-share-a-model-number)).
- **Backup Dive Computer** — marks the computer as a backup, whose dives are never downloaded: a sync only sets its clock. See [Backup dive computers](Importing-Dives-Bluetooth-Sync#backup-dive-computers). A computer that reports no serial number can't be marked as a backup.
- **Advanced** — tap it to show the sync fingerprint (see below).

**Save** becomes available once you change something; tap it to apply the changes, or close the sheet to discard them. Saving updates every record BlueDive keeps for that serial number (including copies created by iCloud; for a computer with no real serial number, only the one you edited), and never changes **Last Synced**. If the changes can't be saved, a **Changes Not Saved** alert appears and the sheet stays open so you can try again.

## Overriding a fingerprint

Under **Advanced**, the **Fingerprint (hex)** field shows the stored fingerprint as hexadecimal characters. You can replace it by hand — it's meant for troubleshooting cases where the automatic bookmark needs to be corrected.

To change a fingerprint:

1. Open **Edit Dive Computer** for the computer and tap **Advanced**.
2. Edit the value, or clear it with the clear button and type a new one. Only hexadecimal characters (0–9, a–f or A–F) are valid, two per byte. Spaces, tabs and line breaks are ignored, so a pasted value can be split over several lines.
3. Tap **Save**.

While the value isn't valid hexadecimal, an orange warning explains the expected format, **Save** is unavailable, and **Advanced** can't be collapsed. When the new fingerprint has a different length from the stored one, a warning reminds you that if the dive computer rejects it, the next sync re-downloads all dives.

Setting the fingerprint to a value that no longer matches any dive on the computer will cause the next sync to re-download more dives than usual. Only change this if you understand the effect on your next sync.

To clear the fingerprint, empty the field and tap **Save**. A **Clear Fingerprint?** prompt asks you to confirm: without a fingerprint, the next sync re-downloads all dives from that computer and merges the ones already in your logbook.

### Finding a fingerprint from a specific dive

If you want to set the sync bookmark to a particular point in time — so the next sync re-downloads only dives newer than that one — you can copy the fingerprint directly from any dive in your logbook:

1. If the dive screen doesn't show a **Samples** tab, turn on **Samples** in **Settings → Dive Profile → Dive Detail Tabs** — the tab is hidden by default (see [Dive Detail — Samples Tab](Dive-Samples-Tab)).
2. Open the dive in your logbook.
3. Tap the **Samples** tab (waveform icon).
4. The **Fingerprint** section shows the hexadecimal value associated with that dive. Tap the copy button at the top-right of the section to copy it.
5. Open **Edit Dive Computer** for that computer, tap **Advanced**, paste the value into the **Fingerprint (hex)** field and tap **Save**.

The next sync with that computer will download only dives recorded after the one whose fingerprint you set.

## Exporting and importing fingerprints

You can keep a copy of your sync fingerprints in a file, or bring them to a device that doesn't have them (for example a new iPhone, or a Mac with iCloud sync turned off), so its first sync with each dive computer doesn't re-download the computer's whole history.

### Export Fingerprints
In **Settings → Bluetooth Import**, tap **Export Fingerprints**. BlueDive saves every stored fingerprint to a file named **BlueDive_Fingerprints_YYYY-MM-DD.bluedive**, using a save sheet on iPhone and iPad and the standard save panel on Mac. The button is greyed out while no fingerprint is stored. The file lists each dive computer's serial number, name, model information, fingerprint and last-updated date, and whether it is a [backup dive computer](Importing-Dives-Bluetooth-Sync#backup-dive-computers). A computer imported from a file made by an earlier version is a main computer.

### Import Fingerprints
Tap **Import Fingerprints** and choose a fingerprint file — or simply open the file from Files, Finder, Mail or AirDrop, which starts the same import. A **Review Import** screen lists the dive computers in the file:

- **New — will be imported**: computers not stored on this device yet.
- **Already imported — will be skipped**: computers already stored, recognized by their serial number.

Tap the import button at the bottom (for example **Import 2 New Items**) to add the new computers, or **Cancel** to back out; a confirmation then tells you how many fingerprints were imported. An existing fingerprint is never changed or deleted by an import, and the imported values are stored exactly as they are in the file. The new fingerprints are used from the next sync with each computer. A file containing an invalid fingerprint or model ID is rejected as a whole, and nothing is imported.

## Making a device sync everything again

The Sync Fingerprints screen does not remove devices. To make a dive computer re-download all of its dives from scratch, you have three options: clear its fingerprint in **Edit Dive Computer** (see [above](#overriding-a-fingerprint)), use **Download All Dives** on the known-device row when starting a sync (it re-downloads everything and merges matched dives without creating duplicates — see [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync)), or remove it from your known devices from the **Sync** screen (for a [backup dive computer](Importing-Dives-Bluetooth-Sync#backup-dive-computers), clearing the fingerprint or Download All Dives downloads nothing: first turn off **Backup Dive Computer**):

1. Open the **Sync** screen (the Bluetooth import scanner).
2. In the **Known Dive Computers** list, swipe left on the device you want to reset, or press and hold it (on a Mac, Control-click or right-click it), and choose **Delete**.
3. Confirm in the **Delete Dive Computer** prompt. It reminds you that the next sync will re-download all dives from that computer.

Removing a device deletes its stored fingerprint, so the next time you sync that computer there's no bookmark to resume from and every dive is downloaded again. Your other paired devices are unaffected.

## Filter unused (phantom) tanks

In the same **Bluetooth Import** settings section, a **Filter unused tanks** toggle addresses a known quirk with several dive computer brands: **Aqualung, Oceanic, Sherwood, HW OSTC, Cressi, DeepSix, Deepblu, Oceans, and McLean** (as the setting's caption lists them; the Apeks DSX and the Crest CR-4, Genesis Centauri and Scorpena Alpha, which share the Aqualung i330R's and the Deep Six Excursion's protocols, are filtered too) report *all* configured gas slots on the computer, even if only one was actually used on a given dive. Since BlueDive 2.4, the setting no longer applies to the Halcyon Symbios, which now reports only the gases enabled on it.

- **Disabled** (the default): every gas slot the computer reports is imported as-is.
- **Enabled**: phantom/unused tanks are filtered out, so only gas mixes actually used during the dive are imported.

Leave it off if you genuinely carry configured-but-unused tanks, like a pony bottle or bailout cylinder, that you want reflected in the import.

Changing this setting between two downloads of the same dives (with [Download All Dives](Importing-Dives-Bluetooth-Sync#download-all-dives)) keeps each gas's tank details — volume, working pressure, material and format — with that gas, on computers without transmitters such as the Aqualung i300C. A gas the filter adds back comes as a new tank without details, and a gas it drops loses its tank.

## Related pages

- [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
- [Supported Dive Computers](Supported-Dive-Computers)
