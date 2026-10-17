# Explanation of the Main Screen #

The Main Screen of BlueDive is your home base. It shows your logbook of dives and gives you access to nearly everything else in the app through a set of buttons along the top, a search bar, and the tab bar. The tab bar is at the bottom of the screen on iPhone, at the top of the screen on iPad, and in the centre of the window's toolbar on Mac. This section provides an overview of the key components of the Main Screen.

BlueDive has five tabs: **Dives**, **Map**, **Equipment**, **Marine Life** and **Documents**. Every tab shares the same three buttons at the top left — the **diver filter**, **Settings** and **iCloud sync status** — while the buttons at the top right belong to the tab you are on.

The following two images show the Main Screen of BlueDive; the first image is from the iPhone version of the app (in Dark Mode) before any dives have been added to the app, while the second image is from the iPad version of the app (in Light Mode) with a bunch of dives added, from more than one diver.

<img width="375" height="667" alt="BlueDive: Main Screen No Dives (iPhone, Dark Mode)" src="https://github.com/user-attachments/assets/e004e44a-9953-4f4d-9715-2d43024af1f7" /> <img width="495" height="660" alt="BlueDive: Main Screen With Dives (iPad, Light Mode)" src="https://github.com/user-attachments/assets/fa05abbd-e03b-47a1-8612-be937f38108d" />

The _Diver filter button_ is shown on every screen that supports it, at any diver count — including when no divers have been added yet.

### The Empty State ###

When you first install BlueDive and have not yet added any dives, the Main Screen shows a friendly waiting screen instead of a dive list. It displays a wave icon, the heading **Ready?**, and the message **Waiting for importing data…**. Once you add your first dive, either manually, from a Bluetooth dive computer, or by importing a file, the list of dives replaces this waiting screen automatically.

### Key Components of the Main Screen ###

The following images have numbered bubbles added to highlight the key components of the **Main Screen**, (Dark Mode is the iPhone view, Light Mode is the iPad view).

<img width="375" height="667" alt="BlueDive: Main Screen With Dives With Indicators (iPhone)" src="https://github.com/user-attachments/assets/f4f2a414-8359-40d5-80f7-6704c9de3026" /> <img width="495" height="660" alt="BlueDive: Main Screen With Dives With Indicators (iPad)" src="https://github.com/user-attachments/assets/45c71366-6886-4146-abb5-658bf4d891dd" />

*Note: these screenshots show four tabs instead of five, and some icons and toolbar buttons differ from the current app.*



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
1. **More options menu**: touching this button (shown as three dots) opens a menu of additional actions. It always includes **Profile** to view and edit your diver profile, and three overview and reporting features: **Stats** for statistics and summary reports, **My Trips** for grouping your dives into trips, and **Calendar** for a heat-map view of when you have dived. Once you have at least one dive, it also offers **Export All Dives to XML** and **Export All Dives to UDDF**. Once you have two or more dives, it also offers **Merge Dives** to combine two dives into one.
1. **Primary Area**: the main portion of the screen. It shows the list of dives when the **Dives** tab is selected, the world map with dive locations marked when **Map** is selected, the list of entered equipment when **Equipment** is selected, your species catalogue when **Marine Life** is selected, and your certifications and insurance records when **Documents** is selected.

#### Tabs on iPad and other screens ####

On an iPad, the tabs share the top bar with the toolbar buttons. When there isn't enough room for every tab name (for example on a smaller iPad in portrait, or in a language with longer names), BlueDive shows the last tabs as icons only — Documents first, then Marine Life, Equipment and Map as needed — so that the diver filter, Settings and iCloud buttons always stay reachable. The Dives tab always keeps its name.

On an iPhone Duo, when iOS moves the tab bar into a strip along the side of the screen, BlueDive keeps every tab's buttons together in one row at the top of the screen, so none of them is hidden in the system's overflow menu.

**On Mac:** the toolbar shows the diver filter, Settings and iCloud buttons at the left and the tab's own buttons at the right, with the tabs in the centre. See [BlueDive on Mac](BlueDive-on-Mac).

### The Search Bar ###

