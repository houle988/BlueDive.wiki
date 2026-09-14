# Explanation of the Main Screen #

The Main Screen of BlueDive is your home base. It shows your logbook of dives and gives you access to nearly everything else in the app through a set of buttons along the top, a search bar, and the tab bar at the bottom. This section provides an overview of the key components of the Main Screen.

The following two images show the Main Screen of BlueDive; the first image is from the iPhone version of the app (in Dark Mode) before any dives have been added to the app, while the second image is from the iPad version of the app (in Light Mode) with a bunch of dives added, from more than one diver.

<img width="375" height="667" alt="BlueDive: Main Screen No Dives (iPhone, Dark Mode)" src="https://github.com/user-attachments/assets/e004e44a-9953-4f4d-9715-2d43024af1f7" /> <img width="495" height="660" alt="BlueDive: Main Screen With Dives (iPad, Light Mode)" src="https://github.com/user-attachments/assets/fa05abbd-e03b-47a1-8612-be937f38108d" />

The image from the iPhone version of the app does not show the _Diver filter button_ because no divers have been added to the system yet. The _Diver filter button_ only shows up once there are two or more divers entered into the system.

### The Empty State ###

When you first install BlueDive and have not yet added any dives, the Main Screen shows a friendly waiting screen instead of a dive list. It displays a wave icon, the heading **Ready?**, and the message **Waiting for importing data…**. Once you add your first dive, either manually, from a Bluetooth dive computer, or by importing a file, the list of dives replaces this waiting screen automatically.

### Key Components of the Main Screen ###

The following images have numbered bubbles added to highlight the key components of the **Main Screen**, (Dark Mode is the iPhone view, Light Mode is the iPad view).

<img width="375" height="667" alt="BlueDive: Main Screen With Dives With Indicators (iPhone)" src="https://github.com/user-attachments/assets/f4f2a414-8359-40d5-80f7-6704c9de3026" /> <img width="495" height="660" alt="BlueDive: Main Screen With Dives With Indicators (iPad)" src="https://github.com/user-attachments/assets/45c71366-6886-4146-abb5-658bf4d891dd" />



1. **Divers filter button**: This button is only visible once more than one Diver has been added to the system (on a dive, on gear, on certifications, etc.). This button is available on most screens. Touching this button brings up the Diver filter options allowing you to select a **Specific Diver** (causes the icon to change to a single person with a check mark) or to **All Divers** (causes the icon to change to Multiple People).
1. **Settings**: touching this button brings up the **Settings Screen**. Refer to **Settings Screen** in the table of contents for more details.
1. **iCloud Sync Status**: this cloud icon is always visible. Its appearance reflects the current sync state: a grey slashed cloud when iCloud sync is turned off, a spinner while a sync is in progress, an orange exclamation-mark cloud when an error has occurred, a cyan check-mark cloud shortly after a successful sync, and a plain grey cloud otherwise. Touching this button opens the **iCloud Sync Status** sheet showing detailed upload, download, and setup state. See [iCloud Sync Status](iCloud-Sync-Status) for details.
1. **Dives**: touching this tab returns the view to the default view showing the list of dives included in the app.
1. **Map**: touching this tab switches the primary view to a map of the world showing where dives have taken place.
1. **Equipment**: touching this tab switches the primary view to a list of entered equipment, grouped by equipment type.
1. **Documents**: touching this tab switches the primary view to your **Documents** screen, which contains your certifications (grouped by organisation) and your diving insurance records.
1. **Add (+) menu**: touching this button opens a short menu for adding new dives. It offers **Add a dive (Manual)** to create a dive by hand, **Add a dive (Bluetooth)** to download dives from a connected dive computer, and **Import** to load dives from an XML or UDDF file.
1. **Filters**: touching this button opens the filter and sort options for the list of dives. When one or more filters are active, the button turns orange and shows a small badge with the number of active filters.
1. **More options menu**: touching this button (shown as three dots) opens a menu of additional actions. It always includes **Profile** to view and edit your diver profile, and four overview and reporting features: **Stats** for statistics and summary reports, **My Trips** for grouping your dives into trips, **Calendar** for a heat-map view of when you have dived, and **Marine Life** for a summary of the species you have logged. Once you have at least one dive, it also offers **Export All Dives to XML** and **Export All Dives to UDDF**. Once you have two or more dives, it also offers **Merge Dives** to combine two dives into one.
1. **Primary Area**: the main portion of the screen. It shows the list of dives when the **Dives** tab is selected, the world map with dive locations marked when **Map** is selected, the list of entered equipment when **Equipment** is selected, and your certifications and insurance records when **Documents** is selected.

