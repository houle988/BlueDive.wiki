# Dive Detail — Gas Tab

The **Gas** tab covers the breathing gas, cylinders, tank pressures and consumption rates for a dive. It is organized into three cards: **Tanks**, **Tank and Gas Blend**, and **Pressure & Consumption**, with a **Tank Tools…** button above them when the dive has more than one tank.

Decompression data and oxygen exposure (CNS and OTU) have moved to their own tab, [Deco & O₂](Dive-Deco-O2-Tab). Until you dismiss it, a **Deco & O₂ Have Moved** banner at the bottom of the Gas tab says so: tap it to open the new tab, or tap its **X** to hide it for good. The banner is not shown when the Deco & O₂ tab is hidden in **Settings → Dive Profile → Dive Detail Tabs**.

Most of this information is populated from your dive computer during a [Bluetooth sync](Importing-Dives-Bluetooth-Sync). Manually-entered dives will have less of it filled in, but you can add and edit tanks yourself.

**On Mac and on a wide iPad:** the **Tank and Gas Blend** and **Pressure & Consumption** cards sit side by side. See [BlueDive on Mac](BlueDive-on-Mac). On iPad, the same layout is used when the dive page is at least 900 points wide and the text size is below the accessibility sizes (see [Dive Detail — Overview Tab](Dive-Detail-Overview-Tab)); iPhone and narrower iPad windows keep one column.

## Tanks

The **Tanks** card is where you choose which cylinder you are viewing.

- When a dive uses more than one cylinder, a count indicator (for example, "1 / 3") shows which tank you are currently viewing out of the total.
- The **Tank** menu lets you switch between cylinders. Each entry is labelled with its number and gas mix, followed by the tank's format when it has one, for example "1 — Air" or "2 — Nitrox 32% · Diluent (CCR)", so an oxygen or diluent cylinder can be told apart from a tank with the same mix. The Tank menu of Edit Gas, the Tank Tools pickers and the rows of Apply Tank Templates use the same labels.
- A dive without any tank shows an **Add Tank** button instead of the menu: it opens the edit sheet on a new tank (Air, with no other details yet), which is added to the dive when you tap **Save**.

