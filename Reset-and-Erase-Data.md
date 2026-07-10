# Resetting Preferences & Erasing Data

Two distinct, separately-confirmed actions live at the bottom of Settings. One only affects your app settings and is easy to redo, the other permanently removes your data and cannot be undone.

## Reset preferences

**Reset preferences** returns most of your app settings to their default values. It does **not** touch any of your records: your dives, marine sightings, gear, certifications, insurance, tank templates, gear groups, and dive computer sync fingerprints are all left untouched.

Choosing **Reset preferences** shows a confirmation before anything changes:

> **Reset preferences?**
> All preferences will return to their default values.

### What gets reset

- Units of measure (depth, tank pressure, temperature, tank volume, and weight) return to their defaults: meters, bar, Celsius, liters, and kilograms.
- Appearance returns to **System**.
- Language returns to **System**.
- The "Filter unused tanks" Bluetooth import option is turned off.
- Chart line visibility returns to its default set of lines.
- Any active diver filter is cleared, so all divers are shown again.

### What is not affected

Resetting preferences does **not** change your notification settings. The main Notifications toggle and the individual reminders for equipment maintenance, certification expiration, and milestones keep their current values. If you want to change those, adjust them directly in the Notifications section of Settings.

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

Erasing also clears all scheduled and delivered notifications, removes the app icon badge, clears any active diver filter, resets milestone tracking, and zeroes out the statistics shown in the home screen widgets.

BlueDive is explicit about the consequences before you confirm:

> **Erase all local and remote data?**
> This will permanently delete all your data from this device and iCloud. This action cannot be undone. The app will close after 30 seconds.

### What happens during the erase

1. After you confirm, BlueDive shows "Erasing all data…" while it removes your records.
2. Once the data is deleted, a completion message appears with a 30-second countdown ("App will close in Ns"). If any part of the erase did not fully succeed, the message includes how many errors occurred.
3. The 30-second wait gives iCloud time to finish removing the deletions from your account across your devices.
4. When the countdown reaches zero, the app closes automatically.

**There is no undo for this action.** If you want a safety net beforehand, take a [database backup](Data-Backup-iCloud-Sync) first.

## Related pages

- [Backing Up Your Data & iCloud Sync](Data-Backup-iCloud-Sync)
