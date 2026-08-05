# Backing Up Your Data & iCloud Sync

## Backup database
Under **Settings → Data**, the **Backup database** button creates a single compressed archive containing a complete snapshot of your BlueDive database.

This is a full copy of everything the app stores, not a selective export of a few record types. A backup includes:

- Dives, including profiles, tank and gas details, and any dive photos
- Marine life sightings
- Equipment and equipment groups
- Certifications
- Diving insurance policies
- Tank templates
- Dive computer sync fingerprints

Because it captures the entire database, a backup is the best way to preserve your whole logbook or move all of your data to another device at once.

### How to create a backup
1. Open **Settings** and go to the **Data** section.
2. Tap **Backup database**.
3. BlueDive prepares a compressed archive named **BlueDive-Backup-YYYY-MM-DD.zip**, using the date the backup was made.
4. Choose where to save it:
   - On macOS, a **Save Backup** window appears so you can pick a folder and confirm the file name.
   - On iOS and iPadOS, a save sheet appears so you can store the file in Files, iCloud Drive, or another location.

Keep your backup somewhere safe, such as an external drive or a cloud folder. To restore later, you will need access to the archive file you saved.

### If a backup fails
If BlueDive cannot complete the backup, a **Backup Failed** message explains what went wrong. Common reasons include being unable to read the database location, not finding any database files, being unable to copy the files, or being unable to build the archive. If this happens, make sure you have enough free storage space and try again.

## iCloud sync
BlueDive can keep your dive data in sync across all of your Apple devices signed in to the same iCloud account.

- The **iCloud account** row shows your current status with a live check indicator, so you know whether syncing is possible. It reports states such as Signed in, No account, Restricted, or Temporarily unavailable.
- The **iCloud sync** toggle turns cross-device syncing on or off. It is turned **on by default**, so a new install opts in automatically.
- Changes to the iCloud sync toggle take effect after you restart the app; they are not applied instantly.
- If sync is turned on but no iCloud account is available, BlueDive warns you that your data will be stored locally on the device until you sign in, rather than failing silently. Once you sign in, syncing resumes.

## Export Sync Log

The **Export Sync Log** feature produces a plain-text file that captures a snapshot of recent iCloud sync activity. It is available from two places:

- **Settings → iCloud → Export Sync Log** — functional on iPhone and iPad. On Mac the button is visible but does nothing; use the sheet instead.
- The **Export Sync Log** button in the [iCloud Sync Status](iCloud-Sync-Status) sheet, which is opened by tapping the cloud icon in the toolbar (available on all platforms when iCloud sync is enabled)

The log covers the **past 15 minutes** of sync events recorded since the app was last launched and includes:

- App version and build number
- Device model and operating system version (iOS/iPadOS)
- Network connection type at the time of export (Wi-Fi, Cellular, Wi-Fi + Cellular, or None)
- System RAM usage: active + wired + compressed memory in use, free memory, and total physical memory
- System-wide CPU usage percentage and core count (two 100 ms-apart samples)
- CloudKit container identifier
- iCloud account status and an anonymised account identifier
- Low Power Mode status
- A timestamped list of upload, download, and setup events, each showing success or failure, duration, and any error details

Events are only recorded while the app is running; the log is not persisted between launches. If no events occurred in the past 15 minutes, the log says so.

## Show database in Finder (macOS)
On macOS, the **Show database in Finder** button opens the folder that holds your raw database files. This is useful for advanced troubleshooting or for making a manual copy of the files outside the built-in backup.

## Related pages
- [iCloud Sync Status](iCloud-Sync-Status)
- [Resetting Preferences & Erasing Data](Reset-and-Erase-Data)
- [Exporting a Dive](Exporting-a-Dive)
