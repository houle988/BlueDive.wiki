# Backing Up Your Data & iCloud Sync

## Backup database
Under **Settings → Data Management**, the **Backup database** button creates a single compressed archive containing a complete snapshot of your BlueDive database.

This is a full copy of everything the app stores, not a selective export of a few record types. A backup includes:

- Dives, including profiles, tank and gas details, and weather
- Dive photos, with their full-size originals and thumbnails
- Marine life sightings and the species catalogue, including species pictures
- Equipment and equipment groups
- Certifications
- Diving insurance policies
- Tank templates
- Dive computer sync fingerprints

Because it captures the entire database, a backup is the best way to preserve your whole logbook or move all of your data to another device at once.

### How to create a backup
1. Open **Settings** and go to the **Data Management** section.
2. Tap **Backup database**.
3. BlueDive prepares the archive. A progress note below the button shows each step — **Preparing backup…**, **Copying photos… *n* / *total***, then **Compressing backup…** — which can take a while when your logbook has many photos.
4. The archive is named **BlueDive-Backup-YYYY-MM-DD-HHMM.zip**, using the date and time the backup was made, so several backups made on the same day don't overwrite each other.
5. A save sheet appears so you can store the file in Files, iCloud Drive, or another location. **On Mac:** a standard save panel opens instead, and **Saving backup…** is shown while the archive is written to the folder you chose.

Keep BlueDive on the **Data Management** screen until the save sheet or panel appears: closing the screen while the backup is being prepared cancels it. **Backup database**, **Convert photos** and **Erase all data** never run at the same time: while one of them is running, the other two are greyed out.

The backup is a consistent snapshot of your database taken while the app is running, even if iCloud is syncing at the same moment. Inside the archive, a **BlueDive Backup** folder holds the database, the folder containing your photos and pictures, and a small description of the backup (app version, date, operating system and its version, whether iCloud sync was on, and how many records of each kind it contains). The photo folder is named `.default_SUPPORT`; because its name starts with a dot, Finder hides it by default (press Command-Shift-Period in a Finder window to show hidden files). Backups made with BlueDive 1.x have a different layout and no description.

Keep your backup somewhere safe, such as an external drive or a cloud folder. BlueDive has no in-app restore feature for this archive — it's intended as an offline safety copy of your data, not a one-tap restore point.

### If a backup fails
If BlueDive cannot complete the backup, a **Backup Failed** message explains what went wrong. Common reasons include being unable to locate the database, being unable to take a snapshot of it, not having enough free space (the message tells you about how much is needed — a backup temporarily needs roughly twice the size of your data), being unable to copy the files, or being unable to build or save the archive. If this happens, free up some storage space and try again.

## Convert photos
Photos added to dives with versions of BlueDive before 2.0 are stored in an older format. **Settings → Data Management → Convert photos** converts them: each photo gets its own record with a thumbnail and its capture time, and photos taken during a dive then appear on its profile. The images themselves are not changed.

After you confirm in the **Convert photos?** prompt, BlueDive checks every dive and shows its progress next to the button. This can take a while with many photos — keep BlueDive open until it finishes. A **Photos Converted** summary then shows how many photos and dives were converted, and how many dives (if any) still have photos left in the previous format because a photo could not be read or saved. See [Dive Photos](Dive-Photos).

## iCloud sync
BlueDive can keep your dive data in sync across all of your Apple devices signed in to the same iCloud account.

- The **iCloud account** row shows your current status with a live check indicator, so you know whether syncing is possible. It reports states such as Signed in, No account, Restricted, or Temporarily unavailable.
- The **iCloud sync** toggle turns cross-device syncing on or off. It is turned **on by default**, so a new install opts in automatically.
- Changes to the iCloud sync toggle take effect after you restart the app; they are not applied instantly.
- If sync is turned on but no iCloud account is available, BlueDive warns you that your data will be stored locally on the device until you sign in, rather than failing silently. Once you sign in, syncing resumes.
- iCloud sync works the same way on iPhone, iPad and Mac, so a logbook kept on your iPhone also appears in BlueDive on your Mac when both are signed in to the same iCloud account with sync turned on.

### Changes made on your other devices
Dives added, edited or deleted on another device appear on this one shortly after they arrive from iCloud, without restarting the app. This includes edits to an existing dive — its site, date, diver, depth, duration, gas, rating, buddies, tags, marine life, photos and so on — which update the dive list, map, trips, statistics, filters, the Marine Life tab and the home screen widgets. Surface intervals and dive numbers arrive already calculated by the device where the change was made; BlueDive doesn't recalculate them when they come from another device.

## Export Sync Log

The **Export Sync Log** feature produces a plain-text file that captures a snapshot of recent iCloud sync activity. It is available from two places:

- **Settings → iCloud → Export Sync Log** (only shown when iCloud sync is enabled)
- The **Export Sync Log** button in the [iCloud Sync Status](iCloud-Sync-Status) sheet, opened by tapping the cloud icon in the toolbar. This icon is always visible on every platform, regardless of whether sync is enabled — see [iCloud Sync Status](iCloud-Sync-Status).

The log covers the **past 15 minutes** of sync events recorded since the app was last launched and includes:

- The date and time the log was generated
- App version and build number, and whether the app is a test (Debug) or release build
- Device type (iPhone or iPad, not the specific model) and iOS version — this line is left out of logs exported on a Mac
- Network connection type at the time of export (Wi-Fi, Cellular, Wi-Fi + Cellular, None, Other, or Unknown if detection times out)
- System RAM usage: active + wired + compressed memory in use, free memory, and total physical memory
- System-wide CPU usage percentage and core count (two 100 ms-apart samples)
- CloudKit container identifier
- iCloud account status and an anonymized account identifier
- Low Power Mode status
- A timestamped list of upload, download, and setup events, each showing success or failure, duration, and any error details

Events are only recorded while the app is running; the log is not persisted between launches. If no events occurred in the past 15 minutes, the log says so.

## Related pages
- [iCloud Sync Status](iCloud-Sync-Status)
- [Resetting Preferences & Erasing Data](Reset-and-Erase-Data)
- [Exporting a Dive](Exporting-a-Dive)
- [Dive Photos](Dive-Photos)
