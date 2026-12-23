# Species Catalogue & iNaturalist

The **Marine Life** tab is your species catalogue: every critter you have recorded, each with its own page showing where and when you saw it, your photos of it, a map of the sites, and your notes. The marine life you log on each dive comes from this catalogue (see [Marine Life Log](Marine-Life-Log)). If you want, BlueDive can also fill in a species' classification, common names, a Wikipedia summary and a photo from [iNaturalist](https://www.inaturalist.org).

## The Marine Life tab

Select **Marine Life** in the tab bar (between **Equipment** and **Documents**).

### Statistics

A row of chips at the top sums up your marine life logging:

- **Species Seen** — the number of species recorded on your dives. Catalogue species you have never recorded on a dive are not counted; they are listed (with 0 dives) while no diver is selected.
- **Sightings** — the total number of sightings recorded.
- **Dives** — the number of dives with at least one sighting.

These totals, like the rest of the tab, follow the diver selected with the diver filter, and they stay current while the tab is open, including changes made on another device through iCloud.

### The species list

Each row shows the species' image (or a fish symbol), its name, its scientific name, the number of dives you saw it on and the month you last saw it (the month of that dive's date as your dive computer recorded it), and a summary of the quantities you recorded (for example "3× Abundant · 1× Few"). A badge on the trailing side repeats the dive count.

Species are ordered so the ones you've seen on the most dives come first. When two species were seen on the same number of dives, the one with more sightings ranks higher, and ties beyond that are broken alphabetically.

A species linked to iNaturalist under a former scientific name shows "Current name: …" under the scientific name.

With **Settings → Appearance & Language → Wide species photos** on (the default), species images are shown in a wider 3:2 format, in the list and on the species pages; turn it off for square images. Photos taller than they are wide are cropped at the top and bottom in the 3:2 format. This changes only how images are shown: the stored image is not changed, and turning the setting off shows the same image as a square again. Species without an image get a placeholder of the same shape, so the rows stay aligned. The marine life cards on a dive's **Marine Life** tab are not affected.

