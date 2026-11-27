# Dive Detail — Gas Tab

The **Gas** tab covers the breathing gas, cylinders, tank pressures, consumption rates, and decompression data for a dive. It is organized into four cards: **Tanks**, **Tank and Gas Blend**, **Pressure & Consumption**, and **Decompression & Algorithm**.

Most of this information is populated from your dive computer during a [Bluetooth sync](Importing-Dives-Bluetooth-Sync). Manually-entered dives will have less of it filled in, but you can add and edit tanks yourself.

**On Mac and on a wide iPad:** the **Tank and Gas Blend** and **Pressure & Consumption** cards sit side by side, and when the dive has deco stops recorded, they appear in their own column beside the algorithm, CNS, and dive type. See [BlueDive on Mac](BlueDive-on-Mac). On iPad, the same layout is used when the dive page is at least 900 points wide and the text size is below the accessibility sizes (see [Dive Detail — Overview Tab](Dive-Detail-Overview-Tab)); iPhone and narrower iPad windows keep one column.

## Tanks

The **Tanks** card is where you choose which cylinder you are viewing and manage how many cylinders the dive used.

- When a dive uses more than one cylinder, a count indicator (for example, "1 / 3") shows which tank you are currently viewing out of the total. It sits between the plus and minus buttons, so a tap meant for one never lands on the other.
- The **tank picker** menu lets you switch between cylinders. Each entry is labelled with its number and gas mix, for example "Tank 1 — Air" or "Tank 2 — Nitrox 32%".
- The green **plus** button adds a new tank. A new tank (Air, with no other details yet) is created, selected, and its edit sheet opens so you can fill in its details right away.
- The red **minus** button removes the tank you are currently viewing. It appears only when the dive has more than one tank, so you can never remove the last remaining cylinder.

All of the cards below update to reflect the tank currently selected here.

### Changing a tank's slot number

If a tank was assigned to the wrong position after import, you can reassign it — this only applies once the dive has more than one tank, since there's nothing to reorder with just one. Select the tank in the tank picker, then tap the pencil (edit) button to open its edit sheet, where a **Tank Slot** section appears with a **Tank Number** picker to move it to a different slot. The **Update Samples** toggle (on by default) automatically remaps tank pressures and the active-gas assignments in the dive profile to match the new order — leave it on unless you want to move the tank label without touching the profile data.

### The tank edit sheet

Select a tank and tap the pencil button to edit it. The sheet has these sections:

- **Tank Slot** — only on dives with more than one tank (see above).
- **Copy from Tank Template** — only when you have saved [Tank Templates](Tank-Templates): choose a **Template**, then tap **Copy Tank Information** to fill in the tank's details from it.
- **Gas blend** — the **Gas Type** (worked out automatically), **Oxygen (O₂)** and **Helium (He)**.
- **Tank** — the volume, the **Service pressure** (shown as **Working Pressure** on the tab), the material and the format. The service pressure is needed only for tanks imported in cubic feet, to convert their capacity for RMV and SAC.
- **Pressure** — the start and end pressures.
- **Usage Time** — optional **Usage Start** and **Usage End** times, for more accurate RMV/SAC calculation.

Each field shows the unit the dive was imported in, which can't be changed. Pressures accept decimals (for example "206.8" or "206,8"). A pressure, volume, service pressure, or usage time you don't touch keeps its stored value exactly when you save, even though the field shows it rounded.

## Tank and Gas Blend

This card shows the gas mix and physical specifications of the selected cylinder. Tank specifications can be filled in from your saved [Tank Templates](Tank-Templates).

- **Gas Type** — the breathing gas, shown as **Air**, **Nitrox** (with its oxygen percentage, e.g. "Nitrox 32%"), **Oxygen** (98% oxygen or more, with no helium; a 98% or 99% fill keeps its percentage, e.g. "Oxygen (99%)"), **Trimix** (with oxygen and helium percentages, e.g. "Trimix 21/35"), **Heliox** (when the mix contains only oxygen and helium with no nitrogen, e.g. "Heliox 21/79"), or **Hypoxic** when oxygen is below 21% and no helium is present.
- **Oxygen (O₂)** — the oxygen percentage of the mix.
- **Helium (He)** — the helium percentage of the mix.
- **Nitrogen (N₂)** — the remaining balance of the mix, calculated automatically from the oxygen and helium values.
- **Tank Volume** — the cylinder's water volume, shown in your preferred unit (litres or cubic feet). For a twinset, the volume is per cylinder, followed by the pair's total in parentheses, for example "12.9 L (25.8 L)"; RMV and SAC are calculated from that total, so the SAC is the twinset's own pressure drop per minute at the surface.
- **Double Tank** — **Yes** when the cylinder is a twin or double configuration, otherwise **No**.
- **Working Pressure** — the cylinder's rated working pressure, in your preferred pressure unit.
- **Material** — the cylinder material, such as Steel, Galvanized Steel, Aluminium, or Carbon.
- **Format** — the cylinder configuration, one of **Single tank**, **Twinset**, **Sidemount**, **Pony**, **Stage**, **Bailout**, **Drysuit**, **Rebreather (other)**, **Diluent (CCR)**, **O₂ (CCR)**, or **Other**. A **Drysuit** bottle (suit inflation) and the **Diluent (CCR)** and **O₂ (CCR)** cylinders of a closed-circuit rebreather are left out of RMV and SAC, since their gas is not breathed or is breathed again on the loop; a **Bailout** tank (open-circuit gas carried on a rebreather dive) counts like any other. A drysuit bottle still appears on this tab, in the chart legend and in the PDF logbook, but it is not listed among the dive's gases (the dive list, the gas filters, and the Overview's Gas Mix and pressure tiles). Some imports fill in **Diluent (CCR)** and **O₂ (CCR)** when the dive computer or file says which cylinder is which; **Bailout** is never filled in by an import, so set it yourself. A diluent cylinder imported from a Garmin FIT file by an earlier version of BlueDive shows the format **CCR**; it is left out of RMV and SAC too. When the selected tank is left out of RMV and SAC, both show a dash with the note "Drysuit and CCR tanks are not included in RMV/SAC".

