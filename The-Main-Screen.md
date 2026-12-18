# Explanation of the Main Screen #

The Main Screen of BlueDive is your home base. It shows your logbook of dives and gives you access to nearly everything else in the app through a set of buttons along the top, a search bar, and the tab bar. The tab bar is at the bottom of the screen on iPhone, at the top of the screen on iPad, and in the centre of the window's toolbar on Mac. This section provides an overview of the key components of the Main Screen.

BlueDive has five tabs: **Dives**, **Map**, **Equipment**, **Marine Life** and **Documents**. You can change their order and hide the ones you don't use (see [Choosing and ordering the tabs](#choosing-and-ordering-the-tabs) below). Every tab shares the same three buttons at the top left — the **diver filter**, **Settings** and **iCloud sync status** — while the buttons at the top right belong to the tab you are on.

The _Diver filter button_ is shown on every screen that supports it, at any diver count — including when no divers have been added yet.

### The Empty State ###

When you first install BlueDive and have not yet added any dives, the Main Screen shows a friendly waiting screen instead of a dive list. It displays a wave icon, the heading **Ready?**, and the message **Waiting for importing data…**. Once you add your first dive, either manually, from a Bluetooth dive computer, or by importing a file, the list of dives replaces this waiting screen automatically.

### Key Components of the Main Screen ###

The **Main Screen** is made up of the following components: the diver filter, Settings and iCloud buttons at the top left; the tabs (at the bottom on iPhone, at the top on iPad, in the centre of the toolbar on Mac); the tab's own buttons at the top right (on the Dives tab: Add, Filters and More options); and the primary area below.

