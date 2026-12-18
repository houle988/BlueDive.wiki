# Backing Up & Restoring Your Data & iCloud Sync

## Backup database
Under **Settings → Data Management**, the **Backup database** button creates a single compressed archive containing a complete snapshot of your BlueDive database.

This is a full copy of everything the app stores, not a selective export of a few record types. A backup includes:

- Dives, including profiles, tank and gas details, and weather
- Dive photos, with their full-size originals and thumbnails
- Marine life sightings and the species catalogue, including species pictures
- Equipment (with its attachments) and equipment groups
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
5. A sheet appears so you can choose where to store the file in Files, iCloud Drive, or another location; the archive is moved there, so no extra copy is left behind on your device, even if you cancel. **On Mac:** a standard save panel opens instead, and **Saving backup…** is shown while the archive is written to the folder you chose.

Keep BlueDive on the **Data Management** screen until the save sheet or panel appears: closing the screen while the backup is being prepared cancels it. **Backup database**, **Convert photos**, **Repair photos**, **Delete temporary files**, **Erase all data** and **Export Replaced Logbook** never run at the same time: while one of them is running, the others (and **Restore backup**) are greyed out.

The backup is a consistent snapshot of your database taken while the app is running, even if iCloud is syncing at the same moment. Inside the archive, a **BlueDive Backup** folder holds the database, the folder containing your photos and pictures, and a small description of the backup (app version, date, operating system and its version, whether iCloud sync was on, and how many records of each kind it contains). The photo folder is named `.default_SUPPORT`; because its name starts with a dot, Finder hides it by default (press Command-Shift-Period in a Finder window to show hidden files). Backups made with BlueDive 1.x have a different layout and no description.