Fields that have no data appear as a dash ("—"). When no tank details exist, the gas type defaults to Air with a standard 21% oxygen mix.

## Pressure & Consumption

This card shows how much gas was used from the selected cylinder and the resulting consumption rates.

- **Start Pressure** and **End Pressure** — the cylinder's pressure at the beginning and end of its use, in your preferred pressure unit.
- **Usage Start** and **Usage End** — the point in the dive when this cylinder began and stopped being used, shown as minutes and seconds. These rows appear whenever a usage time is set for the tank — typically recorded automatically by the dive computer on multi-gas dives, but you can also enter or adjust them by hand in the edit sheet.
- **RMV** (Respiratory Minute Volume) — your breathing rate expressed as gas volume per minute at the surface. When the selected cylinder is a double or twin, the label reads **RMV (double tank)**.
- **SAC** (Surface Air Consumption) — your breathing rate expressed as pressure drop per minute. When the selected cylinder is a double or twin, the label reads **SAC (double tank)**.

RMV and SAC cannot always be calculated. On a multi-tank dive, when a value is unavailable it shows a dash along with a short explanation:

- **"Multi-tank RMV/SAC requires dive computer data"** — appears when a dive uses more than one valid tank (volume plus start/end pressure recorded) but has fewer than 2 recorded profile samples to work from.
- **"Usage time required for per-tank RMV/SAC"** — appears when a dive uses more than one valid tank and the currently selected tank is missing a usage start or end time — unless that tank is a sidemount cylinder, in which case this check is skipped.

Outside those two multi-tank cases (for example, a single-tank dive that simply lacks enough data), RMV or SAC can still show as a plain dash with no explanatory text.

When RMV is calculated from a dive that was not recorded natively in bar and litres, an explanatory footnote with an asterisk (*) appears — only RMV carries this footnote, SAC and other values don't. The wording depends on your current pressure display preference: with **PSI** selected, it names the stored units and notes that the working pressure was used to convert cubic feet to litres; with **bar** or **Pa** selected, it names the stored units and notes that RMV is only natively available in bar and litres.

## Decompression & Algorithm

This card summarizes the decompression model and oxygen exposure for the dive.

- **Algorithm** — the decompression model reported by the dive computer, such as "Bühlmann ZH-L16C" or "VPM-B". Shows a dash when none was recorded.
- **GF Low** and **GF High** — the gradient factors, shown as percentages. These are read automatically from the algorithm description (for example, "ZHL-16C GF 40/85" yields a GF Low of 40% and a GF High of 85%) and only appear when the description contains gradient factor values.
- **CNS O₂ Toxicity** — your cumulative central-nervous-system oxygen exposure, shown as a percentage with a progress bar and a status label: **Safe** (under 50%), **Moderate** (50–75%), **High** (75% up to but not including 100%), or **Critical** (100% or more). Shows a dash when not recorded.
- **Dive Type** — a decompression indicator derived from the dive data. It reads **"With mandatory deco stops"** when the dive required decompression, or **"No-deco (NDL)"** when the dive stayed within no-decompression limits.
- **Deco Stops** — a table of decompression stops, shown only when the dive required mandatory stops, with one row per stop under three column headings:
  - **Depth** — the stop depth in your preferred depth unit.
  - **Duration** — how long the stop lasted.
  - **Type** — the kind of stop: **Safety Stop**, **Deco Stop**, **Deep Stop**, or **NDL**.

  When the table doesn't fit (for example on a narrow iPhone at a large text size), each stop is shown instead as its own row with the labels repeated. VoiceOver reads each stop as a single item.

## Phantom tanks

Some dive computer brands report every gas slot configured on the computer, not just the cylinders actually used on the dive. If unused tanks appear here after a sync, see [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints). You can remove any extra cylinders using the red minus button in the Tanks card.

## Related pages

- [Dive Detail — Samples Tab](Dive-Samples-Tab)
- [Tank Templates](Tank-Templates)
- [Importing Dives — Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
- [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints)
