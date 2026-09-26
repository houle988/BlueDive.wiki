# Dive Detail — Overview Tab

Tapping a dive in your logbook opens its Dive Detail view, organised into tabs. The **Overview** tab (chart-line icon) is the default landing tab and gives you a complete summary of the dive at a glance.

## Moving between dives

When you open a dive from your logbook, you can move to the previous or next dive without going back to the list: swipe left or right from the edge of the screen to slide to the next or previous dive. VoiceOver users can reach the same "Previous dive" and "Next dive" actions from the accessibility actions menu, without needing to perform the swipe gesture. Navigation stays within the diver currently selected by the diver filter and respects any active filters, so you move only through the dives visible in your list — not through every dive in the logbook.

The dive number and site name shown at the top always reflect the dive you are currently viewing.

## Header and dive profile

The top card summarises the dive and shows its depth profile:

- **Dive number and site name**, followed by the date and time and the location (site and country).
- A **duration badge** (green) showing the total dive time, and, when applicable, a **surface interval badge** (orange) showing the time since your previous dive.
- A **star rating** (out of five) for the dive, shown in the top-right corner.
- The **depth profile chart** — depth plotted over time.

When your dive includes recorded profile data from a dive computer, the depth line is colour-coded by how quickly you ascended:

- **Fast ascent** — sections where you rose between 10 and 18 m/min (33–59 ft/min) are drawn in orange.
- **Dangerous ascent** — sections where you rose at 18 m/min (59 ft/min) or faster are drawn in red.

Points where you switched gas are marked along the depth line (labelled **G1**, **G2**, and so on).

### Extra metric overlays

Depth is always shown, and the legend beneath the chart always includes its ascent-rate colour key (Normal/Fast/Dangerous), regardless of which extra metric is active. Buttons above the chart let you add **one** extra metric at a time as a second line sharing the same plot — **Temperature**, **Pressure**, or **NDL** each drawn as its actual recorded curve and named in the legend with its recorded range (lowest to highest), read against its own scale on the right-hand axis — or **PPO₂**, whose legend entry instead names a fixed 0–2 bar scale rather than a recorded range (see below). Turning one on turns the others off. On smaller screens or at larger text sizes, long button labels shorten automatically — **Temperature** becomes **Temp.** and **Pressure** becomes **Press.**

### PPO₂ overlay

Selecting **PPO₂** overlays your oxygen partial pressure on the chart as a second line, on a 0–2 bar scale. Values are taken directly from your dive computer's O₂ sensors when available; otherwise PPO₂ is calculated from the active gas mix and depth. When you touch and drag across the chart, the tooltip shows the PPO₂ at that point, colour-coded by zone:

| Colour | Range | Zone |
|--------|-------|------|
| Cyan | < 0.18 bar | Hypoxic |
| Green | 0.18 – 1.4 bar | Safe |
| Orange | 1.4 – 1.6 bar | Caution |
| Red | > 1.6 bar | High |

For CCR dives with per-sensor O₂ data, the chart shows one coloured line per sensor cell (S1, S2, S3) instead of a single PPO₂ line — useful for spotting a cell that is drifting or reading low. The tooltip shows the voted PPO₂ alongside each individual sensor's value at the selected point. OC dives are unaffected.

### Deco overlay

A separate **Deco** button — available when the dive recorded decompression data — shades any decompression-obligation periods with a translucent orange band and marks each mandatory stop with an orange diamond. Because it is background shading rather than a line, Deco can be shown alongside whichever metric you have selected.

For dive computers that report a decompression ceiling at every sample, the band continuously grows and shrinks through the ascent to show exactly how your decompression obligation evolves, rather than just marking the next stop. Dive computers that only report discrete stop events instead get the previous full-height band. The chart tooltip shows the current ceiling depth and a "Stop" label for the next mandatory stop while you drag across the chart.

If a stop's obligation cleared before you actually reached that depth, its diamond marker can be hidden with **Hide early-cleared decompression stops** in **Settings → Dive Profile** (see [Settings Overview](Settings-Overview)); this is off by default and works immediately on your existing dives. The continuous ceiling band itself, and its ceiling-depth readout in the tooltip, need per-sample ceiling data that older imports don't have — dives imported before this feature shipped will only show the continuous band after being reimported (from file or via Bluetooth sync); until then they keep showing the previous full-height band. No dive data is lost or altered either way.

Manually entered dives have no recorded profile, so the chart doesn't appear for them.

## Statistics

Below the profile is a grid of quick-reference cards covering the key numbers for the dive:

- **Computer** — the name of the dive computer used.
- **Serial** — the computer's serial number.
- **Max** — maximum depth reached.
- **Average** — average depth.
- **Duration** — total dive time.
- **Repetitive** — whether this was a repetitive dive (Yes or No).
- **RMV** — respiratory minute volume (your gas consumption rate).
- **SAC** — surface air consumption rate.
- **Min Temp** — the lowest water temperature recorded.
- **Gas Mix** — the gas used, listing each tank when there is more than one (for example, "Air / Nitrox 32%"). Unlike most cards on this page, this one defaults to "Air" rather than a dash when the dive has no tanks recorded at all.
- **Start Press.** — starting tank pressure, listed per tank when there is more than one.
- **End Press.** — ending tank pressure, listed per tank when there is more than one.
- **Weight** — the amount of weight carried.

Depths, pressures, temperatures, and weights all follow the units you set in your preferences. Most cards show a dash when the information isn't available — the exceptions are **Max** and **Average** depth, which show 0.0 instead of a dash for a dive with no recorded depth.

RMV and SAC need enough data to calculate. For dives with multiple tanks, a short message appears on these cards when a value can't be computed — either because the dive lacks dive-computer profile data, or because usage times for the tanks are missing.

## Dive Information

This section lists the people and details associated with the dive:

- **Dive #** — the dive's number in your logbook.
- **Diver** — the diver's name.
- **Buddies** — the buddy or buddies you dived with.
- **Dive Type** — the type or types of dive (reef, wreck, drift, night, and so on).
- **Dive Center** — the dive centre or operator.
- **Guide/Instructor** — the guide, divemaster, or instructor.
- **Captain** — the boat captain or skipper.
- **Boat** — the boat used.
- **Tags** — any tags you added to the dive.
- **Entry Type** — how you entered the water (shore, boat, and so on).

Each entry shows a dash when it hasn't been filled in.

## Photos

Photos attached to the dive appear here in a horizontal strip:

- Tap the plus button to open the import menu, then choose **Apple Photos** to pick from your photo library or **Import from Files** to select image files directly. Up to ten photos can be added per batch.
- Tap a photo to open it in a full-screen viewer. Swipe left or right to browse all the dive's photos. Use the share button to save or send the current photo, and the trash button to delete it.
- Tap the minus button, or press and hold a photo, to enter editing mode and remove individual photos with the red minus badge.

## Equipment Used

The gear you tagged to this dive appears as a row of cards, each showing the item's category and name:

- Tap the plus button to add equipment from your gear list.
- If you have created gear groups, a tray button lets you quickly apply a whole group to the dive at once. Items already on the dive are skipped, so nothing is duplicated.
- Tap a gear card to open its detail and service information.
- Tap the minus button, or press and hold a card, to enter editing mode and remove items.

When no equipment has been recorded, the section shows a placeholder inviting you to add some.

## Marine Life Seen

Species logged for this specific dive appear as chips showing the name and an abundance band (**Single**, **Few**, **Many**, or **Abundant** — see [Marine Life Log](Marine-Life-Log) for the exact ranges), not a raw sighting count:

- Tap the plus button to add a sighting, entering a name and choosing a quantity.
- Tap a chip to edit that sighting.
- Tap the minus button, or press and hold a chip, to enter editing mode and remove sightings.

## Notes

The last card shows any free-text notes you recorded for the dive. It displays a dash when no notes have been added.

## Editing

Use the pencil button at the top of the view to open the edit sheet for the Overview tab, where the fields shown here can be changed. These are the same fields available when [adding a dive manually](Adding-a-Dive-Manually). Photos, equipment, and marine life are managed directly from their sections using the plus and minus controls described above.

### Editing the date and time

The dive's date and start time can be changed directly from the Overview edit sheet:

The picker shows hours and minutes. Any seconds recorded by your dive computer are kept exactly as they were — they are never discarded when you save.

Changing the date or time updates the dive's position in your logbook order. The Statistics dashboard, Calendar heatmap, and Dive Trips view all refresh to reflect the new date as soon as you save.

When you save a date, time, or diver-name change, BlueDive recalculates surface intervals (and dive numbers) for all dives by the affected diver(s) so they stay accurate — provided **Auto-update dive numbers** is turned on in Settings → Dive Sequence. (Changing the diver name re-sequences both the diver the dive left and the one it joined.) With that setting off, trigger a recalculation yourself from that page whenever you're ready — see [Settings Overview](Settings-Overview).

## Related pages

- [Dive Detail — Site Details Tab](Dive-Site-Details-Tab)
- [Dive Detail — Conditions Tab](Dive-Conditions-Tab)
- [Dive Detail — Gas Tab](Dive-Gas-Tab)
- [Dive Detail — Samples Tab](Dive-Samples-Tab)
- [Exporting a Dive](Exporting-a-Dive)
