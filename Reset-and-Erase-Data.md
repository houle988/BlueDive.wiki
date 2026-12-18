# Resetting Preferences & Erasing Data

Two distinct, separately-confirmed actions live under **Settings → Data Management**. One only affects your app settings and is easy to redo, the other permanently removes your data and cannot be undone.

## Reset preferences

**Reset preferences** returns most of your app settings to their default values. It does **not** touch any of your records: your dives, photos, marine sightings, species catalogue, gear, certifications, insurance, tank templates, gear groups, and dive computer sync fingerprints are all left untouched.

Choosing **Reset preferences** shows a confirmation before anything changes:

> **Reset preferences?**
> All preferences will return to their default values.

### What gets reset

- Units of measure (depth, tank pressure, temperature, tank volume, and weight) return to their defaults: metres, bar, Celsius, litres, and kilograms.
- Appearance returns to **System**.
- Language returns to **System**.
- "Wide species photos" (Settings → Appearance & Language) is turned back on.
- "Group by Category" (Settings → Appearance & Language) returns to **Last Used**, and the last choice you made in the Marine Life tab is forgotten, so the tab starts ungrouped until you turn grouping on again.
- The "Filter unused tanks" Bluetooth import option is turned off.
- Chart line visibility returns to its default set of lines.
- "Hide early-cleared decompression stops" (Settings → Dive Profile) is turned off.
- "Show photos on the profile" (Settings → Dive Profile) is turned back on.
- "Search dive notes" and "Format notes as Markdown" (Settings → Dive Profile) are turned off.
- The dive detail tabs (Settings → Dive Profile → Dive Detail Tabs) return to their default order, every tab is shown again and the Samples tab is turned off.
- The main tabs (Settings → Appearance & Language → Main Tabs) return to their default order and every tab is shown again.
- "Include GPS coordinates when copying a site" (Settings → Dive Profile) and "Replace existing weather" (Settings → Online Services) return to **Last Used**, and the last positions you gave those switches are forgotten, so both switches start off until you turn them on again.
- "Use the template's gas mix" (Settings → Dive Profile) returns to **Last Used**, and the last choice you made in Edit Gas is forgotten, so the template's mix starts off until you choose it again. The **O₂ tolerance** and **He tolerance** return to ±2 and ±5 points.
- "Show profile preview in dive list" (Settings → Dive Profile, Mac and iPad) is turned back on.
- "Fetch weather online" and "Look up species on iNaturalist" (Settings → Online Services) are turned off, so nothing is sent to Open-Meteo or iNaturalist until you turn them on again. "Common names language" returns to **App language**, and "Use iNaturalist common names" and "Use another Creative Commons photo" are turned back on.
- "Auto-update dive numbers" (Settings → Dive Sequence) is turned off.
- The trip settings (Settings → Dive Sequence → Trips) return to their defaults: 3 maximum days between dives, "New trip when the country changes" off, and 1 minimum dive per trip.
- "Maximum surface interval" (Settings → Dive Sequence → Statistics) returns to 0 (no limit).
- "Continue numbering from my logbook" (Settings → File Import) returns to **Last Used**, and the choice you made for your last import is forgotten, so the Continue Numbering switch starts on again.
- The dive list's sort order returns to Date, newest first (see [Filtering Dives](Filtering-Dives)).
- Any active diver filter is cleared, so all divers are shown again.

### What is not affected

Resetting preferences does **not** change your notification settings. The main Notifications toggle and the individual reminders for equipment maintenance, certification expiration, insurance expiration, and milestones keep their current values. If you want to change those, adjust them directly in the Notifications section of Settings.

Your data, your iCloud sync preference and the **BLE Diagnostic Logging** switch (Settings → Bluetooth Import) are also left exactly as they were.

## Erase all data

**Erase all data** permanently deletes *everything* you have stored, both on this device and in iCloud. This includes:

- Dives, including their photos
- Marine sightings
- The species catalogue, including species pictures
- Gear (equipment), including its attachments
- Certifications
- Diving insurance records
- Tank templates
- Gear groups
- Dive computer sync fingerprints — so the **Known Dive Computers** list on the Bluetooth sync screen is emptied too, and the next sync with each computer downloads its whole history

Erasing also cancels every pending (scheduled) notification, removes the app icon badge, clears any active diver filter, resets milestone tracking, and zeroes out the statistics shown in the home screen widgets. Photo files left behind on this device are deleted as well, including the temporary copies made to open photos in Quick Look. A restore prepared but not yet run, and the logbook a previous restore replaced, are deleted too (see [Restore a backup](Data-Backup-iCloud-Sync#restore-a-backup)). Notifications already delivered to your lock screen or Notification Centre are not removed by this — clear those the usual way for your device.

BlueDive is explicit about the consequences before you confirm:

> **Erase all local and remote data?**
> This will permanently delete all your data from this device and iCloud. This action cannot be undone. Wait for the iCloud sync to finish uploading before closing the app.

### What happens during the erase

1. After you confirm with **Erase All Data**, BlueDive shows "Erasing all data…" while it removes your records. The erase keeps running even if you leave the Data Management screen, and **Backup database**, **Restore backup**, **Export Replaced Logbook**, **Convert photos**, **Repair photos** and **Delete temporary files** are greyed out until it's done.
2. Once the data is deleted, a completion message appears below the button. It asks you to watch the cloud icon on the main screen and wait for iCloud to finish uploading your deletions before closing the app. If any part of the erase did not fully succeed, the message also says how many errors occurred.
3. Once the cloud icon confirms the sync is complete, close the app yourself.

**There is no undo for this action.** If you want a safety net beforehand, take a [database backup](Data-Backup-iCloud-Sync) first.

## Related pages

- [Backing Up & Restoring Your Data & iCloud Sync](Data-Backup-iCloud-Sync)
