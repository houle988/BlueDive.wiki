# Settings Overview

The **Settings** screen is where BlueDive's app-wide preferences live, separate from per-dive or per-gear data. Open it with the gear button at the top left of any tab to change how information is displayed, manage reminders, choose online services, back up your data, and control iCloud sync. Close the screen at any time using the **Close** button.

Settings is organized into dedicated pages — **Appearance & Language**, **Units of Measure**, **Bluetooth Import**, **File Import**, **Notifications**, **Dive Sequence**, **Dive Profile**, **iCloud**, **Online Services**, and **Data Management** — each with a card-based layout, followed by an **About** section. Tap a page to open it, and use the back button to return. The **Appearance & Language** row shows the language and theme currently in use (for example "English · Dark"), and the **Units of Measure** row shows your depth, pressure and temperature units (for example "m · bar · °C").

**On Mac:** you can also open Settings from the menu bar with **BlueDive → Settings…** (**⌘,**). Every Settings page has its own close button, and **Escape** closes Settings from any page. See [BlueDive on Mac](BlueDive-on-Mac).

## Sections

### Appearance & Language
Control which language BlueDive uses and how it looks.
- **Language** — choose **System** to follow your device's language, or override with **English**, **Français**, **Deutsch**, **Nederlands**, **Norsk bokmål**, or **Español**.
- **Theme** — choose **System** to follow your device's appearance, or override with **Light** or **Dark**.
- **Wide species photos** — on by default. Shows species photos in a wider 3:2 format in Marine Life and on species pages. Photos that are taller than they are wide are cropped at the top and bottom. When off, species photos are shown as squares. Your stored images are not changed either way.
- **Group by Category** — **Off**, **On** or **Last Used** (the default). Sets whether the Marine Life tab shows its species in one section per category when the tab opens. **Last Used** keeps the choice you made the last time in the tab's **Filters & Display** sheet, and starts off until you have turned it on once. See [Species Catalogue & iNaturalist](Species-Catalogue-and-iNaturalist#grouping-by-category).

