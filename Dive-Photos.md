# Dive Photos

BlueDive can keep the photos you took underwater with the dive they belong to. Each photo is stored unchanged, with a thumbnail, and BlueDive reads the capture time and the descriptive text (title, caption and keywords) your camera or photo editor saved in the file. Photos taken during a dive appear on its profile chart at the moment they were taken, and species named in a photo's keywords can be linked to your [species catalogue](Species-Catalogue-and-iNaturalist).

There is no limit to the number of photos per dive, but BlueDive is not a photo album: keep each dive to its most relevant shots. Large collections take more storage and may slow down iCloud sync.

## The Photos tab

Open a dive and select the **Photos** tab (pink, between **Equipment** and **Marine Life**). The **Photos** card shows the dive's photos as a grid of thumbnails, with the names of the species linked to each photo underneath. If the dive has none yet, the card shows "No photo."

- Tap a photo to open it in the [full-size viewer](#the-full-size-viewer).
- Tap the **minus** button, or press and hold a photo, to enter editing mode, then tap the red minus badge on a photo to remove it. BlueDive asks you to confirm ("Remove this photo from the dive?").
- The **Edit** button shows "Editing Not Available" on this tab: photos are added and removed with the card's own buttons.

When you open a dive synced from another device, a thumbnail can briefly show as a grey placeholder until it finishes downloading from iCloud.

## Adding photos to a dive

Tap the **plus** button on the Photos card and choose:

- **Apple Photos** to pick from your photo library, or
- **Import from Files** to select image files.

You can select as many photos as you like. The original files are copied as they are (no conversion), and a photo that is already in BlueDive is not added a second time. When the import finishes, a **Photos Imported** summary lists how many photos were imported, updated, moved from another dive, already in BlueDive, skipped as older versions, skipped by you, or could not be read or saved.

Photos added from a dive always go to that dive. A photo whose capture time falls outside the dive is kept but is not placed on the profile; the viewer says so ("Taken on …, outside this dive: not shown on the profile."). A file with no capture time shows "No capture time in the file: not shown on the profile."

While another photo task is still running on the same dive (an import or a conversion), the card shows "Waiting for another photo task to finish…" and continues as soon as it can.

## Importing many photos at once

To sort a whole card or folder of photos into your logbook in one go, go to the **Dives** tab, tap the **plus** button, and choose **Import Photos** (shown once you have at least one dive).

1. Tap **Choose Photos or a Folder…** and select image files or folders. Folders are searched, subfolders included.
2. BlueDive reads every photo and matches it to the dive it was taken during: a photo is matched only when its capture time falls between the dive's start and its end (the last point of the recorded profile, or the dive's duration when it has no profile).
3. Review the result before anything is imported:
   - **Camera Clock Correction** — if the camera clock was not set to the same time as your dive computer, adjust **Hours** and **Minutes** here. The correction is added to every photo's capture time before matching (for example +1 h if the camera was an hour behind), and the matches update as you change it.
   - **Matched** — photos taken during exactly one dive, with that dive shown under each photo.
   - **Several Dives Match** — photos taken during more than one logged dive (for example two divers' dives at the same time). Choose the dive for each photo, or **Skip**. When a diver is selected in the dive list, that diver's dive is preferred.
   - **Not Matched** — photos that will be skipped, with the reason: "No dive at this time", "No capture time in the file" or "Not a readable image". You can still add them to a dive from its Photos tab.
4. Tap **Import**.

A summary then lists the photos **Imported**, **Updated**, **Moved from another dive**, **Already in BlueDive**, **Older than the copy in BlueDive**, **Skipped**, and any that **Could not be read**, **Could not be saved**, or belonged to a dive deleted before its photos were imported (**Dive deleted before the import**).

The camera clock correction never changes a photo's recorded capture time: it is kept separately and only shifts where the photo appears on the profile.

When you record a dive's import time zone, or run **Review Older Dive Times**, BlueDive may ask **Move the photos with the dive?**: **Move Photos with the Dive** adjusts the photos' camera clock correction so they stay at their place on the profile. See [Dive Times & Time Zones](Dive-Times-and-Time-Zones).

## Photos already in BlueDive (re-importing)

If you re-import photos — for example after editing and re-exporting them from Lightroom or another editor — BlueDive recognizes them instead of creating duplicates:

- An identical file is counted as **Already in BlueDive**.
- A file taken at the same moment, on the same dive, with the same file name is treated as a new version of the same photo: a newer version replaces the stored copy automatically, and an older one is skipped.
- When BlueDive cannot be sure, it asks. In **Import Photos** this is the **Already in BlueDive?** step; from a dive's Photos card it is the **Photos Already in BlueDive** sheet. Each file shows its thumbnail, capture time and the reason it is being asked about — for example "A photo taken at the same time has another file name.", "Several photos were taken at the same time.", "The same file is already on another dive." or "This photo is already on this dive with another camera clock correction."

For each file you can choose:

- **Update** — replaces the stored photo with the file and keeps its species links. The photo is also placed on the dive the file is being imported into, so a photo stored on another dive moves to it. In **Import Photos**, the photo also takes this import's camera clock correction; adding photos from a dive's Photos card never changes a stored correction. An extra line under the reason tells you when Update moves the photo to another dive or applies the new clock correction.
- **Keep both** — adds the file as a new photo. It is not offered when the identical file is already on the same dive with another camera clock correction.
- **Skip** — leaves the file out.

**Keep both** is selected by default, except for files identical to one already in BlueDive, which start on **Skip**. Use **Set all to…** to give every file the same answer, then tap **Continue**. The files on your device are never changed.

This makes it easy to fix a wrong camera clock after the fact: import the same photos again with the right correction and choose **Update**.

## Species found in photos

BlueDive reads the species named in a photo's keywords, caption and title. After an import, if any are found, the summary (or a **Species in Photos** sheet after adding photos to a dive) lists each name with what BlueDive proposes to do — **Link to** an existing catalogue species, or create a **New species**.

- Each proposal has a switch. Only the links you switch on are made. A new species starts switched on only when its scientific name is clear.
- A scientific name found alone in a keyword is listed switched off, with the note "Unconfirmed name: found alone in a keyword". If you switch it on, the species is created with that name as its common name; when [iNaturalist lookups](Species-Catalogue-and-iNaturalist#inaturalist) are on and iNaturalist finds an exact match, the scientific name is filled in afterwards.
- **Also add the species to each photo's dive** (on by default) also records a sighting on the dive when the dive does not list the species yet.
- Tap **Done** (after Import Photos) or **Link** (after adding photos to a dive) to make the links, or **Skip** to leave without linking. The photos stay imported either way, and the photo files themselves are never changed.

For the most reliable results, write species keywords as "Common name (Scientific name)", for example "Spotfin butterflyfish (Chaetodon ocellatus)". The reverse order ("Chaetodon ocellatus (Spotfin butterflyfish)") also works, as do Lightroom-style keyword hierarchies where the photo also carries the genus and a family or order keyword. Place and gear keywords such as "Cozumel (Palancar reef)" are not mistaken for species.

A short word written before the common name in a caption — "A", "An", "The", "Un", "Une", "Le", "La", "Les", "Der", "Die", "Das", "Ein", "Eine", "De", "Het" or "Een" — is left out, so "A green sea turtle (Chelonia mydas)" matches your existing **green sea turtle** species. When BlueDive is in Norwegian, "en", "ei" and "et" are also left out, and in Spanish, "el", "los", "las" and "una".

You can also scan the photos already in your logbook at any time with **Find Species in Photos** on the Marine Life tab — see [Species Catalogue & iNaturalist](Species-Catalogue-and-iNaturalist#finding-species-in-your-photos).

## The full-size viewer

Tap a photo in a dive's Photos tab, a photo marker on the profile, or a photo in a species' **Photos** tab to open the full-size viewer.

- Tap the photo to open it in [Quick Look](#zooming-with-quick-look) and zoom in.
- Swipe left or right to move between photos. When there is more than one photo, the **Previous Photo** and **Next Photo** buttons at the bottom also move between them, with a counter showing your position (for example "3 / 12"). Opened from a marker on the profile, the viewer moves only between the photos placed on the profile.
- The species linked to the photo are listed at the bottom. Tap a species name to open its species page inside the viewer; **Back** returns to the same photo. (When you opened the viewer from a species' own page, that species is shown as plain text.)
- Tap the **fish** button to open **Species on This Photo**, where you can remove the species linked to the photo or add one from your catalogue (or add a new one with **Add "…" to the catalogue**). **Also add the species to this photo's dive** is on by default. Removing a species from the photo does not remove it from the dive's marine life.
- **Save As** saves or shares the original file. It is unavailable while the original is still downloading from iCloud.
- The **trash** button removes the photo from the dive, after a confirmation. It is not shown when the viewer was opened from a species page.
- When the viewer is opened from a dive's Photos tab, a note under the photo tells you when it is not shown on the profile, and why.

**On Mac:** **Save As** opens a save panel, you can also swipe between photos with the trackpad, and Escape closes the viewer — including from a species page opened from a photo.

### Zooming with Quick Look

To look at a photo more closely, tap it (click it on Mac) in the full-size viewer. It opens in Quick Look, from a dive's Photos tab, a photo marker on the profile, or a species' **Photos** tab alike:

- **On iPhone and iPad**, the photo opens full screen: pinch or double-tap to zoom.
- **On Mac**, the photo opens in a resizable Quick Look window: zoom with a trackpad pinch, ⌥-scroll, or ⌘+ and ⌘−, and use **Open with Preview** to open it in Preview.

Quick Look shows the original file, unchanged. It is not available while the original is still downloading from iCloud. The first photo opened after launching BlueDive can take a second or two to appear. Quick Look's own buttons and menus follow your device's system language, not the language chosen in BlueDive.

To open the photo, BlueDive keeps a temporary copy of it; **Settings → Data Management → Delete temporary files** removes these copies.

## Photos on the dive profile

Each photo taken during the dive appears on the profile chart at the moment it was taken, at the depth recorded by your dive computer. Tap a thumbnail to open the photo. The **Photos** chip above the chart shows or hides the markers; it is dimmed when the dive has no photo placed on the profile.

The chip and **Settings → Dive Profile → Show photos on the profile** (on by default) are the same setting, so changing one changes the other.

## A photo missing from its dive

If a photo you added doesn't appear on its dive, and importing it again says it's already in BlueDive, go to **Settings → Data Management → Repair photos**. It puts photos that lost their dive link back on their dive. See [Repair photos](Data-Backup-iCloud-Sync#repair-photos).

## Photos from earlier versions

Photos added with versions of BlueDive before 2.0 were stored in an older format that has no capture time, so they cannot appear on the profile. Nothing is converted automatically. To convert them:

- **One dive:** the Photos card shows "Some photos use the previous storage format…" with a **Convert** button.
- **Every dive:** go to **Settings → Data Management → Convert photos**. All dives are checked, which can take a while with many photos; keep BlueDive open until it finishes.

Each photo then gets its own thumbnail and its capture time, and photos taken during a dive appear on its profile. The images themselves are not changed.

## Related pages
- [Species Catalogue & iNaturalist](Species-Catalogue-and-iNaturalist)
- [Marine Life Log](Marine-Life-Log)
- [Dive Detail — Overview Tab](Dive-Detail-Overview-Tab)
- [Backing Up & Restoring Your Data & iCloud Sync](Data-Backup-iCloud-Sync)
- [Settings Overview](Settings-Overview)
