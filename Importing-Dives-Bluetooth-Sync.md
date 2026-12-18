# Importing Dives via Bluetooth Sync

BlueDive can connect directly to a supported dive computer over Bluetooth (BLE) and download dives without a cable, on iPhone, iPad and Mac.

**On Mac:** the sync uses your Mac's built-in Bluetooth and works the same way as on iPhone and iPad; the few differences are noted below and on [BlueDive on Mac](BlueDive-on-Mac).

## Starting a sync
On the **Dives** tab, tap **+** → **Add a dive (Bluetooth)**.

Make sure your dive computer is turned on and in Bluetooth transfer mode before scanning.

## The Sync screen

When the screen opens it does not scan automatically. Instead it shows your previously synced computers first, so you can reconnect with a single tap.

### Known Dive Computers
Any computer you've synced before appears under **Known Dive Computers**, showing its name, serial number (the way the computer shows it, for example in decimal on Scubapro, Suunto EON Steel, Halcyon and Oceanic/Aqualung computers; see [Serial numbers](Supported-Dive-Computers#serial-numbers)), the diver's name (when known), and when it was last synced with a new dive to download (a sync that finds nothing new doesn't update this; for a [backup dive computer](#backup-dive-computers), when its last session ended without a clock error). Tap a device to connect to it directly. BlueDive first tries to reconnect using the exact Bluetooth pairing it remembers; if that pairing is no longer available, it automatically searches for the device and connects as soon as it appears.

To change a computer's model, its sync fingerprint, or whether it is a backup, swipe right on it (on a Mac, swipe right with two fingers on the trackpad) or use its context menu and choose **Edit**. This opens the **Edit Dive Computer** sheet, also reachable from **Settings → Bluetooth Import → Sync Fingerprints** (see [Editing a dive computer](Dive-Computer-Sync-Fingerprints#editing-a-dive-computer)). A computer marked as a backup shows a **Backup** badge (see [Backup dive computers](#backup-dive-computers)).

To remove a computer from this list, swipe left on it (on a Mac, swipe left with two fingers on the trackpad) or use its context menu and choose **Delete**. You'll be asked to confirm. Removing a known computer clears its sync bookmark, so the next sync will re-download all of its dives.

### Searching for new devices
Below the known devices are one or more sync options and a **Search for Devices** button:
- If you have no previously synced computers, the button's description invites you to search for nearby Bluetooth devices.
- If you do have known computers, the button lets you search for a new or previously unpaired dive computer.

Tap **Search for Devices** to begin scanning. Discovered computers appear under **Available Devices** as they're found, with a running count. Tap your computer to connect and download new dives.

A dive computer that another app on the same iPhone, iPad or Mac is still connected to (for example the manufacturer's app) stops advertising itself, but BlueDive lists it too. This check is made once per scan: for a computer connected after the scan started, tap the refresh button. If the other app is still using the computer, the download can fail; close that app first. Some computers, such as Shearwater models, stop advertising after an app disconnects from them: if yours doesn't appear, turn its Bluetooth off and on again.

While scanning, the toolbar offers a **Cancel** button and a refresh button to restart the search. If nothing appears, a reminder is shown to make sure your computer is turned on and in Bluetooth transfer mode.

### Reporting your dive computer
At the bottom of both the known-devices screen and the **Search for Devices** screen, a note asks whether your dive computer works with BlueDive. Its links open the list of supported dive computers on bluedive.app, its form to report your result, and the [Supported Dive Computers](Supported-Dive-Computers) page of this wiki. The website opens in the language you chose in BlueDive. Your report, whether the computer works or not, helps other divers choose theirs.

## Correcting the detected model

BlueDive tries to identify each discovered computer automatically. If it detects the wrong model, tap the **info** button on the device row (or use the row's **Change Model** context action) to open the model picker.

The picker is searchable and grouped by brand. It offers:
- **Auto-detect**, which keeps BlueDive's automatic identification and shows what it detected.
- The full list of supported models, which you can filter with the search field.

Once you choose a model override, the device row shows the corrected model name in the main line, a "Detected: …" subtitle in orange to remind you what was auto-detected, and the info button changes to an orange pencil. Selecting **Auto-detect** again removes the override.

For a computer you have already synced, correct the model in **Edit Dive Computer** instead (swipe right on it under **Known Dive Computers**, or choose **Edit** in its context menu). Its name follows the model you choose, and its dives don't need to be downloaded again. The model you choose is kept by later downloads for every computer, including those whose model number is 0 (such as the Suunto EON Steel, the Deep Six family, the Deepblu Cosmiq+, the Oceans S1 and the McLean Extreme), and such computers are found again by scanning after a reinstall.

Downloaded dives are named after the model you chose for the computer. This matters for the Shearwater **Tern TX** and the Scubapro **G2 Console**: they share their model number with the Tern and the G2, and neither Bluetooth nor the computer's name tells them apart, so automatic detection always gives the Tern or the G2. Choose the model once, in **Search for Devices** or **Edit Dive Computer**; the known computer then keeps it, also when it is found again under a new Bluetooth pairing, and the connecting screen shows the same name as your dives. Dives downloaded earlier keep their name until you download them again.

## Connecting a device the app already knows under a different pairing

Sometimes a computer you've synced before shows up as a new, unrecognized device — for example after you delete and re-add its Bluetooth pairing in your phone's settings, or after reinstalling the app. When you tap such a device, BlueDive checks whether its name or model matches a computer you've already synced:

- **One match** — an **Update Bluetooth Pairing?** prompt appears, identifying the computer (by the diver's name, model and last sync date, or by model, the last characters of its serial number, and last sync date). You can choose:
  - **Connect** — reconnect to your existing computer and link it to this new pairing, so its sync history and bookmark carry over.
  - **Connect as New Device** — treat it as a brand-new computer with its own separate history.
  - **Cancel** — do nothing.
- **Several matches** — a **Which device is this?** picker lists the matching computers (with diver name, model, serial, and last sync date). Pick the one you're connecting, or choose **Connect as New Device**.

This keeps your dive history and sync bookmark attached to the right computer even when its Bluetooth identity changes.

Because the match is made on the name or model only, BlueDive checks the computer's serial number as soon as it connects, before any dive is transferred. If another unit of the same model answered — for example a buddy's computer that was also on — nothing is downloaded or stored, and the sync ends with a message that the connected dive computer is not the one you chose and that it reported another serial number. Turn off the other dive computer, then try again. The same check applies when you tap a known computer after reinstalling the app.

## Pairing with a PIN code

Some dive computers, such as the Aqualung i330R and the Apeks DSX, require pairing with a code. When you connect to one for the first time, a **Pair Dive Computer** prompt asks you to enter the 6-digit PIN code shown on the dive computer's screen; tap **Pair** to continue, or **Cancel** to stop. BlueDive keeps the pairing in your device's Keychain, so you are not asked again on the next sync. If the dive computer refuses the connection (for example after a wrong code), the sync ends with "The dive computer refused the connection. Check the PIN code and try again." The prompt closes by itself after 5 minutes without an answer.

## When the dive computer has forgotten the pairing

If you remove the pairing on the dive computer's side (or reset the computer), it no longer accepts your phone, tablet or Mac. BlueDive then shows a message that the dive computer no longer recognizes this device. To fix it, forget the dive computer in your device's Bluetooth settings, turn Bluetooth on the dive computer off and on, then try again.

## What BlueDive saves from your dive computer
Along with the profile, gases and tank pressures, each downloaded dive keeps these values as the dive computer recorded them — BlueDive doesn't estimate them:

- **Maximum depth** — the maximum the computer recorded itself. A computer tracks depth continuously, so its maximum can be slightly deeper than any profile sample it logged. Shearwater dives in Shearwater's older log format keep the deepest profile sample instead, because that format records the maximum only in whole metres or feet. When a computer records no maximum, the deepest sample is used.
- **Average depth** — the computer's own average where it records one (for example Mares, Cressi, Heinrichs Weikamp OSTC, Seac, Divesoft, Deep Six, McLean, the Aqualung i330R and the Apeks DSX); otherwise it's calculated from the profile. Shearwater computers record no average: for dives in their current log format, the calculated average ends at the computer's dive time, leaving out the samples logged at the surface afterwards.
- **Duration** — the dive time the computer recorded, to the second when the computer records seconds. The dive's **Duration** card shows it (for example "1h 08m 34s"), and a separate **Profile Time** card shows the length of the recorded profile, which is often a little longer because many computers keep logging for a while at the surface (see [Dive Detail — Overview Tab](Dive-Detail-Overview-Tab)). The dive list shows the duration in minutes, rounded to the nearest minute. When the computer records no dive time, the duration is the length of the profile in whole minutes.
- **Surface pressure** — the atmospheric pressure at the surface, for the computers that record it (including Shearwater, Suunto EON Steel, Heinrichs Weikamp OSTC, Mares, Divesoft and Cressi). It appears as **Surface Pressure** in bar in the dive's Conditions tab (see [Dive Detail — Conditions Tab](Dive-Conditions-Tab)), and the profile chart's PPO₂, GF99 and Surface GF use it instead of the pressure worked out from the site's altitude. A value outside 0.4–1.2 bar, such as the 0 some computers report when they have none, isn't saved.
- **Time to surface (TTS) and remaining bottom time (RBT)** — for each profile sample where the computer recorded them, shown in the Samples tab and the chart's tooltip (see [Dive Detail — Samples Tab](Dive-Samples-Tab)). RBT needs air integration with gas time remaining turned on in the computer.
- **Tanks on Shearwater rebreather dives** — the oxygen transmitter's tank is stored as **Oxygen** (100% O₂) with the **O₂ (CCR)** format, diluent transmitters get only diluent mixes, and each bailout gas without a transmitter gets a gas-only tank of its own. A gas of 98% O₂ or more is named **Oxygen** everywhere in BlueDive (dive list, gas editor, gas filters). Dives downloaded earlier are corrected by [Download All Dives](#download-all-dives), which keeps your tank details and a mix of 99% O₂ or more that you entered.
- **Start time and time zone** — the dive computer's clock time, with the time zone it was read in, so the dive shows the same time and day on any device and in any time zone (see [Dive Times & Time Zones](Dive-Times-and-Time-Zones)). A re-download keeps the dive's time zone; a dive downloaded before BlueDive 2.3 gets one only when its downloaded start matches its stored start exactly.
- **Heart rate** — when the computer records one (for example with a heart rate belt), the heart rate at each profile sample where the computer reported it, never filled in between readings. It is shown on the profile chart, in the Overview tab's **HEART RATE** card and in the Samples tab's **HR** column (see [Dive Detail — Overview Tab](Dive-Detail-Overview-Tab#heart-rate)). A reading of 0 (some computers report it when no belt is paired) isn't saved.
- **CCR setpoints** — on rebreather dives, the setpoint at each profile sample, shown on the profile chart and in the **SP** column of the Samples tab (see [Dive Detail — Samples Tab](Dive-Samples-Tab)). After a bailout to open circuit, the open-circuit samples carry no setpoint or loop PPO₂. A few computers, such as the Deep Six Excursion, can't report a bailout. Open-circuit dives are unaffected.
- **Tanks on Halcyon Symbios dives** — since BlueDive 2.4, only the gases enabled on the computer, instead of all 8 slots of its gas table. On rebreather dives, diluents get the **Diluent (CCR)** format and stay out of RMV/SAC, and the oxygen supply is stored as pure oxygen; a 100% O₂ bottle you carry keeps its own tank. See [Supported Dive Computers](Supported-Dive-Computers).

Dives downloaded with an earlier version of BlueDive keep the depths and duration that version saved, and have no surface pressure, setpoints, TTS, RBT or heart rate; [Download All Dives](#download-all-dives) replaces them with the computer's values.

## Fingerprints — how BlueDive avoids re-downloading everything
Each synced dive computer has a **fingerprint**: a bookmark of the last dive already downloaded. Normally, only dives newer than the last sync are fetched.

### Download All Dives
**Download All Dives** clears that bookmark so the computer re-sends every dive from the beginning. Dives already in your logbook aren't duplicated — they're merged: the computer's recorded data is refreshed while your personal entries are kept.

- **Refreshed from the computer**: maximum and average depth, duration, temperatures, gas mixes, tank pressures, decompression data, dive profile (including CCR setpoints), computer name, raw data, water type, and GPS coordinates. The surface pressure is replaced only when the computer records one; otherwise the dive keeps the value it has.
- **Kept from your logbook**: notes, buddy, divemaster, rating, dive type, conditions (including weather, wind and air temperature), site name and details, dive number, and surface interval. An empty air temperature is filled only when the dive computer itself measured one at the surface. Tank material and type are always kept from your logbook and never overwritten. Tank volume and working pressure are kept too, but only when the computer doesn't report a value of its own — if it does, that value replaces yours.
- Clearing the fingerprint only affects the specific computer being synced — not your other paired devices. If no serial number is available yet, there is no bookmark to reset, so nothing is cleared.

Because the computer's own values replace the stored ones, re-downloading dives logged with an earlier version of BlueDive can change them slightly:

- **Depths** — the maximum and average depth become the values the computer recorded (see [What BlueDive saves from your dive computer](#what-bluedive-saves-from-your-dive-computer)), which can differ from the earlier values by a few tenths of a metre.
- **Duration** — the dive gets the computer's own dive time, with its seconds when the computer records them, and its minutes in the dive list can change by one (for example 70 → 69): many computers keep logging for a while at the surface after their dive time ends.
- **CCR setpoints, surface pressure, TTS, RBT and heart rate** — dives downloaded before BlueDive saved them are filled in.
- **Samples that share their time with an event** (a gas switch or a bookmark) — since BlueDive 2.4, such a sample keeps its own readings and decompression state (NDL, ceiling), where earlier versions sometimes kept the previous sample's. For example, on air-integrated Shearwater dives, both tanks now have their pressures at a gas switch. A re-download corrects dives stored earlier.
- **Suunto EON Steel family** — dives get the computer's time to surface on the samples where it recorded one, and their safety and deep stops are still marked (see [Supported Dive Computers](Supported-Dive-Computers)).
- **Halcyon Symbios** — the gases the computer didn't have enabled are no longer downloaded (see [What BlueDive saves from your dive computer](#what-bluedive-saves-from-your-dive-computer)); your tank details are kept for the remaining tanks.
- **Tanks** — each gas stays on the same air-integrated transmitter as in the first download (Shearwater computers don't say which gas each transmitter was on, so BlueDive matches them from the pressure drops in the profile, as it does on the first download), and tanks for gases without a transmitter, such as a stage without a pod, are kept. Tank volume, working pressure, material and type follow the tank's position (tanks without a transmitter follow their gas): if you reordered the tanks with **Tank Tools… → Move Tank**, a re-download brings back the computer's order. Dives a previous re-download mixed up are corrected by downloading them again. On computers without transmitters (such as the Aqualung i300C), each gas keeps its own tank details even when **Filter unused tanks** was turned on or off between two downloads: a gas the filter adds back comes as a new tank without details, and a gas it drops loses its tank.
- **Merged dives** — a dive from this computer that you combined with another using [Merge Dives](Merging-Dives) goes back to the computer's original single dive, and a second dive that came from the same computer is downloaded again as a dive of its own.

**Download All Dives** is only available for known (previously synced) computers. On the **Available Devices** list, the toggle is shown but disabled: normally it reads off, with a reminder that you should sync the device once first and then use the option afterward from the known-devices list. If you reached this screen after starting from a known computer that couldn't reconnect directly and fell back to scanning, the toggle instead shows on (carried over from the known-devices screen) with a note that it still applies and can only be turned off from the main screen.

You can also manage fingerprints directly from **Settings → Bluetooth Import → Sync Fingerprints** (see [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints)).

### Limit Import by Date

A **Limit Import by Date** toggle is offered wherever a full-history download could happen: always on the **Search for Devices** screen (since a never-synced computer sends its whole history by default), and on **Known Dive Computers** only while **Download All Dives** is turned on (turning that back off hides the date option too). Turn it on and pick a date with **Import Dives On or After**. The sync then **stops at the first dive recorded before that date**: older dives are never transferred from the dive computer, so they are neither added to your logbook nor, for a re-download, refreshed with the computer's data. Because the older dives are skipped, a computer holding hundreds of dives you already logged by hand or imported from another app syncs in about the time its new dives take. The option only applies to that one sync.

On the Search for Devices screen, the toggle has no effect if the device you connect to turns out to already be known (its sync bookmark restores and the download becomes an ordinary incremental sync) — the screen's footer calls this out.

The date defaults to the most recent dive in your logbook (scoped to that dive computer's diver, when one can be resolved), or one year ago if your logbook is empty. Dives recorded on the chosen day itself are still downloaded. The cutoff isn't saved between syncs — once a computer is known, its sync fingerprint takes over and handles incremental updates on its own; a saved cutoff could otherwise silently hide dives on a later sync. The sync bookmark is saved even when no dive on the computer is newer than your date, so the next sync still fetches only genuinely new dives.

After the download, the sync summary notes **The sync stopped at the first dive recorded before …** when the cutoff ended the download. If an older-dated dive still arrives among the newer ones (for example after the computer's clock was reset), it is discarded rather than imported; the summary and the Import Dives confirmation then report how many such dives were downloaded but not imported, and which cutoff date was used. If nothing ended up imported or updated and at least one dive was discarded this way, the summary reads **Older Dives Skipped** instead of the usual result.

## Clock sync
**Sync device clock** is turned on by default. When enabled, BlueDive sets the computer's internal clock to your device's current time and time zone immediately after a successful sync — useful for keeping dive timestamps accurate without manually adjusting the computer. This only applies to computers that support remote clock setting; on others, the option has no effect and the sync proceeds normally. For a [backup dive computer](#backup-dive-computers), setting the clock is all a sync does.

You can read more about all sync options by tapping the **info** button in the toolbar, which opens a **Sync Options** help sheet describing clock sync (and backup dive computers), Download All Dives, Limit Import by Date, and how to re-download only dives newer than a specific point by overriding the sync fingerprint in **Settings → Bluetooth Import → Sync Fingerprints** (see [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints)).

## Backup dive computers
Technical divers often carry a second dive computer that records the same dives as their main one. Its dives would only be duplicates, but its clock still needs to be kept on time. Mark such a computer as a **backup**: BlueDive never downloads its dives, and a sync only sets its clock.

To set one up:
1. Sync the backup computer once, so it appears under **Known Dive Computers**. If it isn't listed yet, find it with **Search for Devices** and turn on [Limit Import by Date](#limit-import-by-date) so that its whole history (dives your main computer already recorded) isn't downloaded.
2. Swipe right on it (or use its context menu) and choose **Edit**.
3. Turn on **Backup Dive Computer** and tap **Save**. The computer now shows a **Backup** badge.

A computer that reports no serial number can't be told apart from other units of its model, so it can't be marked as a backup; the switch is unavailable and says why.

When you then tap the backup computer (or select it under **Search for Devices**):
- **With Sync device clock on**, BlueDive connects, stops the download (for most models, as soon as the computer has reported its serial number), sets its clock and closes the connection. No dive is added to your logbook and its sync bookmark doesn't change. (A few models, such as the Cressi Goa, the Aqualung i330R and the Apeks DSX, stop at their first dive instead, so the session takes a little longer; that dive is not kept, and their clock can't be set over Bluetooth.) The result screen, titled **Backup Dive Computer**, shows **Clock set on** followed by the computer's name, **This dive computer cannot set its clock over Bluetooth.**, or **The clock could not be set.** (make sure the computer is still in Bluetooth mode and try again), above **No dive was downloaded.** Tap **Back to Dive Computers** to return to the list.
- **With Sync device clock off**, there is nothing to do: an alert says the computer is a backup whose dives are never downloaded, and no connection is made. If BlueDive doesn't recognize the computer's Bluetooth pairing (for example after reinstalling the app), it connects, recognizes the backup by its serial number, and ends with **Sync device clock is off: nothing was done.** The same alert appears if you choose **Connect** in **Update Bluetooth Pairing?** for a backup computer; the pairing is left unchanged.

After a backup computer's session, **Last synced** moves to the current time, unless setting its clock failed.

To download a backup computer's dives again, turn off **Backup Dive Computer** in **Edit Dive Computer**.

The backup setting is saved with your logbook, synced with iCloud, and included when you [export your fingerprints](Dive-Computer-Sync-Fingerprints#exporting-and-importing-fingerprints); importing such a file marks as backups only the computers it adds, and a computer already stored keeps its own setting. Older versions of BlueDive ignore it and download a backup computer's dives as usual.

## The sync in progress

The top of the screen shows the current stage, with its icon before the title and a one-line status below it:
- **Searching** while scanning for computers.
- **Connecting** while establishing the link.
- **Downloading**, with a progress bar and a running count of dives downloaded.
- **Importing** while saving dives to your logbook.

While BlueDive connects to or downloads from the dive computer, a **Cancel Download** button appears in the toolbar (on Mac, in the bar at the bottom of the sheet). Tapping it stops the sync and returns you to the Sync screen: the dives already downloaded in this sync are discarded, nothing is added to your logbook, and the computer's sync bookmark is not moved, so the next sync downloads the same dives again. BlueDive also closes the connection properly, so the dive computer leaves its transfer mode. **Download All Dives** and **Limit Import by Date** are turned back off, as when you leave a search.

The **Close** button (✕) in the toolbar is disabled while a sync is actually in flight — during Connecting, Downloading, and Importing — so you can't accidentally interrupt an unsafe teardown, and swiping to dismiss the screen is blocked for the same reason; use **Cancel Download** to stop a sync. Close is available before a sync starts, once it completes, or after an error; tapping it then stops scanning and closes the whole scanner screen.

To keep the transfer from being interrupted, your iPhone or iPad screen stays awake while a sync is active, and while the weather is being fetched afterwards.

Once the dives have been downloaded, BlueDive asks whether you want to import them, showing how many dives it found. Choose **Import** to add them, or **Cancel** to discard the download.

## After the download
The header at the top shows the result with a one-line summary — for example **3 dives added**, **2 dives updated**, or **5 dives synced** when a sync both added new dives and updated existing ones. If nothing new was added, you'll see **No New Dives**, with how many downloaded dives were already in your logbook, or **Your logbook is up to date** when there were none. When every downloaded dive was older than your date limit, the title is **Older Dives Skipped** instead. Close the screen with the close button in the toolbar.

Below the header:
- **Synced Dives** lists each dive the sync added or updated, newest first, with its number, date and time, site, maximum depth and duration, and a **New** or **Updated** badge. The list shows the 50 most recent; a line below it says how many more were synced but are not shown.
- When the sync had more than one kind of result, a breakdown lists every count: dives **added** (new to your logbook), dives **updated** (merged, in Download All Dives mode), dives **already in logbook** (skipped unchanged), and **older dives not imported** (see [Limit Import by Date](#limit-import-by-date)).
- When tank templates set to **Match on Bluetooth import** completed the tanks of the new dives, a line says how many, for example **2 tanks filled from tank templates**. See [Tank Templates](Tank-Templates).
- Notes about a date limit or an incomplete sync appear under the breakdown.

### The Dive Computer card
Between the weather question and **Synced Dives**, a **Dive Computer** card (for a computer that reports a serial number) says who the computer's dives are saved for. BlueDive saves a computer's dives for the diver of that computer in your Equipment list (matched by serial number). When the computer isn't in Equipment, its dives are saved without a diver, so a diver filter hides them. The card then offers to fix that:

1. Under **Choose a Diver**, pick one of your divers, or type a new name in **Diver name**. When the diver filter is set to one of your divers, that diver is already chosen.
2. Tap the button, which says what it does — for example **Save the 3 Dives for** followed by the diver's name. The new dives of this download are saved for that diver, with the dive numbers and surface interval they would have had, and the computer is added to Equipment for them, so its next downloads are saved for that diver too. With **Auto-update dive numbers** on (Settings → Dive Sequence), that diver's dives and the dives without a diver are then renumbered.

The Equipment item gets the computer's name, the **Computer** category, its serial number (the way the computer shows it), and its manufacturer and model when BlueDive knows the exact model; its purchase date is today and its other fields keep Equipment's defaults. Edit it in [Equipment](Equipment-Gear-List) afterwards if needed.

The card also appears after a sync with nothing new: the button (**Add to Equipment for** the diver) then adds the computer only, and the dives already in your logbook keep no diver — move them with [Edit Multiple Dives](Edit-Multiple-Dives). When the computer was added to Equipment with a diver on another device after the download, the card offers to save this download's dives still without a diver for that diver. When the computer is in Equipment without a diver, or several Equipment computers have its serial number with different divers, the card says so; fix it in Equipment.

### Air temperature and online weather
A downloaded dive gets an **Air Temp.** only when the dive computer itself measured the temperature at the surface; most computers don't, so the field stays empty rather than showing the water temperature.

When [Online Weather](Online-Weather) is turned on (**Settings → Online Services → Fetch weather online**) and at least one downloaded dive has GPS coordinates and an empty weather field, the results screen first asks whether to fetch the weather from Open-Meteo for those dives. Tap **Fetch Weather** to fill in their weather, air temperature, wind and wind direction — only empty fields are filled, so nothing you entered is overwritten — or close the screen to skip it. Nothing is sent to Open-Meteo unless you tap the button. A progress line and then a result (for example **Weather added to 3 of 4 dives.**) appear below the question; closing the screen while it runs stops it and keeps what was already fetched.

If something goes wrong while *connecting to* or *downloading from* your dive computer, the header shows **Sync Error** and the screen explains the problem below it and lets you **Retry** or **Close**. **Retry** returns you to the main Sync screen rather than automatically reconnecting — tap your dive computer again to start a fresh attempt. It also resets Download All Dives and Limit Import by Date back off, so re-arm either one again if you still want it for the retry. When a diagnostic log was recorded for that sync — that is, when [BLE Diagnostic Logging](#ble-diagnostic-logging) was turned on *before* you connected — this screen also offers **Save Diagnostic Log**, so you can share everything the app exchanged with your dive computer for troubleshooting.

If the download succeeded but *saving* the dives to your logbook failed, the **Import Dives** confirmation reappears with a note that the previous save failed. Because the downloaded dives are still held for the session, tapping **Import** again retries the save immediately — there's no need to reconnect or download again. **Cancel** discards the downloaded dives.

## BLE Diagnostic Logging

If a dive computer won't sync, a diagnostic log helps track down the problem. In **Settings → Bluetooth Import**, turn on **BLE Diagnostic Logging** *before* you connect to the dive computer; BlueDive then records the full Bluetooth exchange of each sync. It turns itself off automatically 24 hours after you enable it — leave it off for normal use.

After a failed sync, tap **Save Diagnostic Log** on the **Sync Error** screen, or use **Save Diagnostic Log** in **Settings → Bluetooth Import**, which saves the most recent log as a plain-text (.txt) file. **Clear Diagnostic Logs** deletes the saved logs.

**On Mac:** the log, like other exports, is saved through the standard Mac save panel.

## Keeping your sync bookmarks on a new device
Sync fingerprints travel with your iCloud data, and you can also save them to a file: **Settings → Bluetooth Import → Export Fingerprints** and **Import Fingerprints** — see [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints).

## Related pages
- [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints)
- [Supported Dive Computers](Supported-Dive-Computers)
- [Importing Dives From a File](Importing-Dives-From-File)
- [Merging Dives](Merging-Dives)
- [Online Weather](Online-Weather)
- [BlueDive on Mac](BlueDive-on-Mac)