- **Main Tabs** — choose the order of the main tabs (Dives, Map, Equipment, Marine Life, Documents) and which ones are shown. Dives always comes first. The new layout applies when you close Settings. See [The Main Screen](The-Main-Screen#choosing-and-ordering-the-tabs).

Switching the language or theme to or from **System** closes the Settings screen so the new choice can be applied. See [Appearance & Language](Appearance-and-Language) for details.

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
- **Filter unused tanks** — off by default. Some dive computers report every configured gas slot even when only one was used during the dive. When enabled, these phantom tanks are filtered out. Turn it off if you carry configured-but-unused tanks such as a pony bottle or bailout.
- **Sync Fingerprints** — lists the dive computers you've synced; tap one to open **Edit Dive Computer**, where you can change its model, mark it as a backup dive computer, or edit the sync fingerprint it uses to track which dives have already been imported.
- **Export Fingerprints** / **Import Fingerprints** — save the fingerprints to a file, or import a file to add the dive computers that are not stored yet (for example on a new device).
- **BLE Diagnostic Logging** — off by default. Turn it on before connecting to a dive computer and BlueDive records everything it exchanges with the device, so you can troubleshoot a failed or misbehaving sync. It turns off automatically 24 hours after you enable it and records nothing while off — leave it off for normal use.
  - **Save Diagnostic Log** — appears once a log has been recorded and saves the most recent log to a file, the same way you save an XML export (a save panel on Mac). It is also offered on the sync error screen.
  - **Clear Diagnostic Logs** — appears while saved logs exist and deletes them all. Only the five most recent logs are kept automatically. See [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync).

See [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints) for more.

### File Import
How dives imported from a file are numbered.
- **Continue numbering from my logbook** — **Off**, **On** or **Last Used** (the default). Sets whether the **Continue Numbering** switch is on when you import a MacDive XML, UDDF, Subsurface or Garmin FIT file. When on, the imported dives are numbered after the diver's highest dive number, in date order; when off, they keep the numbers in the file. **Last Used** keeps the choice you made for your last import, and starts on. A dive is numbered with its diver: the diver named in the file, else the diver of its dive computer in Equipment; a dive with neither is numbered with the dives without a diver. Dives older than the logbook's newest dive are numbered after it too. BlueDive XML files always keep their numbers. See [Importing Dives From a File](Importing-Dives-From-File).

### Notifications
Turn reminders on or off with the **Notifications** switch (off by default; the first time you turn it on, your device asks for permission). When **Notifications** is enabled, additional options appear:
- **Equipment maintenance** — reminders when gear is due for servicing (on by default).
- **Certification expiration** — reminders when a certification is approaching its renewal date (on by default).
- **Insurance expiration** — reminders before a dive insurance policy expires (on by default). Tap the reminder to jump straight to renewing the policy.
- **Milestones reached** — celebratory notifications when you hit a diving achievement (off by default; counts dives for all divers combined, so it isn't recommended when several divers share the app).

Reminders are updated automatically whenever your data changes. If notifications are blocked at the system level, BlueDive shows a message with instructions for re-enabling them in your device's system settings. See [Notifications & Reminders](Notifications-and-Reminders) for more.

### Dive Sequence
Keep each diver's dive numbers and surface intervals accurate.
- **Recalculate surface intervals** — recompute the surface interval for every dive, based on each diver's previous dive in chronological order. This is useful after importing or editing dives out of order. Dives that have no diver name are left unchanged. You are asked to confirm before it runs, and a confirmation appears when it finishes.
- **Renumber dives** — reassign each diver's dive numbers sequentially in date order, starting at 1. Useful after importing logs from several sources where numbers ended up out of sequence. Dives without a diver name are not affected. You are asked to confirm first, and a confirmation appears when it finishes.
- **Auto-update dive numbers** — off by default. When on, dive numbers and surface intervals are recalculated automatically whenever you add, delete, move, or change the date of a dive. Importing dives never triggers it, so run the two actions above after an import; when the toggle is off, use them whenever you're ready.
- **Trips** — how dives are grouped into trips in My Trips and in the PDF logbook's Trip field:
  - **Maximum days between dives** — 1 to 30 days, 3 by default. A dive joins the trip of the previous dive when it is no more than this number of days after it.
  - **New trip when the country changes** — off by default. When on, a dive in a different country from the trip's earlier dives starts a new trip; dives without a country never start one.
  - **Minimum dives per trip** — 1 to 10, 1 by default. A group with fewer dives than this is not shown as a trip.

  All three are kept on each device and are not synced through iCloud. See [Dive Trips](Dive-Trips).
- **Statistics** — **Maximum surface interval**, in whole hours from 0 to 8,760; 0 (the default) means no limit. Surface intervals longer than this, such as the time between diving trips, are left out of the Surface Interval average, shortest and longest in Statistics, and the tile shows the limit (for example "≤ 72 h"). Only Statistics is affected: the stored surface intervals, the dive page and exports are not changed. See [Statistics Dashboard](Statistics-Dashboard).
- **Show database in Finder** — Mac only. Opens the folder containing your database files in Finder.

### Dive Profile
Control what the dive profile chart, the dive details and the dive list show.
- **Hide early-cleared decompression stops** — off by default. Sometimes a dive computer predicts a mandatory decompression stop but clears the obligation before you actually reach that depth. When this is turned on, the orange diamond marker for such a stop is hidden — on the dive profile chart, its tooltip and legend, and in the PDF logbook export. The shaded decompression-ceiling band and the **Deco** chart overlay itself are unaffected; only the mandatory-stop diamonds are filtered. This requires a dive with per-sample decompression data (Bluetooth sync, Garmin FIT, Subsurface XML, or BlueDive XML imports); MacDive and UDDF imports never carry this data.
- **Show photos on the profile** — on by default. Each photo taken during the dive appears on the profile chart at the moment it was taken, at the depth recorded by your dive computer. Tap a thumbnail to open the photo. See [Dive Photos](Dive-Photos).
- **Search dive notes** — off by default. When on, the dive list search also looks in each dive's notes, ignoring capitals and accents. With a large logbook, search results can take a moment longer to appear. See [The Main Screen](The-Main-Screen).
- **Format notes as Markdown** — off by default. When on, the dive's [Notes](Dive-Notes-Tab) tab and the PDF logbook show notes with Markdown formatting: headings, bold and italic text, lists, quotes, code blocks and tables. Notes are still saved, searched and exported exactly as you typed them.
- **Include GPS coordinates when copying a site** — **Off**, **On** or **Last Used** (the default). Sets whether the **Include GPS Coordinates (Entry & Exit)** switch in Edit Site Details is on when the sheet opens. When that switch is on, **Copy from Existing Site** also copies the chosen site's entry and exit GPS coordinates and altitude; when off, the dive keeps its own. **Last Used** starts the switch the way you last left it, and off until you have turned it on once. See [Dive Detail — Site Details Tab](Dive-Site-Details-Tab).
- **Use the template's gas mix** — **Off**, **On** or **Last Used** (the default). In Edit Gas, when you pick a tank template whose gas mix differs from the tank's, sets whether the template's mix is used: **Also copy gas mix** under **Copy from Tank Template**, and **Use** rather than **Keep** in **Apply Tank Templates**. **Last Used** keeps the choice you made the last time, and starts off until you have made one. A template **Apply Tank Templates** already chose for a tank always starts on **Keep**, and a new tank on its template's mix. See [Tank Templates](Tank-Templates).
- **O₂ tolerance** and **He tolerance** — ±2 and ±5 points by default (0 to 10 and 0 to 20). When a dive's tank has a gas mix within these limits of exactly one template that does not contradict its size, working pressure, material or format, **Apply Tank Templates** already chooses that template for it. A template set to **Match on Bluetooth import** uses the same tolerances to recognize the tanks of new Bluetooth dives (see [Tank Templates](Tank-Templates#filling-new-bluetooth-dives)). 0 chooses a template only for the same mix.
- **Show profile preview in dive list** — Mac and iPad, on by default. Shows the profile chart of the selected dive above the dive list; drag the line below the chart to resize it. On Mac, click a dive to select it, and double-click it or press Return to open it; you can also switch the preview with **View → Show Profile Preview** (**⇧⌘P**). On iPad, the preview appears in a wide window: tap a dive to select it, and tap it again to open it. When off, a click or tap opens the dive. See [The Main Screen](The-Main-Screen) and [BlueDive on Mac](BlueDive-on-Mac).
- **Dive Detail Tabs** — choose the order of the dive detail tabs and which ones are shown, including the **Samples** tab (off by default), which shows the raw data recorded by your dive computer at each sample point; long dives can take a moment to display in full. Overview always comes first. Before BlueDive 2.2 the Samples tab had its own **Show Samples tab** switch on this page. See [Dive Detail — Overview Tab](Dive-Detail-Overview-Tab#choosing-and-ordering-the-tabs) and [Dive Detail — Samples Tab](Dive-Samples-Tab).

### iCloud
Manage syncing your dive data across your devices.
- **iCloud account** — shows the current status of your iCloud account (for example, signed in, no account, restricted, or temporarily unavailable).
- **iCloud sync** — on by default. Turn syncing of your dive data across devices on or off.
- **Export Sync Log** — appears when iCloud sync is enabled. Exports a plain-text file containing the past 15 minutes of sync activity, along with a snapshot of network status, RAM, and CPU at the time of export. Useful when troubleshooting sync issues.

Changes to the iCloud sync setting take effect after you restart the app. If sync is enabled but no iCloud account is available, BlueDive stores your data locally until you sign in and shows a warning to that effect. See [iCloud Sync](Data-Backup-iCloud-Sync) for more.

### Online Services
Choose whether BlueDive may use two optional online services. Both are off by default; BlueDive asks about each one once, after the Welcome Tour, unless the Getting Started guide has already shown its Online Services step (see [First Time Opening the App](First-Time-Opening-the-App)).
- **Fetch weather online** — off by default. BlueDive can fill in the weather, air temperature and wind for a dive from its GPS coordinates, using Open-Meteo. The coordinates and date are sent only when you fetch the weather online.
- **Replace existing weather** — **Off**, **On** or **Last Used** (the default). Sets whether the **Replace existing weather** switch in Edit Conditions is on when the sheet opens. When that switch is on, **Fetch Weather** replaces the values already in the fields, including the air temperature; when off, it fills only empty fields. **Last Used** starts the switch the way you last left it, and off until you have turned it on once. Greyed out while **Fetch weather online** is off. See [Online Weather](Online-Weather).
- **Update Weather for All Dives** — fetches the weather online for every dive with GPS coordinates, for example after importing your logbook. Available only while **Fetch weather online** is on. See [Online Weather](Online-Weather).
- **Look up species on iNaturalist** — off by default. BlueDive can fill in a species' classification (kingdom to species), common names, Wikipedia summary and a Creative Commons photo from iNaturalist. Only the species name is sent, when a species is created, edited or looked up. The following options are available only while it is on:
  - **Common names language** — the language of the common names fetched from iNaturalist; **App language** (the default) follows BlueDive's language.
  - **Use iNaturalist common names** — on by default. When a species is linked or looked up again, iNaturalist's common name becomes its name and the name it had is kept in Other Names — unless iNaturalist's name is already one of its other names. When off, species keep the names they were given.
  - **Use another Creative Commons photo** — on by default. When a species' main iNaturalist photo can't be used (all rights reserved), its first Creative Commons photo is used instead.
  - **Update Species from iNaturalist** — opens a page to look up every species in your catalogue that has a scientific name and is not linked to iNaturalist yet, to look again for species iNaturalist did not find, and to fetch the common names of linked species in your chosen language.

See [Species Catalogue & iNaturalist](Species-Catalogue-and-iNaturalist) for more.

### Data Management
Back up, restore, reset, or erase your app data.
- **Backup database** — export a compressed backup of your database, including attached photos and profile data. A save sheet (a save panel on Mac) appears so you can choose where to store the file. See [Backing Up Your Data](Data-Backup-iCloud-Sync).
- **Restore backup** — replace the logbook on this device with a backup. BlueDive checks the backup, asks you to delete BlueDive and its data on your other devices (and in iCloud, with iCloud sync on), then restores it the next time it opens. A prepared restore can be cancelled from the same card, and the logbook a restore replaced can be exported or deleted there. See [Restore a backup](Data-Backup-iCloud-Sync#restore-a-backup).
- **Convert photos** — converts photos added with earlier versions of BlueDive: each photo gets its own record with a thumbnail and its capture time, and photos taken during a dive appear on its profile. The images are not changed. You are asked to confirm first; with many photos it can take a while, so keep BlueDive open until it finishes. See [Dive Photos](Dive-Photos).
- **Repair photos** — puts photos that no longer appear on their dive back on it. Photos that can't be put back are listed, and you choose whether to delete them or keep them. See [Backing Up Your Data](Data-Backup-iCloud-Sync#repair-photos).
- **Review Older Dive Times** — gives dives saved before BlueDive recorded time zones the zone they were imported in, so their time shows the same on every device. Nothing changes until you review the proposals and confirm them. See [Dive Times & Time Zones](Dive-Times-and-Time-Zones).
- **Delete temporary files** — shows how much space BlueDive's temporary files use and deletes them. These are the copies BlueDive makes to preview, share or save photos and to build backups, and the logbook a restore replaced (you are asked to confirm first when there is one). Your current dives and photos are not affected.
- **Reset preferences** — return your preferences to their default values. Your notification settings, the iCloud sync setting, your dives, gear, and other data are not affected. You are asked to confirm first.
- **Erase all data** — permanently delete all your data from this device and iCloud. This cannot be undone. After you confirm, watch the cloud icon on the main screen and wait for iCloud to finish uploading the deletion before closing the app yourself.

A backup (including **Export Replaced Logbook**), a photo conversion, a photo repair, an erase and a temporary-files deletion can't run at the same time; the other buttons, **Restore backup** included, are unavailable while one of them is running. A photo conversion or an erase keeps running if you close the Data Management page, while a backup in progress is cancelled.

See [Resetting Preferences & Erasing Data](Reset-and-Erase-Data) for more.

### About
- **About BlueDive** — version and build number, the BlueDive website and support contact, a link to this documentation, contributors, and acknowledgements (libdivecomputer, Open-Meteo and iNaturalist).
- **Disclaimer** — review the safety disclaimer shown on first launch.
- **Welcome Tour** — replay the feature walkthrough shown on first launch (see [First Time Opening the App](First-Time-Opening-the-App)).
- **Getting Started** — a step-by-step guide through the preferences of Settings, with the same controls and each option's default. Settings closes and the guide opens in the main window (see [First Time Opening the App](First-Time-Opening-the-App#getting-started)).
- **Intro Animation** — replay the animation shown the first time you opened BlueDive.

## Related pages
- [First Time Opening the App](First-Time-Opening-the-App)
- [Units & Preferences](Units-and-Preferences)
- [Appearance & Language](Appearance-and-Language)
- [Notifications & Reminders](Notifications-and-Reminders)
- [Online Weather](Online-Weather)
- [Species Catalogue & iNaturalist](Species-Catalogue-and-iNaturalist)
- [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints)
- [Backing Up & Restoring Your Data & iCloud Sync](Data-Backup-iCloud-Sync)
- [Resetting Preferences & Erasing Data](Reset-and-Erase-Data)
- [BlueDive on Mac](BlueDive-on-Mac)
