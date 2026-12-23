# Dive Detail — Overview Tab

Tapping a dive in your logbook opens its Dive Detail view, organized into tabs. The **Overview** tab (chart-line icon) is the default landing tab and gives you a complete summary of the dive at a glance.

## The tab bar

By default, the tabs appear in this order: **Overview**, **Site Details**, **Conditions**, **Gas**, **Deco & O₂** (see [Dive Detail — Deco & O₂ Tab](Dive-Deco-O2-Tab)), **Equipment**, **Photos**, **Marine Life**, **Notes**, and **Samples**. The **Samples** tab is hidden until you turn it on (see [Dive Detail — Samples Tab](Dive-Samples-Tab)).

### Choosing and ordering the tabs

In **Settings → Dive Profile → Dive Detail Tabs** you can reorder the tabs and switch off the ones you do not use:

- Each tab has a switch to show or hide it. **Overview** always comes first and is always shown (it is marked **Always shown**).
- **On iPhone and iPad**, drag a tab by its handle to move it. **On Mac**, choose a number from the position pop-up at the end of the tab's row.
- **Restore Default Layout** puts the tabs back in their default order, shows every tab again and turns the **Samples** tab off. It is greyed out while the default layout is in use.

The layout is kept on each device and is not synced through iCloud. A dive opened directly on a tab you have hidden (for example **Marine Life**, from a species page) opens on **Overview** instead.

When the tab bar is wider than the screen (typically on iPhone), a translucent arrow appears on each edge that still has hidden tabs, and the tabs beneath it fade out. Tap an arrow to bring the next hidden tab into view — this scrolls the bar without changing the tab you're viewing. Selecting a tab, or opening a dive directly on a later tab (for example **Marine Life**, from a species page), centres that tab in the bar. When every tab fits, as is usual on iPad and Mac, no arrows are shown.

## The dive header

A line under the tab buttons always shows which dive is open, whatever tab you are on: the **dive number** badge and the **site name**. It stays in place while you scroll and switch tabs. A long site name is shortened with "…" rather than wrapped.

Where the dive's **date and time** appear depends on the space available:

- **iPhone** (in any orientation) and **iPad in a narrow Split View** — the date is shown centred in the navigation bar at the top of the screen, so the line under the tabs gives its whole width to the site name. On small iPhones at the largest text sizes, the date falls back to a short numeric form (for example "9/18/26, 9:44 AM").
- **iPad (full screen) and Mac** — the date is on the right of the same line as the dive number and site name.

The date follows the language you chose in **Settings → Appearance & Language → Language**. It is the time your dive computer recorded, read in the time zone the dive was imported in, so it shows the same on every device and wherever you are (see [Dive Times & Time Zones](Dive-Times-and-Time-Zones)).

When BlueDive doesn't know that time zone (a dive saved in BlueDive before version 2.3, or imported from a file without one), an orange clock and **Time zone missing** appear under the dive number and site name. Tap it to open the **Edit Dive** sheet, where the **Import Time Zone** row records it (see [Import Time Zone](#import-time-zone) below). The line goes away once the zone is recorded.

## Moving between dives

When you open a dive from your logbook, you can move to the previous or next dive without going back to the list: swipe left or right from the edge of the screen to slide to the next or previous dive. VoiceOver users can reach the same "Previous dive" and "Next dive" actions from the accessibility actions menu, without needing to perform the swipe gesture. Navigation stays within the diver currently selected by the diver filter and respects any active filters, so you move only through the dives visible in your list — not through every dive in the logbook.

The dive header slides with the dive, so the number, site name and date always reflect the dive you are currently viewing.

**On Mac:** use the **Previous dive** and **Next dive** arrow buttons in the toolbar instead of swiping. See [BlueDive on Mac](BlueDive-on-Mac).

## Summary and dive profile

The top card summarizes the dive and shows its depth profile:

- A **duration badge** (green) showing the dive time in hours and minutes, and, when applicable, a **surface interval badge** (orange) showing the time since your previous dive.
- The **location and country** of the dive (or "Unknown location" when neither is set).
- A **star rating** (out of five) for the dive, shown in the top-right corner.
- The **depth profile chart** — depth plotted over time.

The dive number, site name and date are not repeated in this card: they are in the dive header above.

When your dive includes recorded profile data from a dive computer, the depth line is colour-coded by how quickly you ascended:

- **Fast ascent** — sections where you rose between 10 and 18 m/min (33–59 ft/min) are drawn in orange.
- **Dangerous ascent** — sections where you rose at 18 m/min (59 ft/min) or faster are drawn in red.

Points where you switched gas are marked along the depth line (labelled **G1**, **G2**, and so on).

The depth scale always reaches the deeper of the dive's recorded maximum depth and its deepest profile sample, so no part of the profile is ever cut off — even when your dive computer recorded a maximum slightly different from its logged samples. The plot ends on the depth gridline at or just below that deepest point. The time axis covers the longer of the recorded profile and the dive time.

**On Mac and on a wide iPad:**

- The legend sits on one line (its groups separated by "|") when the window is wide enough, falling back to two lines, then to the usual stacked layout. On iPad this applies in a wide window — full screen, or a wide Split View or Stage Manager window — below the accessibility text sizes.
- The chart grows with the window height: it takes about 45 % of the visible height, between 300 and 600 points, and follows rotation and resizing. On iPad this needs the dive page to be at least 900 points wide (the Mac window's minimum), so iPad mini or an 11-inch iPad in portrait, narrow windows and accessibility text sizes keep the standard 300-point chart.

iPhone keeps the stacked legend and the 300-point chart.

### Extra metric overlays

Depth is always shown on the chart and has no button of its own: the note beneath the buttons, "Depth is always displayed on the chart", starts with a short cyan line matching the depth profile. The buttons above the chart, in this order — **Temperature**, **NDL**, **GF**, **Pressure**, **PPO₂**, **Deco**, **Heart Rate** (only on dives with a heart rate, see below) and **Photos** — show text only. On every device they flow over as few centred lines as the width allows, evened out (for example four and four rather than seven and one): usually one line in a wide Mac or iPad window, two on iPhone, more at large text sizes.

**Temperature**, **Pressure**, **NDL**, **GF**, **PPO₂** and **Heart Rate** each add **one** extra metric at a time as a second line sharing the same plot; turning one on turns the others off. The metric you choose is remembered and applies to every dive's chart. A button is dimmed when the dive has no data for it. When a button's full label doesn't fit on a line, it shortens — **Temperature** becomes **Temp.**, **Pressure** becomes **Press.** and **Heart Rate** becomes **HR**.

The extra metric is read against the **right-hand axis**. Its values sit on the same gridlines as the depth scale on the left: each depth gridline carries a round value of the metric (for example every 50 bar, every 2 °C, or every 10 minutes of NDL), marked by a small triangle in the metric's colour pointing at its line. BlueDive chooses the depth grid and the metric's scale together for each dive, so every gridline is labelled and the line fills the plot. Because of this, the depth labels on the left can change slightly when you switch to another metric.

- **Pressure** starts no lower than 0, in round steps of at least 10 bar (100 psi). On a dive with several tanks, each tank has its own line.
- **Temperature** is labelled in whole degrees.
- **NDL** is labelled in whole minutes and never above 99: readings of 99 minutes or more are drawn on the top line, labelled "99min". The line starts at the first reading above 0. A dive whose NDL is 0 on every sample (as some files write for a computer that records none) counts as having no NDL: the **NDL** button is dimmed. The stored zeros are unchanged and still shown in the Samples tab.
- **GF** and **PPO₂** are described below.

When the dive has no usable readings for the metric, a standard scale is used instead (for example 0–300 bar for pressure, or 0–100 min for NDL).

The legend beneath the chart always includes the depth line's ascent-rate colour key (Normal/Fast/Dangerous). It also names the extra metric you chose with the range recorded on this dive, lowest to highest — one entry per tank for pressure on a multi-tank dive (**T1 Pressure**, **T2 Pressure**, …) and one entry per O₂ sensor for PPO₂ when the dive has sensor readings — and lists **Gas switch** when the dive has gas changes, the Deco entries described below when Deco is shown, and the setpoint entries on CCR dives. Touch and drag across the chart (or hover on Mac) to see the values at that moment in a tooltip.

When your dive computer recorded them, the tooltip also shows the **time to surface** ("TTS 12 min") and, with **Pressure** selected, the **remaining bottom time** from air integration ("RBT 25 min"). Both are shown exactly as the dive computer reported them, rounded up to the next whole minute, and are never estimated; see [Dive Detail — Samples Tab](Dive-Samples-Tab) for which dives have them.

In a short chart — for example the profile preview above the dive list — the tooltip spreads its rows over several side-by-side columns when one column would be taller than the chart, and it always stays within the chart's width.

### PPO₂ overlay

Selecting **PPO₂** overlays your oxygen partial pressure on the chart as a second line. Its scale runs from 0 on the surface line, increasing downward, in quarter-bar steps fitted to the highest value of the dive (including the setpoint on CCR dives); a 0–1.5 bar scale is used only when the dive has no PPO₂ at all. Values are taken directly from your dive computer when available; otherwise PPO₂ is calculated from the active gas mix and depth. The legend shows the range of PPO₂ on the dive (for example "PPO₂: 0.21-1.40 bar"). When you touch and drag across the chart, the tooltip shows the PPO₂ at that point, colour-coded by zone:

| Colour | Range | Zone |
|--------|-------|------|
| Cyan | < 0.18 bar | Hypoxic |
| Green | 0.18 – 1.4 bar | Safe |
| Orange | 1.4 – 1.6 bar | Caution |
| Red | > 1.6 bar | High |

For CCR dives with per-sensor O₂ data, the chart shows one coloured line per sensor cell (S1, S2, S3) instead of a single PPO₂ line — useful for spotting a cell that is drifting or reading low. The legend lists each sensor with the range it reported (for example "S1 PPO₂: 0.68-1.74 bar"), and the tooltip shows the voted PPO₂ alongside each individual sensor's value at the selected point. During an open-circuit bailout, where the cells recorded nothing, the bailout gas's calculated PPO₂ is drawn dotted and lighter, so it can't be mistaken for a cell reading. The cell lines break at each switch between the loop and open circuit instead of bridging the bailout. OC dives are unaffected.

### Heart Rate

When your dive computer recorded your heart rate (for example with a heart rate belt), a **Heart Rate** button appears above the chart. It draws the heart rate as a thin pink line, read in beats per minute on the right-hand axis, fitted to the dive's readings. The line shows the readings exactly as recorded, never smoothed or filled in: it breaks where the readings stop for more than a minute (or three sample intervals on dives that log less often), and a lone reading is drawn as a dot. The legend shows the lowest and highest heart rate of the dive (for example "Heart Rate: 90–127 bpm"), and the tooltip shows the reading the line shows at the cursor (for example "Heart rate 108 bpm"), with nothing in a gap.

Because the selected metric applies to every dive's chart, the **Heart Rate** button stays visible, dimmed, on dives without a heart rate while it is selected, so you can see why no line is drawn.

Heart rates come from Bluetooth downloads and from UDDF, Subsurface, Garmin FIT and BlueDive files (see [Importing Dives From a File](Importing-Dives-From-File#dive-time-setpoints-surface-pressure-tts-and-rbt)), and from the [MacDive migration script](Migrating-From-MacDive).

### CCR setpoints

When your dive computer recorded the CCR setpoint, the chart shows it whatever metric you have selected:

- A square marker on the depth line wherever the setpoint changes, with a chip giving the new value (for example **SP 1.30**) — including the return to the loop after a bailout.
- A **Setpoint** row in the tooltip with the setpoint in effect at that moment (for example "Setpoint 1.30 bar"). There is no setpoint row while you are on open circuit.
- A **Setpoint change** entry in the legend.

With **PPO₂** selected, the setpoint is also drawn as a dashed step line on the PPO₂ scale, which breaks at bailouts, and the legend adds the **Setpoint** range. On the loop, the chart shows only the PPO₂ your computer recorded, never a value calculated from the gas.

### GF99 and Surface GF

Selecting **GF** (magenta) draws two values that BlueDive calculates along the profile with its own Bühlmann ZHL-16C tissue model:

- **GF99** (solid line) — how close your leading tissue was to its M-value at your current depth, as a percentage.
- **Surface GF** (dashed line) — what that percentage would have been had you surfaced at that moment.

They are read on a percentage scale on the right-hand axis, which always reaches at least 100 % (the raw Bühlmann limit). A dotted line marks the GF High your dive computer recorded for the dive, read from its algorithm (for example "Bühlmann GF 40/85" draws it at 85 %), with a **GF High** entry in the legend. Dives without a recorded GF High (RGBM, DSAT, no algorithm, or "GF 0/0") have no dotted line. Values at or below 0 % — when your tissues were not supersaturated — are drawn on the 0 % line and shown as "≤ 0 %" in the tooltip. The tooltip shows both values at the cursor, and the legend shows the highest GF99 and Surface GF of the dive, with the note "Calculated by BlueDive (Bühlmann ZHL-16C)".

**Repetitive dives:** the nitrogen loading from the same diver's earlier dives is carried over. Dives are chained back as long as each one ended less than 48 hours before the next one started, with the surface intervals breathed on air; the legend then shows "Earlier dives included:" with the number of dives. If an earlier dive in that series can't be calculated (no profile or unknown gas), the dive starts with clean tissues and the legend says so.

The calculation uses only what the dive recorded: its profile, its tanks' gases and gas switches, the surface pressure recorded by your dive computer (or, when there is none, the pressure for the site's altitude — sea level when no altitude is set; see [Dive Detail — Conditions Tab](Dive-Conditions-Tab)), and the water type (salt water when not set). On CCR dives, the loop uses the PPO₂ your computer recorded (the voted value, else the O₂ cells), or the setpoint where no PPO₂ was recorded — the legend then says "Setpoint used where no PPO₂ was recorded". When the gas can't be known (for example a tank with no O₂ recorded), no GF is shown rather than a guess, and the legend reads "GF could not be calculated for this dive". The GF button is dimmed for dives with no tank gas or no recorded profile. Nothing is calculated while the button is off.

GF99 and Surface GF do not depend on any GF low/high setting. **They are calculated by BlueDive, not reported by your dive computer, and are not a substitute for it.** Nothing is stored, exported or synced.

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
- **Serial** — the computer's serial number. For a dive downloaded over Bluetooth, it is shown the way the computer shows it, for example in decimal on Scubapro, Suunto EON Steel, Halcyon, Oceanic and Aqualung computers (see [Serial numbers](Supported-Dive-Computers#serial-numbers)); a dive imported from a file shows the serial number written in the file.
- **Max** — maximum depth reached.
- **Average** — average depth.
- **Duration** — the dive time. When your dive computer or the imported file recorded it to the second, it is shown with its seconds (for example "1h 08m 34s"); otherwise in hours and minutes (for example "1h 09m").
- **Profile Time** — the length of the recorded depth profile, shown only when the dive has one. It can be longer than the duration, because many dive computers keep logging for a while after you surface.
- **Heart Rate** — shown only when the dive has a heart rate: the average of the readings your dive computer recorded, then the lowest and highest in parentheses (for example "108 bpm (90–127)"). The average is the plain mean of the readings.
- **Repetitive** — whether this was a repetitive dive (Yes or No).
- **RMV** — respiratory minute volume (your gas consumption rate).
- **SAC** — surface air consumption rate.
- **Min Temp** — the lowest water temperature recorded.
- **Gas Mix** — the gas used, listing each tank when there is more than one (for example, "Air / Nitrox 32%"). Unlike most cards on this page, this one defaults to "Air" rather than a dash when the dive has no tanks recorded at all. A drysuit inflation bottle is not a breathing gas, so it is left out of this card and of the two pressure cards below (they list the same tanks in the same order); a dive whose only tank is a drysuit bottle shows a dash.
- **Start Press.** — starting tank pressure, listed per tank when there is more than one.
- **End Press.** — ending tank pressure, listed per tank when there is more than one.
- **Weight** — the amount of weight carried.

Depths, pressures, temperatures, and weights all follow the units you set in your preferences. Most cards show a dash when the information isn't available — the exceptions are **Max** and **Average** depth, which show 0.0 instead of a dash for a dive with no recorded depth.

For dives downloaded over Bluetooth, **Max** and **Average** are the values your dive computer recorded itself whenever it provides them. A computer tracks its maximum depth continuously, so it can be slightly deeper than the deepest logged profile sample. Dives downloaded with an earlier version of BlueDive keep their values until you download them again.

RMV and SAC need enough data to calculate. When a value can't be computed, the card shows a dash with the reason in brackets on the same line, so it keeps the height of the other cards: **— (CCR)** when the dive's only tanks with a size and start and end pressures are a rebreather's oxygen or diluent cylinders (a bailout tank with those values still gives an RMV and SAC), **— (drysuit)** when they are only drysuit bottles, **— (computer data)** when a dive with several tanks lacks dive-computer profile data, or **— (usage time)** when a dive with several tanks is missing their usage times. Otherwise (for example a single tank without its pressures) the card shows a plain dash. The full explanation is read by VoiceOver and, on a Mac, shown when you hold the pointer over the card.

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

**On Mac, and on iPad when the dive page is at least 900 points wide (see above):** this card is laid out in two columns. VoiceOver reads the left column first, then the right one.

## Equipment and notes have moved

A dive's equipment and its notes each have their own tab:

- **Equipment** (after **Deco & O₂** by default) — the gear used on the dive and its total weight. See [Dive Detail — Equipment Tab](Dive-Equipment-Tab).
- **Notes** (after **Marine Life** by default) — the dive's notes in full, optionally formatted as Markdown. See [Dive Detail — Notes Tab](Dive-Notes-Tab).

Where their cards used to be, at the bottom of the Overview, an **Equipment Has Moved** banner ("Equipment now has its own tab.") and a **Notes Have Moved** banner ("Notes now have their own tab.") point to the new tabs. Tap a banner to open its tab from the top. Tap its **X** to hide it for good on this device; each banner is hidden separately. A banner is not shown while its tab is hidden in **Dive Detail Tabs**.

## Photos and marine life

Photos and the marine life seen on the dive each have their own tab, after **Equipment**:

- **Photos** — the dive's photos in a grid, with buttons to add and remove photos and a full-size viewer. See [Dive Photos](Dive-Photos).
- **Marine Life** — the species seen on the dive as cards, with their quantity, and a sheet to add several critters from your species catalogue at once. See [Species Catalogue and iNaturalist](Species-Catalogue-and-iNaturalist).

The pencil button on these two tabs shows **Editing Not Available**, because photos and marine life are added and removed with the buttons on their own cards.

## Editing

Use the pencil button at the top of the view to open the **Edit Dive** sheet for the Overview tab, where the dive's details can be changed: diver, dive number, date and time, dive centre, guide/instructor, captain, boat, entry type, buddies, weight, dive types, rating and tags. For a dive you [added manually](Adding-a-Dive-Manually), the sheet also has **Dive Stats** (maximum depth, average depth and duration) and **Dive Computer** (name and serial number) sections; for a dive downloaded or imported from a file, these values come from the source and can't be edited. Notes are edited from the [Notes tab](Dive-Notes-Tab), equipment from the [Equipment tab](Dive-Equipment-Tab), and photos and marine life from their own tabs.

### Editing the date and time

The dive's date and start time can be changed directly from the Overview edit sheet. The picker shows hours and minutes, as your dive computer recorded them (read in the dive's import time zone). Any seconds recorded by your dive computer are kept exactly as they were — they are never discarded when you save.

Changing the date or time updates the dive's position in your logbook order. The Statistics dashboard, Calendar heatmap, and Dive Trips view all refresh to reflect the new date as soon as you save.

### Import Time Zone

Under **Date & Time**, the **Import Time Zone** row shows the time zone the dive was imported in (the zone of the device that downloaded or imported it, not necessarily the dive site's). Once recorded, it is read-only: it is what lets the time read back correctly anywhere. When it shows **Not recorded**, tap it to choose **At the Dive Site**, **Keep the Time Shown** or **Somewhere Else**. When the dive has photos that would move on its profile, saving asks whether to move them with the dive. To give all your older dives their zone at once, use **Settings → Data Management → Review Older Dive Times**. See [Dive Times & Time Zones](Dive-Times-and-Time-Zones#import-time-zone-in-the-dive-editor).

When you save a date, time, or diver-name change, BlueDive recalculates surface intervals (and dive numbers) for all dives by the affected diver(s) so they stay accurate — provided **Auto-update dive numbers** is turned on in Settings → Dive Sequence. (Changing the diver name re-sequences both the diver the dive left and the one it joined.) With that setting off, trigger a recalculation yourself from that page whenever you're ready — see [Settings Overview](Settings-Overview).

## Related pages

- [Dive Detail — Site Details Tab](Dive-Site-Details-Tab)
- [Dive Detail — Conditions Tab](Dive-Conditions-Tab)
- [Dive Detail — Gas Tab](Dive-Gas-Tab)
- [Dive Detail — Deco & O₂ Tab](Dive-Deco-O2-Tab)
- [Dive Detail — Equipment Tab](Dive-Equipment-Tab)
- [Dive Detail — Notes Tab](Dive-Notes-Tab)
- [Dive Detail — Samples Tab](Dive-Samples-Tab)
- [Dive Times & Time Zones](Dive-Times-and-Time-Zones)
- [Dive Photos](Dive-Photos)
- [Species Catalogue and iNaturalist](Species-Catalogue-and-iNaturalist)
- [Exporting a Dive](Exporting-a-Dive)
- [BlueDive on Mac](BlueDive-on-Mac)
