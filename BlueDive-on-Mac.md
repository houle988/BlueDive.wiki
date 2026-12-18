# BlueDive on Mac

BlueDive is a native Mac app. It uses the same screens, tabs, sheets and settings as BlueDive on iPhone and iPad, so everything described in this manual applies on the Mac as well. Where the Mac window offers more room, some screens arrange the same information side by side or in columns, and a few controls are adapted to the mouse, trackpad and keyboard. This page describes those differences. Since BlueDive 2.2, an iPad in a wide window uses many of the same layouts — the one-line lists, the profile preview above the dive list and the two-column dive details; see [The Main Screen](The-Main-Screen#on-ipad-in-a-wide-window).

## Requirements

BlueDive for Mac requires **macOS 15.6** or later. With iCloud sync turned on, your logbook stays in sync between your Mac, iPhone and iPad (see [Backing Up & Restoring Your Data & iCloud Sync](Data-Backup-iCloud-Sync)).

## The Main Window

The first time you open BlueDive on a Mac, the main window opens maximized on your current display, so the disclaimer and every sheet have plenty of room. After that, BlueDive remembers the window's size and position and reopens it the way you left it.

Closing the window does not quit BlueDive: it keeps running, so click its icon in the Dock or choose **File → New Window** to open the window again. To quit, choose **BlueDive → Quit BlueDive** (**⌘Q**).

The tabs — **Dives**, **Map**, **Equipment**, **Marine Life** and **Documents** — sit in the centre of the window's toolbar. You can reorder them and hide the ones you don't use in **Settings → Appearance & Language → Main Tabs** (see [The Main Screen](The-Main-Screen#choosing-and-ordering-the-tabs)). With several windows open, each one applies a new layout when its own Settings sheet closes; windows you open afterwards use the saved layout. On every tab:

- The **diver filter**, **Settings** and **iCloud** buttons are at the left of the toolbar.
- The tab's own controls (for example **+**, **Filters** and the **…** menu on the Dives tab) are at the right.
- On the Dives, Equipment and Marine Life tabs, the search field is in the toolbar and is always shown.

The toolbar always shows icons only. Hover over the diver filter, Settings or iCloud button (or a dive's **‹** and **›** buttons) to see what it does.

## Menu Bar Commands

BlueDive adds these commands to the Mac menu bar:

- **BlueDive → About BlueDive** — opens the About sheet (version, contributors and acknowledgements).
- **BlueDive → Settings…** (**⌘,**) — opens the same Settings sheet as the gear button in the toolbar, from any tab.
- **View → Show Profile Preview** (**⇧⌘P**) — shows or hides the dive profile preview above the dive list (see below).
- **Help → BlueDive Help** (**⌘?**) — opens the About sheet, which links to this user manual.

**About BlueDive**, **Settings…** and **BlueDive Help** open their sheet in the BlueDive window in front, even when several windows are open (**File → New Window**). They do nothing while that window already shows a sheet, and are unavailable when no BlueDive window is open.

The menu bar is drawn by macOS, so it is always shown in your Mac's language, even when you choose another language inside BlueDive (see [Language and the menu bar](#language-and-the-menu-bar) below).

## Sheets

Screens such as Settings, Statistics, My Trips, the Calendar, your Diver Profile and every edit screen open as sheets over the main window, at the same size as on iPad.

- Close a sheet with its **Close** button, or press **Escape**.
- When a sheet has a confirm button (such as **Save**, **Done** or **Add**), it is shown as the sheet's highlighted default button; press **Return** to use it.
- When you open a page inside a sheet — for example a topic page in Settings, or a dive opened from Statistics or the Calendar — that page also has a **Close** button, and **Escape** closes the whole sheet. You don't need to go **Back** to the first page before closing.
- A sheet's other buttons (such as **Filters**, **Export CSV**, **+** or **…**) are in the bar at the bottom of the sheet. In **Statistics**, **My Trips**, the **Calendar**, your **Diver Profile** and the **Documents** sheet opened from it, the **diver filter** is the first button of that bar.
- A message shown when a sheet has nothing to list (for example **No Dives Match Filters** in Statistics or **No Trips** in My Trips) fills the whole sheet, which keeps its usual size.

## The Dive List

### Columns and headers

In a wide window, each dive is shown on a single line with its values in aligned columns, so you can compare dives at a glance. The column labels — **Dive #**, **Country**, **Site**, **Date**, **Duration**, **Surface Interval**, **Gas** and **Max Depth** — stay pinned above the list as you scroll. When the dives are grouped by diver, the header is shown once above all the diver sections.

When you make the window narrower, the rows switch to the same stacked layout as on iPhone and iPad, and the column header disappears.

### Profile preview

Above the dive list, BlueDive can show the full profile chart of the selected dive, with the same chart controls as the dive details:

- **Click** a dive to select it and see its profile. Until a dive is selected, the panel shows **Select a dive to preview its profile**.
- **Double-click** a dive, or press **Return**, to open it.
- Use the **↑** and **↓** arrow keys to move through the dives.
- **Drag the divider** between the chart and the list to give the chart more or less room. BlueDive remembers its position between launches; the chart always keeps room for its controls and legend, and the list keeps a few rows. For VoiceOver, the divider is an adjustable **Preview Height** element.

When a search, a filter or the diver filter hides the selected dive, the preview is cleared.

The preview is on by default. To turn it off, choose **View → Show Profile Preview** (**⇧⌘P**) or turn off **Settings → Dive Profile → Show profile preview in dive list**. With the preview off, a single click opens the dive, as on iPhone. Turning the preview off also clears the selected dive.

### Deleting, moving and other dive actions

- **Right-click** a dive for its actions: **Edit Dive** (a submenu of the dive's editors), **Move to Diver**, **Merge with…** and **Edit Multiple Dives** (with two or more dives), **Export** (a submenu: BlueDive XML, UDDF or PDF) and, last, **Delete dive**. You are asked to confirm before the dive is deleted.
- Swipe left on a dive with two fingers on a trackpad to delete it. You are asked to confirm first.
- Swipe right with two fingers to reveal **Options**, or swipe all the way to open it: the dive's **Options** sheet, sized to its content, with the same actions (see [The Main Screen](The-Main-Screen#dive-options)). Close it with its **×** button or **Escape**.

Swipe-to-delete with two fingers also works in the other lists (Equipment, Documents, Marine Life, tank templates, gear groups and the Bluetooth known devices). In the Equipment list you can also right-click an item for **View Details**, **Edit Equipment** and **Delete**. In Equipment, both a swipe and **Delete** in the right-click menu ask you to confirm first.

## Column Lists in the Other Tabs

The Equipment, Documents and Marine Life tabs follow the Dives tab: in a wide window each item is one line with aligned columns and a pinned header, and in a narrower window they switch to the iPhone and iPad layout.

- **Equipment** — Name, Model, Weight, Dives, Diver and Next Service (orange within 30 days, red when service is due), with the service warning icon.
- **Documents** — certifications show Name, Diver, Level, Certification Number, Issue Date and Expiration Date; insurance policies show Insurer, Diver, Coverage Type, Policy Number, Start Date and End Date. The header is pinned when the **Certifications** or **Insurance** filter is selected; with **All**, each section keeps its own header row, since the two kinds of documents have different columns.
- **Marine Life** — Name, Scientific Name, Last Seen, Quantities and Dives.

## Wide-Window Layouts

Several screens use the extra width of the Mac window to show the same information side by side:

- **Dive details** — the Dive Information, Site Details and Conditions cards use two columns; on the Gas tab the tank and gas cards sit beside the pressure and consumption card; on the Deco & O₂ tab decompression stops get their own column and the CNS and OTU gauges sit side by side; the chart controls and legend fit on one line, and the dive chart grows with the window height.
- **Dive details, Equipment tab** — the gear used on the dive is shown in more columns as the window widens.
- **Statistics** — the Trends chips sit on one row when there is room, the highlight tiles sit in two rows of three, and Most Visited Sites sits beside At a Glance. The Statistics sheet keeps its size even when macOS is set to always show scroll bars.
- **Calendar** — months are shown side by side instead of one under the other.
- **Diver Profile** — Next Goals sits beside Most Observed Creatures, and Certifications beside Insurance.
- **Filters** — the marine life and rating chips wrap onto several lines instead of scrolling sideways, Depth range sits beside Minimum rating, and the sort options are in two columns.
- **Certification and insurance details** — the rows are shown two per line.
- **My Trips** — trips are shown as a grid of cards, and a trip's main statistics sit beside its Highlights.
- **Gear service** — Next Maintenance sits beside Usage Statistics, and Recent Dives beside Maintenance & Notes.

In a narrow window, these screens go back to the iPhone and iPad arrangement, and the dive chart's buttons fall back to two compact rows instead of being cut off.

## Dive Details

On every tab of a dive's details, a line under the tab buttons shows the dive's number and site name, with its date and time on the right, so you always know which dive is open. It stays in place while you scroll and switch tabs. In a narrow window, the site name is shortened; the date is always shown in full.

## Moving Between Dives

On iPhone and iPad you swipe sideways to move to the previous or next dive. On a Mac, use the **‹** (**Previous dive**) and **›** (**Next dive**) buttons in the dive's toolbar instead.

## Photos

On a Mac, the full-size photo viewer also offers **Save As**, which saves a copy of the photo with a standard Mac save panel. Click the photo to open it in **Quick Look**, in a window you can resize: zoom with a pinch on the trackpad, **⌥**-scroll or **⌘+** / **⌘−**, or choose **Open with Preview**. The Quick Look window shows the photo you are viewing and closes with the photo viewer; Quick Look's own controls follow your Mac's language. See [Dive Photos](Dive-Photos).

## Map

On the Map tab, the pop-up card for a selected dive or a group of dives is kept at a readable width, centred at the bottom of the map, and a group of dives shows up to five rows before it scrolls. See [Dive Map View](Dive-Map-View).

## Saving and Opening Files

Exports, backups, diagnostic logs and fingerprint files are saved with the standard Mac save panel, where you choose the file name and location. Imports use the standard open panel.

A file you open from outside BlueDive — by double-clicking it in Finder, or from Mail or AirDrop — is imported once, in a window that is already open; BlueDive opens a new window only when none is open. With several windows open, the file goes to the first window that handles it, which is not necessarily the front one. See [Importing Dives From a File](Importing-Dives-From-File).

## Show Database in Finder

On a Mac, **Settings → Dive Sequence** includes **Show database in Finder**, which opens the folder that contains your BlueDive database files. Use it only to look; changing or moving these files can damage your logbook. To keep a copy of your data, use **Settings → Data Management → Backup database** instead, and **Restore backup** to bring it back (see [Backing Up & Restoring Your Data & iCloud Sync](Data-Backup-iCloud-Sync)).

## Restoring a Backup on a Mac

Restoring works as on iPhone and iPad (see [Restore a backup](Data-Backup-iCloud-Sync#restore-a-backup)). When the restore is ready, click **Quit BlueDive** in the sheet, then open BlueDive again: the restore screen appears in the main window.

Moving BlueDive to the Trash does **not** delete its data on a Mac. Before restoring on another device, delete BlueDive's data on each of your Macs with the Terminal commands or Finder steps shown in **How to delete it on your other devices**, in every user account signed in to the same Apple Account.

## Notifications

If notifications for BlueDive are turned off in macOS, **Settings → Notifications** shows a warning with an **Open** button that takes you to **System Settings → Notifications**, where you can turn them back on. See [Notifications & Reminders](Notifications-and-Reminders).

## Widgets

The BlueDive widgets are also available on the Mac: add them to your desktop or to Notification Centre from the macOS widget gallery. See [Home Screen Widget](Home-Screen-Widget).

## Language and the Menu Bar

The language you choose in **Settings → Appearance & Language → Language** applies to the whole BlueDive window and to every sheet. Some parts of the screen are drawn by macOS rather than by BlueDive, and they always follow the language the app runs in:

- the menu bar, including BlueDive's own commands (**About BlueDive**, **Settings…**, **Show Profile Preview**, **BlueDive Help**);
- permission prompts;
- the open and save panels and the share sheet.

To show these in another language too, set BlueDive's language in **System Settings → General → Language & Region → Applications**. See [Appearance & Language](Appearance-and-Language).

## Related pages

- [The Main Screen](The-Main-Screen)
- [Settings Overview](Settings-Overview)
- [Appearance & Language](Appearance-and-Language)
- [Home Screen Widget](Home-Screen-Widget)
