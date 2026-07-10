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

## Show database in Finder (macOS)
On macOS, the **Show database in Finder** button opens the folder that holds your raw database files. This is useful for advanced troubleshooting or for making a manual copy of the files outside the built-in backup.

## Related pages
- [Resetting Preferences & Erasing Data](Reset-and-Erase-Data)
- [Exporting a Dive](Exporting-a-Dive)