Keep your backup somewhere safe, such as an external drive or a cloud folder. To bring it back, see [Restore a backup](#restore-a-backup).

### If a backup fails
If BlueDive cannot complete the backup, a **Backup Failed** message explains what went wrong. Common reasons include being unable to locate the database, being unable to take a snapshot of it, not having enough free space (the message tells you about how much is needed — a backup temporarily needs roughly twice the size of your data), being unable to copy the files, or being unable to build or save the archive (for example "Backup failed: could not save the backup file." when the file can't be written where you chose). If this happens, free up some storage space and try again.

## Restore a backup
**Settings → Data Management → Restore backup** replaces the logbook on this device with a backup: every dive, photo, piece of equipment and other record comes back exactly as it was when the backup was made. It is available from **BlueDive 2.3** and works on iPhone, iPad and Mac, with backups made by this version of BlueDive and by earlier ones.

A restore happens in two steps. First, BlueDive checks and prepares the backup while you use the app normally. Then you quit and reopen BlueDive, and it restores the backup when it opens, before your logbook is opened. Your logbook is never changed while you prepare, and nothing is replaced until every check has passed.

### Before you start
- **Unzip the backup first.** Tap the backup in the Files app (on Mac, double-click it in Finder) to unzip it, then choose the **BlueDive Backup** folder (**BlueDiveBackup-…** for a backup made with BlueDive 1.x). If you choose the zip file itself, BlueDive shows **Unzip the Backup First**.
- **Delete BlueDive and its data on your other devices.** A device that keeps its old logbook can send it back to iCloud and mix it with the restored one. Turning iCloud sync off on that device is not enough: turning it back on later would merge the old logbook. Tap **How to delete it on your other devices** for the steps:
  - **iPhone and iPad:** touch and hold BlueDive on the Home Screen, tap **Remove App**, then **Delete App**, and confirm. This deletes its data. **Remove from Home Screen** keeps the app and its data, and so does offloading it (**Offload App**): don't use either.
  - **Mac:** moving BlueDive to the Trash does **not** delete its data. Quit BlueDive, then run the two commands shown in the sheet in Terminal (**Copy Commands** copies them). The first quits BlueDive if it is still running; the second deletes its database folder. The first time, macOS asks whether Terminal may access data from other apps: click **Allow**. Without Terminal, choose **Go → Go to Folder…** in Finder, enter `~/Library/Group Containers/group.app.bluedive.universal/Library`, move its **Application Support** folder to the Trash, then empty the Trash. Do this in every user account on that Mac that is signed in to the same Apple Account.
  - Nothing needs to be deleted on the device where you restore: the restore replaces its logbook.
- **With iCloud sync on, delete BlueDive's data from iCloud** before reopening BlueDive. BlueDive never deletes it for you; it only checks that iCloud is empty.
  - **iPhone or iPad:** Settings → your name → iCloud → Storage (or Manage Account Storage) → BlueDive → Delete Data from iCloud.
  - **Mac:** System Settings → your name → iCloud → Manage → BlueDive → Delete from iCloud → Remove from iCloud.

  With iCloud sync off, BlueDive reminds you that any BlueDive data still in iCloud would be merged with the restored logbook if you turn sync on later, so delete it from iCloud first.

### How to restore a backup
1. Open **Settings → Data Management** and tap **Restore backup**.
2. Choose the unzipped **BlueDive Backup** folder (**BlueDiveBackup-…** for a backup made with BlueDive 1.x).
3. BlueDive reads and checks the backup (**Reading the backup…**, then **Checking the backup…**). It copies the backup and makes sure it opens with this version of BlueDive, which can take a while with many photos. A progress line shows the step: the files copied so far (for example "Copying the backup: 120 of 450 files"); when a file takes longer than 10 seconds, that BlueDive is waiting for iCloud Drive or another storage service to provide it, with the time waited; then the database check, with the time spent. The **Backup** section then shows its date, the BlueDive version that made it, and how many dives and photos it holds, and its size. Backups made with earlier versions don't record their date and version.
4. Under **Before You Start**, turn on **BlueDive and its data are deleted from my other devices.** and, with iCloud sync on, **I will delete BlueDive's data from iCloud before opening BlueDive again.**
5. Tap **Prepare Restore**. BlueDive shows **Copying the backup…** (the sheet can't be closed meanwhile); when **The restore is ready.** appears, the sheet lists what to do next.
6. Close BlueDive: on iPhone, swipe it away in the app switcher; on iPad, swipe it away in Exposé (swipe up from the bottom edge and hold), or, if BlueDive is open in a window, tap the window controls, then **Close Window**; on Mac, click **Quit BlueDive** in the sheet (or choose BlueDive → Quit BlueDive).
7. With iCloud sync on, delete BlueDive's data from iCloud now (see above).
8. Open BlueDive again. It opens on the **Restore Backup** screen instead of your logbook, with the backup's details and a reminder of the steps above. Tap **Restore Now**.
9. BlueDive shows **Preparing the backup…**, **Checking iCloud…** (with iCloud sync on) and **Replacing the logbook…**. Keep BlueDive open until the restore is complete; on iPhone and iPad, the logbook is only replaced while BlueDive is on screen.
10. When **The backup is restored.** appears, tap **Continue**. BlueDive opens with the restored logbook.

Changes made in BlueDive between preparing the restore and reopening it are not kept.

With iCloud sync on, BlueDive then uploads the restored logbook to iCloud. Keep it open until the upload is complete (watch the cloud icon, see [iCloud Sync Status](iCloud-Sync-Status)), then install BlueDive again on your other devices: they download the restored logbook. Don't reinstall them before the upload has finished.

### Cancelling a restore
- **Before reopening BlueDive:** the **Restore backup** card in Data Management shows **A restore is ready: it runs the next time BlueDive opens.** Tap **Cancel Prepared Restore** to delete the prepared backup. Your logbook stays as it is.
- **On the Restore Backup screen:** tap **Cancel Restore**, then confirm in **Cancel the restore?**. BlueDive opens with the logbook this device had, and the prepared backup is deleted. This also works after a restore was interrupted or failed: the logbook is put back as it was.

Preparing a new restore replaces one prepared earlier.

### The replaced logbook
BlueDive keeps the logbook a restore replaced on this device until the next restore, in case you need it. The **Restore backup** card shows its size: **The logbook a restore replaced is kept on this device (*size*).**
- **Export Replaced Logbook** saves it as an ordinary backup named **BlueDive-Replaced-Logbook-YYYY-MM-DD-HHMM.zip**, with the same save sheet (save panel on Mac) as **Backup database**. You can restore it later like any other backup.
- **Delete Replaced Logbook** deletes it to free its space, after you confirm in **Delete the replaced logbook?**. This cannot be undone and doesn't affect your current logbook.

While a restore is prepared, the size and both buttons are hidden: the restore may still need the replaced logbook. They come back once the restore has run or has been cancelled.

**Delete temporary files** and **Erase all data** also delete it (see below and [Resetting Preferences & Erasing Data](Reset-and-Erase-Data)).

### If a restore can't be done
BlueDive refuses a backup before you delete anything on your other devices or in iCloud, and your logbook is not changed:
- **This folder is not a BlueDive backup.** — unzip the backup first, then choose the **BlueDive Backup** folder.
- **This backup was made with a newer version of BlueDive.** — update BlueDive, then try again.
- **The backup could not be read.** — the backup is damaged or can't be opened, or its manifest (the file describing the backup) can't be read.
- **Some of the backup's photos and files could not be read.** — if the backup is in iCloud Drive, make sure it is fully downloaded (in Files or Finder), then try again. BlueDive downloads the files it needs while it copies them, so you need to be online. This message also appears when a file is not delivered in time by iCloud Drive or another storage service (about 2 minutes, plus more for a large file), so the check never waits forever.
- **Not enough free space to restore this backup.** — the message says about how much is needed (around three times the size of the backup).
- **The backup could not be copied.** — shown after you tap **Prepare Restore** if the backup can't be made ready; try again.

While the backup is read and checked, and when it is refused for one of these reasons (except a folder that is not a backup or a newer version), the sheet has a **Details** section. Open it to see a report of the check: the BlueDive and system versions, where the backup is (in iCloud Drive or not) and its file counts, the current step and the time each step took, and the restore log lines since the sheet opened. **Copy Details** copies it so you can send it to the developer if the restore does not finish. The report contains no dive data and is in English, whatever the app's language.

On the Restore Backup screen, a step can also stop:
- **BlueDive's data is still in iCloud.** — delete it (see above), wait a moment, then tap **Try Again**.
- **iCloud could not be reached.** — check that you are signed in to iCloud and connected to the internet, then tap **Try Again**.
- **iCloud sync is on in BlueDive, but no iCloud account is signed in on this device.** — sign in to iCloud and tap **Try Again**, or cancel the restore, turn iCloud sync off in BlueDive's **Settings → iCloud**, and prepare the restore again.
- **The backup could not be read.** — the prepared copy can no longer be opened; tap **Cancel Restore**, then prepare the restore again.
- **The logbook could not be replaced.** — tap **Try Again**, or cancel the restore to put back the logbook this device had.
- **The restore could not be cancelled.** — tap **Try Again**: it retries the cancel, not the restore.

If BlueDive is closed or the device restarts during a restore, it reopens on the Restore Backup screen, where you can try again or cancel.

## Convert photos
Photos added to dives with versions of BlueDive before 2.0 are stored in an older format. **Settings → Data Management → Convert photos** converts them: each photo gets its own record with a thumbnail and its capture time, and photos taken during a dive then appear on its profile. The images themselves are not changed.

After you confirm in the **Convert photos?** prompt, BlueDive checks every dive and shows its progress next to the button. This can take a while with many photos — keep BlueDive open until it finishes. A **Photos Converted** summary then shows how many photos and dives were converted, and how many dives (if any) still have photos left in the previous format because a photo could not be read or saved. See [Dive Photos](Dive-Photos).

## Repair photos
In some cases, a photo added just after editing a dive could lose its link to that dive: the photo was still saved, but no dive showed it, and importing it again reported it as already in BlueDive. **Settings → Data Management → Repair photos** puts such photos back on their dive. It runs only when you tap it.

A photo is put back when exactly one dive in your logbook is the one it belongs to and that dive doesn't already show the same image. Its original, thumbnail and species tags are kept, and the dive list's photo badges are updated. When it's done, a message shows the result: **No Photos to Repair** ("Every photo is on its dive.") or how many photos were put back on their dive.

Some photos can't be put back: their dive isn't in this logbook, several dives share its identifier, or the dive already shows the same photo. The message then lists how many, and you can choose **Delete Photos…** or **Keep**. Before anything is deleted, a **Delete photos?** prompt asks you to confirm. If you use iCloud sync, first make sure all your devices are up to date: a photo whose dive hasn't arrived yet from another device would otherwise be deleted on every device. Deleting them also removes their species tags, and it can't be undone. Each photo is checked again just before it is deleted: one whose dive has arrived in the meantime is put back on it instead, and photos of dives that share an identifier are never deleted.

## Delete temporary files
BlueDive keeps a few temporary files on your device: the copies it makes to preview photos in Quick Look, to share or save photos, and to build backups. **Settings → Data Management → Delete temporary files** shows how much space they use (in KB, MB or GB) and deletes them when you tap it. It also deletes [the logbook a restore replaced](#the-replaced-logbook), if there is one: BlueDive then asks you to confirm first, since it cannot be recovered. Your current dives and photos are not affected: a photo you open again in Quick Look simply gets a new copy. The button is greyed out while a backup, a photo conversion, a photo repair or an erase is running.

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