1. **Divers filter button**: This button is always visible at the top left of every tab, at any diver count. Touching this button brings up the Diver filter options allowing you to select a **Specific Diver** (the icon changes to a cyan badge showing that diver's initials, with a checkmark next to their name in the menu) or **All Divers** (the icon shows two people). The list of divers offered includes anyone with a logged dive, a piece of gear, a certification, or an insurance policy on file.
1. **Settings**: touching this button brings up the **Settings Screen**, from any tab. See [Settings Overview](Settings-Overview) for more details. **On Mac:** you can also choose **BlueDive → Settings…** in the menu bar, or press **⌘,**.
1. **iCloud Sync Status**: this cloud icon is always visible. Its appearance reflects the current sync state: a grey slashed cloud when iCloud sync is turned off, a pulsing cyan cloud with circular arrows while a sync is in progress, an orange exclamation-mark cloud when an error has occurred, a cyan check-mark cloud shortly after a successful sync, and a plain grey cloud otherwise. Touching this button opens the **iCloud Sync Status** sheet showing detailed upload, download, and setup state. See [iCloud Sync Status](iCloud-Sync-Status) for details.
1. **Dives**: touching this tab returns the view to the default view showing the list of dives included in the app.
1. **Map**: touching this tab switches the primary view to a map of the world showing where dives have taken place.
1. **Equipment**: touching this tab switches the primary view to a list of entered equipment, grouped by equipment type.
1. **Marine Life**: touching this tab switches the primary view to your species catalogue — every species you have seen, with its sightings, photos and details. See [Species Catalogue & iNaturalist](Species-Catalogue-and-iNaturalist) and [Marine Life Log](Marine-Life-Log).
1. **Documents**: touching this tab switches the primary view to your **Documents** screen, which contains your certifications (grouped by organization) and your diving insurance records.
1. **Add (+) menu**: touching this button opens a short menu for adding new dives. It offers **Add a dive (Manual)** to create a dive by hand, **Add a dive (Bluetooth)** to download dives from a connected dive computer, and **Import** to load dives from a BlueDive, MacDive, or Subsurface XML file, a UDDF file, or a Garmin FIT file. Once you have at least one dive, it also offers **Import Photos** to add photos to your dives (see [Dive Photos](Dive-Photos)).
1. **Filters**: touching this button opens the filter and sort options for the list of dives. The button turns orange whenever one or more filters are active, or the sort order is changed from the default (Date, newest first); a small badge additionally shows the number of active filters (sort alone doesn't add to that count).
1. **More options menu**: touching this button (shown as three dots) opens a menu of additional actions. It always includes **Profile** to view and edit your diver profile, and three overview and reporting features: **Stats** for statistics and summary reports, **My Trips** for grouping your dives into trips, and **Calendar** for a heat-map view of when you have dived. Once you have at least one dive, it also offers **Export All Dives to XML** and **Export All Dives to UDDF**. Once you have two or more dives, a last group below the exports offers **Merge Dives** to combine two dives into one (see [Merging Dives](Merging-Dives)) and **Edit Multiple Dives** to change the same fields on several dives at once (see [Edit Multiple Dives](Edit-Multiple-Dives)).
1. **Primary Area**: the main portion of the screen. It shows the list of dives when the **Dives** tab is selected, the world map with dive locations marked when **Map** is selected, the list of entered equipment when **Equipment** is selected, your species catalogue when **Marine Life** is selected, and your certifications and insurance records when **Documents** is selected.

#### Tabs on iPad and other screens ####

On an iPad, the tabs share the top bar with the toolbar buttons. When there isn't enough room for every tab name (for example on a smaller iPad in portrait, or in a language with longer names), BlueDive shows the last tabs in your tab order as icons only (with the default order: Documents first, then Marine Life, Equipment and Map, as needed), so that the diver filter, Settings and iCloud buttons always stay reachable. The Dives tab always keeps its name.

On an iPhone Duo, when iOS moves the tab bar into a strip along the side of the screen, BlueDive keeps every tab's buttons together in one row at the top of the screen, so none of them is hidden in the system's overflow menu.

**On Mac:** the toolbar shows the diver filter, Settings and iCloud buttons at the left and the tab's own buttons at the right, with the tabs in the centre. See [BlueDive on Mac](BlueDive-on-Mac).

#### Choosing and ordering the tabs ####

Open **Settings → Appearance & Language → Main Tabs** to arrange the tabs:

- Each tab has a switch to show or hide it. **Dives** always comes first and is always shown.
- **On iPhone and iPad**, drag a tab by its handle to move it. **On Mac**, choose a number from the position pop-up at the end of the tab's row.
- **Restore Default Layout** puts the tabs back in their default order and shows them all again.

The new layout applies when you close Settings: the tab bar is rebuilt once, with a short fade, and each tab returns to its first page. With the default layout, nothing changes. The layout is kept on each device and is not synced through iCloud.

Hiding a tab hides only the tab; its data is kept. A gear, certification, insurance or species file opened while its tab (Equipment, Documents or Marine Life) is hidden is not imported: an alert explains that the tab is hidden and that you can show it again in **Main Tabs**, then open the file again.

### The Search Bar ###

At the top of the dive list is a search bar, which is always shown (on Mac it is in the window's toolbar). As you type, the list narrows to only the dives that match your text. The search looks across many parts of each dive at once, so a single term can match a site name, a location, a buddy, a diver name, a country, a dive type, a tag, or a dive number. A dive number can be typed as plain digits or as the list shows it, with a "#" or your region's thousands separator (for example "#1,234" or "1 234"). This makes it easy to find a dive even when you only remember one detail about it, such as a buddy's name or the country you were diving in.

#### Searching dive notes ####

The search can also look in each dive's notes. This is off by default; turn on **Settings → Dive Profile → Search dive notes** to include them. While it is on, the search field's placeholder lists "notes" among the things it searches. Notes are matched ignoring capitals and accents (for example "epave" finds "Épave" in a dive's notes), while the other fields still match accents exactly. With a large logbook, search results can take a moment longer to appear while notes are searched.

If nothing matches your search or your active filters, the list shows a **No dives found** message with a suggestion to try other keywords or modify the filters. When one or more filters are active, a **Clear filters** button appears beneath the message (labelled **Clear filters and diver** if a diver filter is also selected) so you can quickly return to the full list.

If a diver filter is the *only* reason the list is empty — no search text, no other filters — the list instead shows the diver's name directly (for example "No Dives for Anna") with a one-tap **Show All Divers** button. See [Filtering Dives](Filtering-Dives) for more on the diver filter.

### Filters and Sorting ###

The **Filters** button opens a panel where you can narrow the dive list and choose how it is sorted. You can filter by date (a year of your logbook, or any range of days), country, dive type, tag, buddy, gas type, marine life, depth range (a minimum, a maximum, or both), and minimum star rating. Date, country, dive type, tag, buddy, and gas type are each a row with a menu showing the current choice. When filtering by marine life you can choose to match dives that include **any** of the selected species or **all** of them. Country, dive type, tag, buddy, and gas type can also be switched from **Include** to **Exclude**, so you can just as easily show every dive *except* a chosen country, dive type, tag, buddy, or gas type.

You can sort the list by date, depth, duration, or dive number, each in either direction — tap a sort option to select it, tap it again to reverse the order. Your chosen sort is remembered between launches. See [Filtering Dives](Filtering-Dives) for details. Changing the sort order away from the default also turns the Filters button orange, giving you an at-a-glance reminder that you are not looking at your logbook in its default order — though sort alone doesn't add to the button's filter-count badge.

### Reading the Dive List ###

Each row in the dive list summarizes a single dive at a glance:

- The **dive number** appears at the top left, along with a flag representing the dive's country. Numbers from 1,000 use your region's thousands separator (for example "#1,234", "#1 234" or "#1.234"), as on the dive page and in the PDF logbook.
- A **fish icon** appears beneath the flag when the dive has marine life sightings recorded.
- A **camera icon** appears beneath the flag when the dive has photos attached.
- The **site name** is shown as the row's title.
- A green badge shows the **dive duration**, and an orange badge shows the **surface interval** since the previous dive whenever there is one to display.
- The **location and country** are shown, with a small location-arrow icon when GPS coordinates are available.
- The **date and time** of the dive appear below the location, as your dive computer recorded them. A small orange clock after the time means BlueDive doesn't know the time zone the dive was imported in (a dive saved in BlueDive before version 2.3, or imported from a file without one); see [Dive Times & Time Zones](Dive-Times-and-Time-Zones).
- The **gases** used on the dive appear below the date, each kind of gas once, in tank order (for example "Trimix + Nitrox"). A drysuit inflation bottle is not listed. A dive with no tanks recorded, or only a drysuit bottle, shows no gas.
- The **maximum depth** is shown at the right side of the row, in your preferred units.

Touching anywhere on a row opens the full details for that dive. Swiping a row to the left, or choosing **Delete dive** in its context menu (see [Dive Options](#dive-options) below), lets you delete the dive after confirming; the confirmation reminds you that the dive's marine life sightings and photos are deleted with it, while your equipment is kept.

#### On iPad in a wide window ####

When the iPad window is wide — full screen, or a wide Split View or Stage Manager window — and the text size is below the accessibility sizes, the main lists use the same layouts as on Mac:

- **One-line rows** — in the Dives, Equipment, Documents and Marine Life tabs, each item is shown on one line, with its values in aligned columns under column labels that stay pinned above the list as you scroll. The columns are the same as on Mac (see [BlueDive on Mac](BlueDive-on-Mac#columns-and-headers)).
- **Profile preview** — above the dive list, BlueDive shows the profile chart of the selected dive. **Tap** a dive to select it and see its profile; **tap it again** to open it. The selected dive is highlighted and is the only one showing the **›** chevron. Drag the line below the chart to give it more or less room; its size is remembered. With VoiceOver, a dive row says what activating it does, and offers an **Open Dive** action. The preview is on by default; turn it off in **Settings → Dive Profile → Show profile preview in dive list** to open a dive with a single tap again.

In a narrow window (Slide Over, a narrow Split View or Stage Manager window, or at accessibility text sizes) the iPad keeps the stacked rows and has no preview, so a tap opens the dive. The selected dive is kept while the window is narrow and shown again when you widen it. iPhone always uses the stacked rows.

**On Mac:** in a wide window each dive is shown on one line, with its values in aligned columns under a header that stays visible as you scroll, and the selected dive's profile can be previewed above the list (the preview is cleared when a search, filter or diver filter hides the selected dive). Right-click a row for its actions (see [Dive Options](#dive-options) below), or swipe with two fingers on a trackpad. See [BlueDive on Mac](BlueDive-on-Mac).

#### Dive Options ####

Swiping a row to the **right** reveals an **Options** action; tap it, or swipe all the way, to open the dive's **Options** sheet. On iPhone it opens at half height (pull it up for more room); on Mac it is sized to its content. It shows:

- **The dive** at the top, as the Merge Dives and Edit Multiple Dives lists show it (flag, dive number, site, place, start and duration), with a close button.
- **Edit** — a menu of the dive's editors: **Overview**, **Site Details**, **Conditions**, **Equipment** and **Notes**. Choosing one opens that editor without opening the dive.
- **Move** — reassign the dive to another diver (see below).
- **Delete** — delete the dive after confirming.
- **Merge with…** — opens [Merge Dives](Merging-Dives) with this dive already chosen as the first dive.
- **Edit Multiple Dives** — opens [Edit Multiple Dives](Edit-Multiple-Dives) with this dive already selected.
- **Export to BlueDive XML**, **Export to UDDF** and **Export to PDF** — export this dive, as from the dive page (see [Exporting a Dive](Exporting-a-Dive)).

**Merge with…** and **Edit Multiple Dives** are offered once you have two or more dives.

Pressing and holding a row (right-clicking it on Mac) opens a context menu with the same actions: **Edit Dive** (a submenu of the same editors), **Move to Diver**, **Merge with…**, **Edit Multiple Dives**, **Export** (a submenu with the three formats) and, last, **Delete dive**.

**Move** (or **Move to Diver**) opens a **Move dive** sheet where you can reassign the dive to a different diver — pick an existing diver, type a new name, or choose **No diver** to leave it unassigned (the **Move** button stays disabled until you pick a different diver). If **Auto-update dive numbers** is turned on in Settings → Dive Sequence, BlueDive then recalculates surface intervals and dive numbers for both the diver the dive left and the diver it joined, so both logbooks stay accurate; with that setting off, the dive is simply reassigned.

### Dives Grouped by Diver ###

When the dives currently shown (after any search or filters) come from more than one distinct diver name and you have **not** selected a specific diver in the Diver filter, the dive list automatically splits into collapsible sections, one per diver. Each section is headed by the diver's name and can be expanded or collapsed by touching its header. Any dives that do not have a diver name assigned are gathered under a section named **Unknown Diver**. This depends on what's currently displayed, not simply how many divers exist in the app overall — for example, a search or filter that narrows the list down to a single diver's dives shows a flat list even if the app has several divers. Selecting a single diver in the Diver filter always shows a flat list too.

### Refreshing and Syncing ###

To make sure your dives are up to date across your devices, pull down on the dive list to refresh (on iPhone and iPad). This triggers an iCloud sync so any changes made on another device are brought in. Dives added or edited on another device also appear in the list on their own once iCloud has delivered them, without a refresh.

