# Settings Overview

The **Settings** screen is where BlueDive's app-wide preferences live, separate from per-dive or per-gear data. Open it from the app to change how information is displayed, manage reminders, back up your data, and control iCloud sync. Close the screen at any time using the **Close** button.

Settings is organised into dedicated pages — **Appearance**, **Units of Measure**, **Bluetooth Import**, **Notifications**, **Dive Sequence**, **Dive Profile**, **iCloud**, and **Data Management** — each with a card-based layout. Tap a page to open it, and use the back button to return.

## Sections

### Appearance
Control how BlueDive looks and which language it uses.
- **Theme** — choose **System** to follow your device's appearance, or override with **Light** or **Dark**.
- **Language** — choose **System** to follow your device's language, or override with **English**, **Français**, **Deutsch**, or **Nederlands**.

Switching either setting to or from **System** closes the Settings screen so the new choice can be applied. See [Appearance & Language](Appearance-and-Language) for details.

### Units of Measure
Choose the units used to display your dive data throughout the app. Changing a unit only affects how values are shown; your underlying data is never altered.
- **Depth** — metres or feet
- **Tank pressure** — bar, psi, or Pa
- **Temperature** — Celsius, Fahrenheit, or Kelvin
- **Tank volume** — litres or cubic feet
- **Weight** — kilograms or pounds

See [Units & Preferences](Units-and-Preferences) for more.

### Bluetooth Import
Fine-tune how dives imported from a dive computer are handled.
- **Filter unused tanks** — some dive computers report every configured gas slot even when only one was used during the dive. When enabled, these phantom tanks are filtered out. Turn it off if you carry configured-but-unused tanks such as a pony bottle or bailout.
- **Sync Fingerprints** — view and edit the sync fingerprints your dive computers use to track which dives have already been imported.
- **BLE Diagnostic Logging** — off by default. Turn it on before connecting to a dive computer and BlueDive records everything it exchanges with the device, so a failed or misbehaving sync can be troubleshooted. Afterwards, **Save Diagnostic Log** (also offered on the sync error screen) shares the file the same way you save an XML export, and **Clear Diagnostic Logs** removes saved logs; only the five most recent are kept automatically. It turns itself off 24 hours after you enable it and has no effect while off — leave it off for normal use. See [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync).

See [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints) for more.

### Notifications
Turn reminders on or off. When **Notifications** is enabled, additional options appear:
- **Equipment maintenance** — reminders when gear is due for servicing (on by default).
- **Certification expiration** — reminders when a certification is approaching its renewal date (on by default).
- **Insurance expiration** — reminders before a dive insurance policy expires (on by default). Tap the reminder to jump straight to renewing the policy.
- **Milestones reached** — celebratory notifications when you hit a diving achievement (off by default; counts dives for all divers combined, so it isn't recommended when several divers share the app).

Reminders are updated automatically whenever your data changes. If notifications are blocked at the system level, BlueDive shows a message with instructions for re-enabling them in your device's system settings. See [Notifications & Reminders](Notifications-and-Reminders) for more.

### Dive Sequence
Keep each diver's dive numbers and surface intervals accurate.
- **Recalculate surface intervals** — recompute the surface interval for every dive, based on each diver's previous dive in chronological order. This is useful after importing or editing dives out of order. Dives that have no diver name are left unchanged. You are asked to confirm before it runs, and a confirmation appears when it finishes.
- **Renumber dives** — reassign each diver's dive numbers sequentially in date order, starting at 1. Useful after importing logs from several sources where numbers ended up out of sequence. Dives without a diver name are not affected, and you are asked to confirm first.
- **Auto-update dive numbers** — off by default. When on, dive numbers and surface intervals are recalculated automatically whenever you add, delete, move, or change the date of a dive. Importing dives never triggers it, so run the two actions above after an import; when the toggle is off, use them whenever you're ready.
- **Show database in Finder** — opens the folder containing your database files on a native Mac build. This is not present in the current "Designed for iPad" Mac experience or on iPhone/iPad.

### Dive Profile
Control how the dive profile chart displays decompression stops.
- **Hide early-cleared decompression stops** — off by default. Sometimes a dive computer predicts a mandatory decompression stop but clears the obligation before you actually reach that depth. When this is turned on, the orange diamond marker for such a stop is hidden — on the dive profile chart, its tooltip and legend, and in the PDF logbook export. The shaded decompression-ceiling band and the **Deco** chart overlay itself are unaffected; only the mandatory-stop diamonds are filtered. This requires a dive with per-sample decompression data (Bluetooth sync, Garmin FIT, Subsurface XML, or BlueDive XML imports); MacDive and UDDF imports never carry this data.

### iCloud
Manage syncing your dive data across your devices.
- **iCloud account** — shows the current status of your iCloud account (for example, signed in, no account, restricted, or temporarily unavailable).
- **iCloud sync** — turn syncing of your dive data across devices on or off.
- **Export Sync Log** — appears when iCloud sync is enabled. Exports a plain-text file containing the past 15 minutes of sync activity, along with a snapshot of network status, RAM, and CPU at the time of export. Useful when troubleshooting sync issues.

Changes to the iCloud sync setting take effect after you restart the app. If sync is enabled but no iCloud account is available, BlueDive stores your data locally until you sign in and shows a warning to that effect. See [iCloud Sync](Data-Backup-iCloud-Sync) for more.

### Data Management
Back up, reset, or erase your app data.
- **Backup database** — export a compressed backup of your database, including attached photos and profile data. A save sheet appears so you can choose where to store the file. See [Backing Up Your Data](Data-Backup-iCloud-Sync).
- **Reset preferences** — return all preferences to their default values. Your dives, gear, and other data are not affected. You are asked to confirm first.
- **Erase all data** — permanently delete all your data from this device and iCloud. This cannot be undone. After you confirm, watch the cloud icon on the main screen and wait for iCloud to finish uploading the deletion before closing the app yourself.

See [Resetting Preferences & Erasing Data](Reset-and-Erase-Data) for more.

### About
- **About BlueDive** — version, contributors, and acknowledgements.
- **Disclaimer** — review the safety disclaimer shown on first launch.
- **Welcome Tour** — replay the feature walkthrough shown on first launch (see [First Time Opening the App](First-Time-Opening-the-App)).
- **Intro Animation** — replay the animation shown the first time you opened BlueDive.

## Related pages
- [First Time Opening the App](First-Time-Opening-the-App)
- [Units & Preferences](Units-and-Preferences)
- [Appearance & Language](Appearance-and-Language)
- [Notifications & Reminders](Notifications-and-Reminders)
- [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints)
- [Backing Up Your Data & iCloud Sync](Data-Backup-iCloud-Sync)
- [Resetting Preferences & Erasing Data](Reset-and-Erase-Data)