Sightings whose name is not in the catalogue yet (for example sightings imported from another app or recorded with an earlier version) are listed under their recorded name, marked **Not in the catalogue**. See [Sightings not in the catalogue](#sightings-not-in-the-catalogue).

Tap a species to open its [species page](#species-pages) in a sheet.

**On Mac, and on iPad in a wide window:** each species fits on one line with aligned columns (**Name**, **Scientific Name**, **Last Seen**, **Quantities**, **Dives**) and a column header at the top of the list. When the window narrows, the rows switch back to the stacked layout.

### Searching

Use the search field ("Search marine life…") to narrow the list. The search looks in the common name, the scientific name, the current iNaturalist name, the other names, the iNaturalist common names, the names its sightings were recorded under, and the category of each species. If nothing matches, the tab shows "No matches" with "Try other keywords or modify the filters." — and a **Clear filters** button when filters are on.

### Filtering

Tap the **filter** button in the toolbar (between **plus** and **…**) to open the **Filters & Display** sheet. The button turns orange and shows a count while filters are on. The sheet holds the **Group by Category** switch (see [Grouping by category](#grouping-by-category)), then the filters:

- **Not Linked to iNaturalist** — only species with no iNaturalist link (shown only when iNaturalist lookups are on).
- **Former Scientific Name** — only species linked through a former scientific name (shown only when at least one species has one).
- **Category** — a menu of the categories used in your catalogue (shown when at least one species has a category).
- **Class**, **Order**, **Family** and **Genus** — a menu per rank of the iNaturalist groups of your species linked to iNaturalist (a rank is shown when at least one species has a group in it). Only one group can be chosen at a time: choosing one in a rank replaces a group chosen in another rank, whose menu returns to **All**. The menus list only the groups of the species the **Category** filter keeps.

Each menu shows its current value: **All** in grey when it is not set, the value in colour once set. Once **Category** or a group is set, an **Include** / **Exclude** switch appears under its row:

- **Include** (the default) shows only the species in that category or group.
- **Exclude** shows every species outside it, and the menu reads "Not …" in orange. Excluding a category keeps species with no category; excluding a group keeps species with no iNaturalist classification and sightings not in the catalogue.

Setting a filter back to **All**, or clearing it, returns it to **Include**. Changing the **Category** filter (or its Include/Exclude) clears a group filter that no longer has any matching species.

When any filter is on, a **Reset** button at the top of the sheet clears them all (for example "Reset 2 filters"), and **Clear filters** appears under "No matches" when no species is left. If there is nothing to filter by yet, the sheet shows "No filters available" — give species a category, or link them to iNaturalist, to filter them here.

When a group filter is on, a green banner above the list names it, with the group's common name when iNaturalist provides one (for example "Family: Pomacentridae (Damselfishes)"), or "Not Family: …" while the group is excluded. The group menus in the **Filters & Display** sheet are labelled the same way. Tap **View Dives** to switch to the **Dives** tab showing only the dives with a species of that group (not offered while the group is excluded), or the ✕ to clear the group filter.

Lists in the **Filters & Display** sheet are taken when the sheet opens: groups or common names found by an iNaturalist lookup while it is open appear the next time you open it.

Filters stay on when you switch to another tab and back, but they are not saved: they are cleared when you quit BlueDive.

### Grouping by category

Turn on **Group by Category** in the **Filters & Display** sheet to show the species in one section per category, each headed by the category's name and its number of species. The built-in categories come first, in their usual order, then your own categories, then **Other**, and last **No Category** (species without a category, and sightings not in the catalogue). Within each section the species keep the list's order, and the search and filters work as usual. Each section can be collapsed and expanded; starting a search opens every collapsed section, so no match is hidden.

Grouping is a display option, not a filter: it is not counted on the filter button, and **Reset** leaves it on. While the list is grouped and no filter is on, the filter button is orange without a number.

How the list starts when you open the tab is set in **Settings → Appearance & Language → Group by Category**: **Off**, **On** or **Last Used** (the default), which keeps the choice you last made in the sheet, and starts off until you have turned it on once. See [Appearance & Language](Appearance-and-Language#group-by-category).

### Deleting a species

Swipe a catalogue species to the left and tap **Delete**, or open its page and choose **…** → **Delete Species**. The species is removed from the catalogue, and its photos stay on their dives.

- **A species without sightings** is deleted after a single **Delete**.
- **A species with sightings** offers two choices. The message gives the number of sightings and dives; while a diver is selected with the diver filter, it adds how many of them are on other divers' dives ("Including … on other divers' dives.").
  - **Delete Species and Sightings** also removes its sightings from their dives, on every diver's dives.
  - **Delete Species Only** keeps the sightings on their dives, with the names they were recorded with.

Rows marked **Not in the catalogue** can be swiped too (or use **Delete Sightings…** on their page, see [Sightings not in the catalogue](#sightings-not-in-the-catalogue)): this deletes the sightings recorded under that name on the selected diver's dives, or every diver's under **All Divers**. Other divers' sightings recorded under that name are kept.

**Deleting sightings cannot be undone.** If you are not sure, back up your logbook first (**Settings → Data Management → Backup database**).

### The … menu

- **Build Catalogue from Sightings** — creates catalogue species from the names of the sightings not in the catalogue yet, and links those sightings. See [Sightings not in the catalogue](#sightings-not-in-the-catalogue).
- **Find Species in Photos** — see [Finding species in your photos](#finding-species-in-your-photos).
- **Export Catalogue** and **Import Catalogue…** — see [Exporting and importing the catalogue](#exporting-and-importing-the-catalogue).

### Empty states

Until you record marine life or add a species to the catalogue, the tab shows "No marine life recorded". If the selected diver has no dives, the tab names them directly (for example "No Dives for Anna"). When the search or the filters leave no species, "No matches" replaces the list, and the statistics chips and banners are hidden until something matches again.

## Species pages

A species page opens in a sheet from the Marine Life tab or from a sighting on a dive's **Marine Life** tab. From a species name in the photo viewer, it opens inside the viewer.

At the top you'll find the species' image (in 3:2 or square, depending on **Wide species photos**), its name, its other names, its scientific name (with "Current name: …" when it was linked through a former name), its category, and its average size.

The other names are the species' **Other Names** from **Edit Species**, shown in grey and in parentheses between the name and the scientific name, separated by commas, in the order they were saved. A name that is the same as the displayed name or the scientific name (ignoring capitals) is not repeated, and species without other names look as before. iNaturalist's other common names are listed separately, in the **Classification** card ("Also known as: …"). A photo from iNaturalist shows its author's credit and licence under it.

The page has four sections:

- **Overview** — three figures for this species:
  - **Dives** — the number of dives you saw it on (several sightings on one dive count once).
  - **Avg. Depth** — the mean of those dives' average depths (dives without an average depth are left out).
  - **Avg. Temp.** — the mean water temperature of those dives (dives without one are left out).

  Then the iNaturalist **Classification** card (or, while iNaturalist lookups are on, a **Not linked to iNaturalist** card with **Look Up on iNaturalist**), and **Encounters**: every dive on which you saw it, with the dive number, date, site and location, maximum depth and water temperature. Tap a dive to open it on its **Marine Life** tab.
- **Photos** — every photo linked to this species. Tap one to open the [full-size viewer](Dive-Photos#the-full-size-viewer). With a diver selected, only the photos from that diver's dives are shown ("No photo of this species on this diver's dives." when there are none).
- **Distribution** — a map with a pin for each dive site where you saw it (dives with GPS coordinates only).
- **Notes** — your notes about the species.

The Overview figures, Encounters, Photos and Distribution follow the diver selected with the diver filter.

When the page is opened from the Marine Life tab and the species has at least one encounter, **View Dives with This Critter** closes it and switches to the **Dives** tab showing only the dives where you saw the species.

The toolbar has the **pencil** button (**Edit Species**) and a **…** menu with **Look Up on iNaturalist** (when lookups are on), **Merge Into Another Species…** and **Delete Species** (see [Deleting a species](#deleting-a-species)).

### Merging species

If the same critter ended up in the catalogue twice (for example under two different names), open the one to remove and choose **…** → **Merge Into Another Species…**, then pick the species to keep and confirm. The sightings and photos move to the kept species, which also keeps the merged species' names as other names and takes any details it is missing (such as its image), and the merged species is deleted.

## Adding and editing species

Tap the **plus** button on the Marine Life tab (**Add Species**) to create a species, or the **pencil** button on a species page to edit one. The form has:

- **Featured Image** — a preview of the image (in the same 3:2 or square format as the species page), a **Choose Image** menu (**Change Image** once the species has one) and, when there is an image, **Remove Image**. See [Choosing the image](#choosing-the-image).
- **Names** — **Common Name** and **Scientific Name**. When another species already has the name, BlueDive tells you so and **Save** is unavailable. When you rename a species, its former common name is kept in **Other Names**.
- **Other Names** — other names the species is known by. They are used to recognize sightings and photo keywords written differently. A name another species already uses cannot be added. Removing one does not change any sighting.
- **Category** — **None**, a built-in category (**Fish**, **Shark & Ray**, **Crustacean**, **Mollusc**, **Cnidarian (Coral, Anemone, Jellyfish)**, **Echinoderm**, **Reptile**, **Marine Mammal**, **Plant & Algae**, **Sponge**, **Worm**, **Other**), one of your own, or **New Category…**.
- **Average Size** — a value in **cm** or **in** (a new species starts in inches when your depth unit is feet, in centimetres otherwise). On the species page it is shown in inches when your depth unit is feet, and in centimetres otherwise.
- **Notes**.

When you save, sightings not in the catalogue that were recorded under one of the species' new names are linked to it (their names are not changed).

### Choosing the image

The **Choose Image** / **Change Image** menu offers:

- **Apple Photos** — pick an image from your photo library.
- **Import from Files** — choose an image file.
- **BlueDive Photos** (existing species only) — opens **Choose a Photo**, listing the dive photos already in BlueDive: first **Photos of This Species**, then **Other Photos from These Dives** (the other photos of the dives where you saw it). With a diver selected, only that diver's dives' photos are offered. A photo whose original is still downloading from iCloud is dimmed with a cloud badge and can't be chosen yet.

BlueDive stores a copy of the chosen image reduced to 512 pixels, which keeps the catalogue small; the original is only read and stays where it was (in Photos, in Files, or on its dive). Images chosen before version 2.1 are not changed. While a picked image loads, the preview is dimmed under a spinner and **Save**, **Change Image** and **Remove Image** are unavailable.

When iNaturalist lookups are on, the new-species form also offers **Look Up on iNaturalist**. Choosing a taxon:

- sets the scientific name to the taxon's name,
- fills in the common name when it is empty; when you typed one and **Use iNaturalist common names** is on, iNaturalist's common name replaces it and the name you typed moves to **Other Names** (you can still change this before saving),
- fills in the category suggested by the taxon's classification when none is chosen; picking another result replaces the category the previous pick filled in, unless you changed it meanwhile,
- shows "Will be linked to …", and links the species when you save.

Tap the ✕ beside it (**Don't Link**) to decline; BlueDive then does not link that species automatically, but you can still look it up from its page. Removing the pick (with **Don't Link**, or by typing another scientific name) also empties the category it filled in, unless you changed it meanwhile.

**Look Up on iNaturalist** is unavailable (dimmed) while there is no name to search, or while the name you typed is already another species' name.

Species can also be created from a dive's **Marine Life Seen** sheet, from **Add "…" to the catalogue** in a sighting's **Link to Species** or **Change Species** sheet, from a photo's **Species on This Photo** sheet, after a photo import, from **Add to Catalogue** on a **Not in the catalogue** row, or with **Build Catalogue from Sightings**.

## iNaturalist

iNaturalist lookups are **off by default**. BlueDive asks once whether to turn them on ("Look up species on iNaturalist?"), and you can change it at any time in **Settings → Online Services → Look up species on iNaturalist**. When a species is created, edited or looked up, only the species name is sent to iNaturalist. When common names are fetched for species already linked, only the species' iNaturalist number and the language are sent. Requests identify only the app and its version ("BlueDive/<version>" with the project's address), with no user or device information.

A species linked to iNaturalist receives:

- its **Classification** (kingdom to species), with the common names of each group,
- its common names (other ones are listed as "Also known as: …"),
- a category suggested from its classification, if the species has none,
- a Wikipedia summary, with **View on iNaturalist** and **Wikipedia** links,
- a photo, if the species has no image yet. Only openly licensed (Creative Commons or public-domain) photos are used, and each is shown with its author's credit and licence.

### Linking a species

- **By hand:** on a species page, tap **Look Up on iNaturalist** (in the **…** menu, or on the **Not linked to iNaturalist** card). The search runs as soon as the sheet opens, starting from the scientific name, else the common name; you can change it and tap **Search**. Results show the photo that would be stored, the common name and the rank — a result found through a former scientific name shows "Formerly …". Tap the matching taxon to link it. You can also look up a species that is already linked, to refresh it or link it to another taxon; with **Use iNaturalist common names** on, iNaturalist's common name then becomes its name too (see [Online Services settings](#online-services-settings)). When you link it to another taxon, a category the previous taxon suggested is replaced by the new taxon's suggestion (or emptied when the new taxon suggests none); a category you chose yourself, or one of your own categories, is kept.
- **Automatically:** when lookups are on, new species with a scientific name are looked up in the background (from the species form, a dive's marine life, a photo's species, photo keywords, **Build Catalogue from Sightings** or a catalogue import). Only an exact scientific-name match is used. A new species with only a common name is looked up automatically only when that name is written like a scientific name (for example "Octopus vulgaris"); its scientific name is then filled in from an exact match. Look up other species from their page.

### Former scientific names

Keyword libraries and older logbooks often use a name that has since changed (for example *Gobiusculus flavescens*, now *Pomatoschistus flavescens*). Automatic lookups link such a species to its current taxon, but only when iNaturalist itself confirms the rename. The name you wrote is kept, and the current one appears as "Current name: …" on the species page and in the Marine Life list. Use the **Former Scientific Name** filter to find these species.

### Online Services settings

In **Settings → Online Services** (available while **Look up species on iNaturalist** is on):

- **Common names language** — **App language** (default) or a fixed language for the common names fetched from iNaturalist and shown for linked species.
- **Use iNaturalist common names** (on by default) — when a species is linked, or looked up again from its page, iNaturalist's common name (in your common names language, else English) becomes its name and the name it had is kept in **Other Names**. On a species already linked, this is skipped when iNaturalist's name is already one of its **Other Names**: to keep your own name after a lookup changed it, rename the species back in **Edit Species** — iNaturalist's name then moves to **Other Names**, and later lookups leave your name alone. The name is also kept when another species already has iNaturalist's name. When off, species keep the names they were given. A common name you correct yourself (even only its capitals) is always shown as you typed it; the **Edit Species** form tells you when the name shown is iNaturalist's.
- **Use another Creative Commons photo** (on by default) — when a species' main iNaturalist photo can't be used (all rights reserved), its first Creative Commons photo is used instead.
- **Update Species from iNaturalist** opens the **Update Species** page:
  - **Update Species** looks up every species with a scientific name that is not linked and has not been looked up yet (exact matches, or a former name iNaturalist confirms).
  - **Species Not Found** with **Look Up Again** looks again for the species iNaturalist did not find, in case their scientific name has changed (including species whose common name is written like a scientific name). Species you chose not to link stay unlinked.
  - **Fetch Common Names in …** with **Fetch Names** fetches the common name in your common-names language for species already linked.

Requests are sent one per second. You can stop a run at any time; it also stops when you leave the page, or on iPhone and iPad when BlueDive goes to the background. Start it again to continue. iNaturalist is credited in **Settings → About BlueDive → Acknowledgements**.

## Sightings not in the catalogue

Sightings imported from another app, or recorded before the catalogue existed, keep the name they were recorded with. While some exist in the dives shown, a banner at the top of the Marine Life tab says how many names are not in the catalogue, with **Add to Catalogue…**.

- **Add to Catalogue…** (or **…** → **Build Catalogue from Sightings**) tells you how many sightings will be linked and how many species will be created, then does it with **Build**. Only the selected diver's names are converted, and each name is linked on all dives. Sighting names are not changed.
- Tap a **Not in the catalogue** row to see the dives with that name, and choose **Add to Catalogue** to create a species from it, or **Link to an Existing Species…** to attach the sightings to a species you already have (the species keeps the name as another name). **Delete Sightings…** removes the sightings recorded under that name from the dives listed (see [Deleting a species](#deleting-a-species)).

You can also link sightings one name at a time from a dive — see [Marine Life Log](Marine-Life-Log#sightings-not-in-the-catalogue).

## Finding species in your photos

**…** → **Find Species in Photos** scans the keywords, captions and titles of the photos in your logbook (for the selected diver) and proposes species to link, in the **Species in Photos** sheet. Only the links you switch on are made, and new species start switched off. **Also add the species to each photo's dive** adds a sighting to the dive when it does not list the species yet. Tap **Link** to apply. If nothing new is found, BlueDive says so ("No New Species Found").

See [Dive Photos](Dive-Photos#species-found-in-photos) for the keyword formats BlueDive recognizes.

## Exporting and importing the catalogue

You can save the whole catalogue to a file, to back it up, move it to another device or share it without iCloud.

- **…** → **Export Catalogue** → **Without Images…** or **With Images…** saves every species to a `BlueDive_Species_yyyy-MM-dd.bluedive` file. Including images makes the file larger. (Unavailable while the catalogue is empty.)
- **…** → **Import Catalogue…** reads a species file and shows a preview of the new species and the duplicates before anything is added. Species already in your catalogue (the same species, or one known by any of the same names) are skipped, never overwritten. If every species in the file is already in your catalogue, BlueDive says so ("Nothing to Import") instead of showing the preview. Each new species is linked to the matching sightings that are not in the catalogue yet. A summary reports the species imported and the sightings linked.

Opening a species file from Finder, Files, AirDrop or Mail switches to the Marine Life tab and starts the same import. When iNaturalist lookups are on, imported species with a scientific name but no iNaturalist link are looked up afterwards.

BlueDive dive exports also carry the species their sightings are linked to; see [Importing Dives From a File](Importing-Dives-From-File) for the **Import Species** option.

### Coming from MacDive

The [MacDive-to-BlueDive migration script](Migrating-From-MacDive) carries MacDive's critters into BlueDive as catalogue species — name, species, category, size, notes and picture — with every sighting linked to its species. It can also export the whole critter catalogue as a species file to import with **Import Catalogue…**.

## Related pages
- [Marine Life Log](Marine-Life-Log)
- [Dive Photos](Dive-Photos)
- [Filtering Dives](Filtering-Dives)
- [Settings Overview](Settings-Overview)
- [Online Weather](Online-Weather)
