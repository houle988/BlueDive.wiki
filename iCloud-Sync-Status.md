# iCloud Sync Status

A cloud icon is always visible at the top-left of the Main Screen, next to the Settings button. It gives you an at-a-glance view of the current iCloud sync state and opens a detailed status sheet when tapped.

## The Cloud Icon

The icon changes appearance to reflect what iCloud is doing:

| Icon | Colour | Meaning |
|------|--------|---------|
| Slashed cloud | Grey | iCloud sync is turned off in Settings |
| Spinner | — | An upload or download is currently in progress |
| Exclamation-mark cloud | Orange | A sync error has occurred |
| Check-mark cloud | Cyan | The last sync completed successfully less than 5 minutes ago |
| Plain cloud | Grey | Sync is enabled but no recent activity to report |

## The iCloud Sync Status Sheet

Tapping the cloud icon opens the **iCloud Sync Status** sheet. It contains three main sections.

> **Note for Mac users:** the **Export Sync Log** button in **Settings → iCloud** is visible on Mac but does not export anything there. Use the **Export Sync Log** button inside this sheet instead — it works on all platforms.

### Sync State Cards

Three cards show the state of each sync operation type:

- **Upload** — tracks data being sent from this device to iCloud
- **Download** — tracks data being received from iCloud to this device
- **Setup** — tracks the initial CloudKit container setup that happens at app launch; only shown when setup is in progress or has failed

Each card displays an icon and a subtitle:

- A spinner and **Syncing…** when the operation is active
- A green icon and a relative time (for example, **Synced 2 minutes ago**) after a successful sync
- An orange icon and an error message when the operation failed
- A grey icon and **Not yet synced** when no sync has occurred since the app was launched

### iCloud Account

The account row shows the status of the iCloud account on this device. While the status is being fetched, a spinner is shown in place of the status icon.

| Status | Meaning |
|--------|---------|
| Signed in | An iCloud account is available and sync can proceed |
| No account | No iCloud account is signed in on this device |
| Restricted | An administrator or parental control policy is preventing iCloud use |
| Temporarily unavailable | iCloud is momentarily unreachable |

If no iCloud account is available, a message suggests signing in through the device's system settings.

### Low Power Mode

When Low Power Mode is active on the device, a yellow warning card appears in the sheet below the sync state cards. It disappears automatically as soon as Low Power Mode is turned off — no need to close and reopen the sheet.

### Export Sync Log

The **Export Sync Log** button at the bottom of the sheet produces a plain-text diagnostic file. Tap it, wait briefly for the app to gather network and system data, then save the file using the standard file-export dialog (Save panel on Mac, Files picker on iPhone/iPad).

The log includes:

- App version and build number
- Device model and iOS version (on iPhone and iPad)
- Network type at the moment of export (Wi-Fi, Cellular, Wi-Fi + Cellular, None, or Unknown)
- RAM: active + wired + compressed memory in use; free memory; total physical memory
- CPU: system-wide usage percentage (sampled over 100 ms) and core count
- CloudKit container identifier
- iCloud account status and an anonymised account record name
- Low Power Mode status
- A timestamped list of upload, download, and setup events from the past 15 minutes, with duration and any error details

Events are recorded only while the app is running and are not persisted between launches. If no sync events occurred in the past 15 minutes the log says so.

The same export is also available from **Settings → iCloud → Export Sync Log** on iPhone and iPad.

## Related pages
- [The Main Screen](The-Main-Screen)
- [Backing Up Your Data & iCloud Sync](Data-Backup-iCloud-Sync)
- [Settings Overview](Settings-Overview)
