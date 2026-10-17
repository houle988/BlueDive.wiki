# Dive Detail — Overview Tab

Tapping a dive in your logbook opens its Dive Detail view, organized into tabs. The **Overview** tab (chart-line icon) is the default landing tab and gives you a complete summary of the dive at a glance.

## The tab bar

The tabs appear in this order: **Overview**, **Site Details**, **Conditions**, **Gas**, **Photos**, **Marine Life**, and **Samples**. The **Samples** tab is hidden unless you turn on **Show Samples tab** in **Settings → Dive Profile** (see [Dive Detail — Samples Tab](Dive-Samples-Tab)).

When the tab bar is wider than the screen (typically on iPhone), a translucent arrow appears on each edge that still has hidden tabs, and the tabs beneath it fade out. Tap an arrow to bring the next hidden tab into view — this scrolls the bar without changing the tab you're viewing. Selecting a tab, or opening a dive directly on a later tab (for example **Marine Life**, from a species page), centres that tab in the bar. When every tab fits, as is usual on iPad and Mac, no arrows are shown.

## Moving between dives

When you open a dive from your logbook, you can move to the previous or next dive without going back to the list: swipe left or right from the edge of the screen to slide to the next or previous dive. VoiceOver users can reach the same "Previous dive" and "Next dive" actions from the accessibility actions menu, without needing to perform the swipe gesture. Navigation stays within the diver currently selected by the diver filter and respects any active filters, so you move only through the dives visible in your list — not through every dive in the logbook.

The dive number and site name shown at the top always reflect the dive you are currently viewing.

**On Mac:** use the **Previous dive** and **Next dive** arrow buttons in the toolbar instead of swiping. See [BlueDive on Mac](BlueDive-on-Mac).

## Header and dive profile

The top card summarizes the dive and shows its depth profile:

- **Dive number and site name**.
- A **duration badge** (green) showing the total dive time, and, when applicable, a **surface interval badge** (orange) showing the time since your previous dive.
- The **location and country** of the dive (or "Unknown location" when neither is set), followed by the **date and time**.
- A **star rating** (out of five) for the dive, shown in the top-right corner.
- The **depth profile chart** — depth plotted over time.

When your dive includes recorded profile data from a dive computer, the depth line is colour-coded by how quickly you ascended:

- **Fast ascent** — sections where you rose between 10 and 18 m/min (33–59 ft/min) are drawn in orange.
- **Dangerous ascent** — sections where you rose at 18 m/min (59 ft/min) or faster are drawn in red.

Points where you switched gas are marked along the depth line (labelled **G1**, **G2**, and so on).

**On Mac:** the chart grows with the window height, and the metric buttons and the legend fit on one line when the window is wide enough.

### Extra metric overlays

Depth is always shown: the first button above the chart, **Depth**, stays on and can't be turned off, and a note beneath the buttons reads "Depth is always displayed on the chart". The legend beneath the chart always includes the depth line's ascent-rate colour key (Normal/Fast/Dangerous), regardless of which extra metric is active; it also lists **Gas switch** when the dive has gas changes, and the Deco entries described below when Deco is shown. The other buttons let you add **one** extra metric at a time as a second line sharing the same plot — **Temperature**, **Pressure**, or **NDL** each drawn as its actual recorded curve and named in the legend with its recorded range (lowest to highest), read against its own scale on the right-hand axis — or **PPO₂**, whose legend entry instead names a fixed 0–2 bar scale rather than a recorded range (see below). Turning one on turns the others off. The metric you choose is remembered and applies to every dive's chart. A button is dimmed when the dive has no data for it. On smaller screens or at larger text sizes, long button labels shorten automatically — **Depth** becomes **Prof.**, **Temperature** becomes **Temp.** and **Pressure** becomes **Press.**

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

A separate **Deco** button — available when the dive recorded decompression data — shades any decompression-obligation periods with a translucent orange band and marks each mandatory stop with an orange diamond. The legend names the band **Deco ceiling** or **Deco obligation** and the diamonds **Mandatory stop**. Because it is background shading rather than a line, Deco can be shown alongside whichever metric you have selected.

For dive computers that report a decompression ceiling at every sample, the band continuously grows and shrinks through the ascent to show exactly how your decompression obligation evolves, rather than just marking the next stop. Dive computers that only report discrete stop events get a full-height band instead. The chart tooltip shows the current ceiling depth and a "Stop" label for the next mandatory stop while you drag across the chart.

If a stop's obligation cleared before you actually reached that depth, its diamond marker can be hidden with **Hide early-cleared decompression stops** in **Settings → Dive Profile** (see [Settings Overview](Settings-Overview)); this is off by default and works immediately on your existing dives. The continuous ceiling band itself, and its ceiling-depth readout in the tooltip, need per-sample ceiling data. A dive imported with an older version of BlueDive may not have it; such a dive shows the full-height band until you reimport it (from file or via Bluetooth sync). No dive data is lost or altered either way.

### Photos on the profile

A **Photos** button above the chart shows or hides the photos taken during the dive on the profile, each placed at the moment it was taken; it is dimmed when none of the dive's photos falls within the profile. Like **Deco**, it works alongside whichever metric you have selected. It is the same switch as **Show photos on the profile** in **Settings → Dive Profile**, so changing one changes the other. See [Dive Photos](Dive-Photos).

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

**On Mac:** in a wide window, this card is laid out in two columns.

## Equipment Used

The gear you tagged to this dive appears as a row of cards, each showing the item's category and name:

- Tap the plus button to add equipment from your gear list.
- If you have created gear groups, a tray button lets you quickly apply a whole group to the dive at once. Items already on the dive are skipped, so nothing is duplicated.
- Tap a gear card to open its detail and service information.
- Tap the minus button (or, on iPhone and iPad, press and hold a card) to enter editing mode and remove items.

When no equipment has been recorded, the section shows a placeholder inviting you to add some.

## Photos and marine life

Photos and the marine life seen on the dive each have their own tab, after **Gas**:

- **Photos** — the dive's photos in a grid, with buttons to add and remove photos and a full-size viewer. See [Dive Photos](Dive-Photos).
- **Marine Life** — the species seen on the dive as cards, with their quantity, and a sheet to add several critters from your species catalogue at once. See [Species Catalogue and iNaturalist](Species-Catalogue-and-iNaturalist).

The pencil button on these two tabs shows **Editing Not Available**, because photos and marine life are added and removed with the buttons on their own cards.

## Notes

The last card shows any free-text notes you recorded for the dive. It displays a dash when no notes have been added.

## Editing

Use the pencil button at the top of the view to open the edit sheet for the Overview tab, where the fields shown here can be changed. These are the same fields available when [adding a dive manually](Adding-a-Dive-Manually). Equipment is managed directly from its section using the plus and minus controls described above, and photos and marine life from their own tabs.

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
- [Dive Photos](Dive-Photos)
- [Species Catalogue and iNaturalist](Species-Catalogue-and-iNaturalist)
- [Exporting a Dive](Exporting-a-Dive)
- [BlueDive on Mac](BlueDive-on-Mac)
