# Resetting Preferences & Erasing Data

Two distinct, separately-confirmed actions live under **Settings → Data Management**. One only affects your app settings and is easy to redo, the other permanently removes your data and cannot be undone.

## Reset preferences

**Reset preferences** returns most of your app settings to their default values. It does **not** touch any of your records: your dives, marine sightings, gear, certifications, insurance, tank templates, gear groups, and dive computer sync fingerprints are all left untouched.

Choosing **Reset preferences** shows a confirmation before anything changes:

> **Reset preferences?**
> All preferences will return to their default values.

### What gets reset

- Units of measure (depth, tank pressure, temperature, tank volume, and weight) return to their defaults: metres, bar, Celsius, litres, and kilograms.
- Appearance returns to **System**.
- Language returns to **System**.
- The "Filter unused tanks" Bluetooth import option is turned off.
- Chart line visibility returns to its default set of lines.
- "Hide early-cleared decompression stops" (Settings → Dive Profile) is turned off.
- "Auto-update dive numbers" (Settings → Dive Sequence) is turned off.
- The dive list's sort order returns to Date, newest first (see [Filtering Dives](Filtering-Dives)).
- Any active diver filter is cleared, so all divers are shown again.

### What is not affected

Resetting preferences does **not** change your notification settings. The main Notifications toggle and the individual reminders for equipment maintenance, certification expiration, insurance expiration, and milestones keep their current values. If you want to change those, adjust them directly in the Notifications section of Settings.

Your data and your iCloud sync preference are also left exactly as they were.

## Erase all data

**Erase all data** permanently deletes *everything* you have stored, both on this device and in iCloud. This includes:

- Dives
- Marine sightings
- Gear (equipment)
- Certifications
- Diving insurance records
- Tank templates
- Gear groups
- Dive computer sync fingerprints

Erasing also cancels every pending (scheduled) notification, removes the app icon badge, clears any active diver filter, resets milestone tracking, and zeroes out the statistics shown in the home screen widgets. Notifications already delivered to your lock screen or Notification Center are not removed by this — clear those the normal iOS way.

BlueDive is explicit about the consequences before you confirm:

> **Erase all local and remote data?**
> This will permanently delete all your data from this device and iCloud. This action cannot be undone. Wait for the iCloud sync to finish uploading before closing the app.

### What happens during the erase

1. After you confirm, BlueDive shows "Erasing all data…" while it removes your records.
2. Once the data is deleted, a completion message appears. If any part of the erase did not fully succeed, the message includes how many errors occurred.
3. A message guides you to watch the cloud icon on the main screen and wait for iCloud to finish uploading your deletions across your devices.
4. Once the cloud icon confirms sync is complete, close the app yourself. The app no longer closes automatically.

**There is no undo for this action.** If you want a safety net beforehand, take a [database backup](Data-Backup-iCloud-Sync) first.

## Related pages

- [Backing Up Your Data & iCloud Sync](Data-Backup-iCloud-Sync)