Tanks are added and removed in the edit sheet (see [The Edit Gas sheet](#the-edit-gas-sheet)).

**On Mac and on a wide iPad:** the card's title, the count indicator and the **Tank** menu (or **Add Tank**) sit on one line. iPhone and narrower windows keep them stacked.

All of the cards below update to reflect the tank currently selected here.

### Tank Tools

When a dive has more than one tank, tap **Tank Tools…** above the Tanks card to fix tanks that were imported in the wrong order or with each other's readings:

- **Move Tank** — choose the tank and its **New Position**. With **Move All Tank Data** on, the tank moves with all its data: details, pressure readings and gas switches. With it off, only the tank's details move (gas, volume, start and end pressures…); the pressure readings and gas switches stay at their positions. BlueDive asks you to confirm with **Move Tank?**.
- **Swap Pressure Readings** — choose two tanks (**With**) and tap **Swap Readings**. Only the pressure readings and the start and end pressures are exchanged; each tank keeps its gas. BlueDive asks you to confirm with **Swap Pressure Readings?**.

### The Edit Gas sheet

Tap the pencil button to open **Edit Gas**. It edits every tank of the dive in one sheet, starting with the tank selected on the tab. It has these sections:

- At the top, the same **Tank** menu as the Tanks card, to switch to another tank while editing. Each tank keeps its edits when you switch, and the Gas tab follows the tank you pick. A tank whose typed mix cannot be saved is marked with a warning symbol and "(invalid gas mix)" in the menu, so you can find it. Below the menu:
  - **Add Tank** — adds a new tank (Air, with no other details yet) after the others and selects it.
  - **Apply Tank Templates…** — fills several tanks at once from your [Tank Templates](Tank-Templates), and adds new tanks from them (see [Apply Tank Templates](#apply-tank-templates)). While you have no tank template, this row is **Create Tank Template…** instead: it opens the new-template form, with its **Diver** field starting with the dive's diver; once you have saved a template, the **Copy from Tank Template** section appears.
  - **Remove Tank** — removes the tank you are currently editing. It appears only when the dive has more than one tank, so you can never remove the last remaining cylinder. A **Remove Tank?** confirmation names the tank first: when you save, its pressure readings in the dive profile are deleted with it, and the parts of the dive breathed from it are calculated with another tank's gas. A tank added in this sheet is removed without asking while you have entered nothing for it; otherwise the confirmation says that what you entered for it is discarded.
- **Copy from Tank Template** — only when you have saved [Tank Templates](Tank-Templates): choose a **Template**, then tap **Copy Tank Information** to fill in the tank's details from it, with the same rules as Apply Tank Templates (see below). When the template has a gas mix that differs from the tank's, an **Also copy gas mix** switch (named with the template's mix, for example "Also copy gas mix (Nitrox 32%)") also copies that mix. How the switch starts is set in **Settings → Dive Profile → Use the template's gas mix**; for a new tank you have not filled in yet, it starts on. After copying, the section's footer names the template applied.
- **Gas blend** — the **Gas Type**, **Oxygen (O₂)** and **Helium (He)**:
  - Type the oxygen and helium percentages, or use the steppers beside them. Each field has a clear button. Only whole numbers are accepted: O₂ from 1 to 100%, He from 0 to 99%, and the two together no more than 100%. While a value breaks a limit, a note under the section says which one ("Enter a whole O₂ percentage from 1 to 100%.", "Enter a whole He percentage from 0 to 99%." or "O₂ and He together cannot exceed 100%.") and **Save** is disabled.
  - The **Gas Type** menu picks a standard mix and fills in both fields: **Air**, **Nitrox 32%**, **Nitrox 36%**, **Nitrox 50%**, **Oxygen**, **Trimix 21/35**, **Trimix 18/45**, **Trimix 15/55** and **Trimix 10/70**. Any other mix you type is listed first, under its own name, and the menu shows a dash while the fields don't hold a valid mix.
  - A percentage you don't change keeps its stored value exactly (an imported 32.5% shown as 33% stays 32.5%).
- **Tank** — the volume, the **Service pressure** (shown as **Working Pressure** on the tab), the material and the format. The service pressure is needed only for tanks imported in cubic feet, to convert their capacity for RMV and SAC.
- **Pressure** — the start and end pressures.
- **Usage Time** — optional **Usage Start** and **Usage End** times, for more accurate RMV/SAC calculation.

Each field shows the unit the dive was imported in, which can't be changed. Pressures accept decimals (for example "206.8" or "206,8"). A pressure, volume, service pressure, or usage time you don't touch keeps its stored value exactly when you save, even though the field shows it rounded, and a tank you don't change is not rewritten.

**Save** stores the changes to every tank at once, including the tanks added and removed; **Cancel** discards them all. Save is disabled while any tank has an invalid gas mix. On iPhone and iPad, the sheet cannot be closed by swiping it down while it has unsaved changes: tap **Save** or **Cancel**.

### Apply Tank Templates

**Apply Tank Templates…** in Edit Gas opens a sheet with two sections:

- **Existing Tanks** — each tank of the dive (not shown for a dive without tanks), with a switch to apply a template to it and, while the switch is on, a menu to choose the template (turning the switch on chooses the first template in the list, or the one you chose before). Templates whose gas mix is within the suggestion tolerances of the tank's mix, and that contradict none of the tank's size, working pressure, material or format, are already chosen: a tank gets a template this way only when exactly one template matches it, and only from the templates for every diver and for the dive's diver (the menu still offers every template). When the chosen template's gas mix differs from the tank's, a **Gas Mix** choice offers **Keep** the tank's mix or **Use** the template's (each named with its mix, for example "Keep Air" / "Use Nitrox 32%"). A template the sheet chose itself always starts on Keep; a template you pick starts as set in **Settings → Dive Profile → Use the template's gas mix**, and a new tank you have not filled in yet starts on Use. **On Mac and on a wide iPad:** a tank's name, template menu and switch sit on one line.
- **Add Tanks** — a counter beside each template to add new tanks from it. New tanks are added after the others, in this order, each with its template's gas mix, or Air when it has none.

Tap **Apply** to fill the tanks (nothing is saved until you tap **Save** in Edit Gas), or **Cancel** to leave them as they were. After applying, the footer under Edit Gas's tank buttons (Add Tank, Apply Tank Templates…, Remove Tank) says what was done: how many tanks a template changed ("Templates applied to 2 tanks."), how many already had their template's values, and how many tanks were added from templates. It is cleared by the next apply, by **Copy Tank Information**, or by adding or removing a tank. A template replaces a tank's size, working pressure, material and format (converted to the dive's units), also values from the dive computer. It never clears a value the template leaves empty, and leaves a value as stored when the tank already has the same one (the same text ignoring capitals, or the same number as Edit Gas shows it). The start and end pressures and usage times are never changed, and manufacturer and model are not copied. A note says when part of a template is not copied:

- its size, when it has no working pressure to convert it to the dive's units;
- its working pressure without its size, on a dive in cubic feet, since a tank's size in cubic feet depends on its working pressure;
- its gas mix, when its percentages are outside the limits of Edit Gas (for example from an imported file).

The suggestion tolerances are set in **Settings → Dive Profile**: **O₂ tolerance** (±2 points by default) and **He tolerance** (±5 points by default); 0 chooses a template only for the same mix.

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
- **Format** — the cylinder configuration, one of **Single tank**, **Twinset**, **Sidemount**, **Pony**, **Stage**, **Bailout**, **Drysuit**, **Rebreather (other)**, **Diluent (CCR)**, **O₂ (CCR)**, or **Other**. A **Drysuit** bottle (suit inflation) and the **Diluent (CCR)** and **O₂ (CCR)** cylinders of a closed-circuit rebreather are left out of RMV and SAC, since their gas is not breathed or is breathed again on the loop; a **Bailout** tank (open-circuit gas carried on a rebreather dive) counts like any other. A drysuit bottle still appears on this tab, in the chart legend and in the PDF logbook, but it is not listed among the dive's gases (the dive list, the gas filters, and the Overview's Gas Mix and pressure tiles). Some imports fill in **Diluent (CCR)** and **O₂ (CCR)** when the dive computer or file says which cylinder is which; **Bailout** is never filled in by an import, so set it yourself. A diluent cylinder imported from a Garmin FIT file by an earlier version of BlueDive shows the format **CCR**; it is left out of RMV and SAC too. When the selected tank is a **Diluent (CCR)**, **O₂ (CCR)** or **CCR** cylinder, Pressure & Consumption shows the gas it fed the loop instead of RMV and SAC (see [Pressure & Consumption](#pressure--consumption)). When the selected tank is a drysuit bottle, RMV and SAC both show a dash with the note "Drysuit and CCR tanks are not included in RMV/SAC".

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

**Rebreather cylinders.** For a tank whose format is **Diluent (CCR)**, **O₂ (CCR)** or **CCR**, RMV and SAC are replaced by two rows:

- **Gas Used** — the gas the cylinder fed the loop, from its pressure drop and its water volume, in litres at surface pressure (cubic feet when your pressure unit is psi).
- **Consumption Rate** — that gas per minute (L/min or cu ft/min), over the tank's usage time when it has one and the dive has a profile, else over the whole dive.

There is no depth correction: a rebreather's gas use does not depend on depth the way open-circuit breathing does. A note under them says "Gas Used and Consumption Rate are the gas this cylinder fed the loop, at surface pressure. Rebreather gas is not included in RMV/SAC." They need the tank's size and a start pressure higher than its end pressure; otherwise they show a dash. Like RMV, they carry the asterisk (*) when the dive was not recorded in bar and litres.

When RMV is calculated from a dive that was not recorded natively in bar and litres, an explanatory footnote with an asterisk (*) appears — only RMV carries this footnote, SAC and other values don't. The wording depends on your current pressure display preference: with **PSI** selected, it names the stored units and notes that the working pressure was used to convert cubic feet to litres; with **bar** or **Pa** selected, it names the stored units and notes that RMV is only natively available in bar and litres.

## Decompression & oxygen exposure

The algorithm, gradient factors, dive type, deco stops, and the CNS and OTU are on the [Deco & O₂ tab](Dive-Deco-O2-Tab).

## Phantom tanks

Some dive computer brands report every gas slot configured on the computer, not just the cylinders actually used on the dive. If unused tanks appear here after a sync, see [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints). You can remove any extra cylinders with **Remove Tank** in the Edit Gas sheet (see [The Edit Gas sheet](#the-edit-gas-sheet)).

## Related pages

- [Dive Detail — Deco & O₂ Tab](Dive-Deco-O2-Tab)
- [Dive Detail — Samples Tab](Dive-Samples-Tab)
- [Tank Templates](Tank-Templates)
- [Importing Dives — Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
- [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints)
