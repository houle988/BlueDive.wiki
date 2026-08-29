# Dive Detail — Overview Tab

Tapping a dive in your logbook opens its Dive Detail view, organised into tabs. The **Overview** tab (chart-line icon) is the default landing tab and gives you a complete summary of the dive at a glance.

## Moving between dives

When you open a dive from your logbook, you can move to the previous or next dive without going back to the list: swipe left or right from the edge of the screen to slide to the next or previous dive. Swipe navigation stays within the diver currently selected by the diver filter and respects any active filters, so you move only through the dives visible in your list — not through every dive in the logbook.

The dive number and site name shown at the top always reflect the dive you are currently viewing.

## Header and dive profile

The top card summarises the dive and shows its depth profile:

- **Dive number and site name**, followed by the date and time and the location (site and country).
- A **duration badge** (green) showing the total dive time, and, when applicable, a **surface interval badge** (orange) showing the time since your previous dive.
- A **star rating** (out of five) for the dive, shown in the top-right corner.
- The **depth profile chart** — depth plotted over time.

When your dive includes recorded profile data from a dive computer, the chart also highlights how quickly you ascended:

- **Fast ascent** — sections where you rose faster than 9 m/min are shaded orange.
- **Dangerous ascent** — sections where you rose at 18 m/min or faster are shaded red.

### PPO₂ overlay

A **PPO₂** button above the chart toggles an optional partial pressure of oxygen overlay on the depth profile. When enabled, the profile is colour-coded by oxygen partial pressure:

| Colour | Range | Zone |
|--------|-------|------|
| Blue | < 0.18 bar | Hypoxic |
| Green | 0.18 – 1.4 bar | Safe |
| Yellow | 1.4 – 1.6 bar | Caution |
| Red | > 1.6 bar | High |

Values are taken directly from your dive computer's O₂ sensors when available; otherwise PPO₂ is calculated from the active gas mix and depth. The chart tooltip also shows the PPO₂ value at the point you are hovering over.

For CCR dives with per-sensor O₂ data, the chart shows one coloured line per sensor cell (S1, S2, S3) instead of a single PPO₂ line — useful for spotting a cell that is drifting or reading low. The tooltip shows the voted PPO₂ alongside each individual sensor's value at the selected point. OC dives are unaffected.

If temperature, tank pressure, or no-decompression limit (NDL) data was recorded, small companion charts appear beneath the profile showing the range for each (minimum to maximum) with a quick trend line. Toggle buttons above each companion chart let you show or hide it; on smaller screens or at larger text sizes, long labels abbreviate automatically — "Temperature" becomes "Temp." and "Pressure" becomes "Press." — while still showing the full label when space allows. When a dive has no recorded profile, a representative sample curve is shown instead.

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
- **Gas Mix** — the gas used, listing each tank when there is more than one (for example, "Air / Nitrox 32%").
- **Start Press.** — starting tank pressure, listed per tank when there is more than one.
- **End Press.** — ending tank pressure, listed per tank when there is more than one.
- **Weight** — the amount of weight carried.

Depths, pressures, temperatures, and weights all follow the units you set in your preferences. A card shows a dash when the information isn't available.

RMV and SAC need enough data to calculate. For dives with multiple tanks, a short message appears on these cards when a value can't be computed — either because the dive lacks dive-computer profile data, or because usage times for the tanks are missing.

## Dive Information

This section lists the people and details associated with the dive:

- **Dive #** — the dive's number in your logbook.
- **Diver** — the diver's name.
- **Buddy(ies)** — the buddy or buddies you dived with.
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

Species logged for this specific dive appear as chips showing the name and how many you saw:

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

When you save a date or time change, BlueDive automatically recalculates surface intervals for all dives by the same diver so they stay accurate. You can also trigger a full recalculation across all divers at any time from Settings.

## Related pages

- [Dive Detail — Site Details Tab](Dive-Site-Details-Tab)
- [Dive Detail — Conditions Tab](Dive-Conditions-Tab)
- [Dive Detail — Gas Tab](Dive-Gas-Tab)
- [Dive Detail — Samples Tab](Dive-Samples-Tab)
- [Exporting a Dive](Exporting-a-Dive)