At the top of the dive list is a search bar, which is always shown (on Mac it is in the window's toolbar). As you type, the list narrows to only the dives that match your text. The search looks across many parts of each dive at once, so a single term can match a site name, a location, a buddy, a diver name, a country, a dive type, a tag, or a dive number. This makes it easy to find a dive even when you only remember one detail about it, such as a buddy's name or the country you were diving in.

#### Searching dive notes ####

The search can also look in each dive's notes. This is off by default; turn on **Settings → Dive Profile → Search dive notes** to include them. While it is on, the search field's placeholder lists "notes" among the things it searches. Notes are matched ignoring capitals and accents (for example "epave" finds "Épave" in a dive's notes), while the other fields still match accents exactly. With a large logbook, search results can take a moment longer to appear while notes are searched.

If nothing matches your search or your active filters, the list shows a **No dives found** message with a suggestion to try other keywords or modify the filters. When one or more filters are active, a **Clear filters** button appears beneath the message (labelled **Clear filters and diver** if a diver filter is also selected) so you can quickly return to the full list.

If a diver filter is the *only* reason the list is empty — no search text, no other filters — the list instead shows the diver's name directly (for example "No Dives for Anna") with a one-tap **Show All Divers** button. See [Filtering Dives](Filtering-Dives) for more on the diver filter.

### Filters and Sorting ###

The **Filters** button opens a panel where you can narrow the dive list and choose how it is sorted. You can filter by year, gas type, depth range (a minimum, a maximum, or both), minimum star rating, country, dive type, tag, and marine life. When filtering by marine life you can choose to match dives that include **any** of the selected species or **all** of them. Several of the filters can also be reversed, so you can just as easily show every dive *except* a chosen year, gas type, country, or dive type.

You can sort the list by date, depth, duration, or dive number, each in either direction — tap a sort option to select it, tap it again to reverse the order. Your chosen sort is remembered between launches. See [Filtering Dives](Filtering-Dives) for details. Changing the sort order away from the default also turns the Filters button orange, giving you an at-a-glance reminder that you are not looking at your logbook in its default order — though sort alone doesn't add to the button's filter-count badge.

### Reading the Dive List ###

Each row in the dive list summarizes a single dive at a glance:

- The **dive number** appears at the top left, along with a flag representing the dive's country.
- A **fish icon** appears beneath the flag when the dive has marine life sightings recorded.
- A **camera icon** appears beneath the flag when the dive has photos attached.
- The **site name** is shown as the row's title.
- A green badge shows the **dive duration**, and an orange badge shows the **surface interval** since the previous dive whenever there is one to display.
- The **location and country** are shown, with a small location-arrow icon when GPS coordinates are available.
- The **date and time** of the dive appear below the location.
- The **gases** used on the dive appear below the date, one per gas in tank order (for example "Trimix + Nitrox"). A dive with no tanks recorded shows no gas.
- The **maximum depth** is shown at the right side of the row, in your preferred units.

Touching a row opens the full details for that dive. Pressing and holding a row and choosing **Delete dive**, or swiping it to the left, lets you delete the dive after confirming.

**On Mac:** in a wide window each dive is shown on one line, with its values in aligned columns under a header that stays visible as you scroll, and the selected dive's profile can be previewed above the list. Right-click a row to delete it, or swipe with two fingers on a trackpad. See [BlueDive on Mac](BlueDive-on-Mac).

Swiping a row to the **right** reveals a blue **Move** action. Tapping it opens a **Move dive** sheet where you can reassign the dive to a different diver — pick an existing diver, type a new name, or choose **No diver** to leave it unassigned (the **Move** button stays disabled until you pick a different diver). If **Auto-update dive numbers** is turned on in Settings → Dive Sequence, BlueDive then recalculates surface intervals and dive numbers for both the diver the dive left and the diver it joined, so both logbooks stay accurate; with that setting off, the dive is simply reassigned.

### Dives Grouped by Diver ###

When the dives currently shown (after any search or filters) come from more than one distinct diver name and you have **not** selected a specific diver in the Diver filter, the dive list automatically splits into collapsible sections, one per diver. Each section is headed by the diver's name and can be expanded or collapsed by touching its header. Any dives that do not have a diver name assigned are gathered under a section named **Unknown Diver**. This depends on what's currently displayed, not simply how many divers exist in the app overall — for example, a search or filter that narrows the list down to a single diver's dives shows a flat list even if the app has several divers. Selecting a single diver in the Diver filter always shows a flat list too.

### Refreshing and Syncing ###

To make sure your dives are up to date across your devices, pull down on the dive list to refresh (on iPhone and iPad). This triggers an iCloud sync so any changes made on another device are brought in. Dives added or edited on another device also appear in the list on their own once iCloud has delivered them, without a refresh.