### The Search Bar ###

At the top of the dive list is a search bar. As you type, the list narrows to only the dives that match your text. The search looks across many parts of each dive at once, so a single term can match a site name, a location, a buddy, a diver name, a country, a dive type, a tag, or a dive number. This makes it easy to find a dive even when you only remember one detail about it, such as a buddy's name or the country you were diving in.

If nothing matches your search or your active filters, the list shows a **No dives found** message with a suggestion to try other keywords or modify the filters. When one or more filters are active, a **Clear filters** button appears beneath the message so you can quickly return to the full list.

### Filters and Sorting ###

The **Filters** button opens a panel where you can narrow the dive list and choose how it is sorted. You can filter by year, gas type, depth range (a minimum, a maximum, or both), minimum star rating, country, dive type, tag, and marine life. When filtering by marine life you can choose to match dives that include **any** of the selected species or **all** of them. Several of the filters can also be reversed, so you can just as easily show every dive *except* a chosen year, gas type, country, or dive type.

You can sort the list by date (newest or oldest first), by depth (deepest first), by duration (longest first), or by dive number (highest or lowest first). Changing the sort order alone does not affect the Filters button — it only turns orange and shows a badge when one or more filters are active, giving you an at-a-glance reminder that you are not looking at your full logbook.

### Reading the Dive List ###

Each row in the dive list summarizes a single dive at a glance:

- The **dive number** appears at the top left, along with a flag representing the dive's country.
- A **fish icon** appears beneath the flag when the dive has marine life sightings recorded.
- A **camera icon** appears beneath the flag when the dive has photos attached.
- The **site name** is shown as the row's title.
- A green badge shows the **dive duration**, and an orange badge shows the **surface interval** since the previous dive whenever there is one to display.
- The **location and country** are shown, with a small pin icon when GPS coordinates are available.
- The **date and time** of the dive appear below the location.
- The **maximum depth** is shown at the right side of the row, in your preferred units.

Touching a row opens the full details for that dive. Pressing and holding a row, or swiping it to the left, lets you delete the dive after confirming.

Swiping a row to the **right** reveals a blue **Move** action. Tapping it opens a **Move dive** sheet where you can reassign the dive to a different diver — pick an existing diver, type a new name, or choose **No diver** to leave it unassigned (the **Move** button stays disabled until you pick a different diver). If **Auto-update dive numbers** is turned on in Settings → Dive Sequence, BlueDive then recalculates surface intervals and dive numbers for both the diver the dive left and the diver it joined, so both logbooks stay accurate; with that setting off, the dive is simply reassigned.

### Dives Grouped by Diver ###

When you have more than one diver in the app and you have **not** selected a specific diver in the Diver filter, the dive list automatically splits into collapsible sections, one per diver. Each section is headed by the diver's name and can be expanded or collapsed by touching its header. Any dives that do not have a diver name assigned are gathered under a section named **Unknown Diver**. Selecting a single diver in the Diver filter, or having only one diver in the app, shows a single flat list instead.

### Refreshing and Syncing ###

To make sure your dives are up to date across your devices, pull down on the dive list to refresh. This triggers an iCloud sync so any changes made on another device are brought in.

### Calculators Menu (Optional) ###

BlueDive includes an optional set of dive-planning calculators. When you turn on the calculators menu in Settings, an extra menu (shown as a wrench-and-screwdriver icon) appears at the top of the Main Screen. It offers three tools: **Minimum Gas**, **Gas Density**, and **Best Mix**. If you do not use these calculators, you can leave the menu turned off to keep the toolbar simple.
