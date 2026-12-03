# Dive Detail — Deco & O₂ Tab

The **Deco & O₂** tab (lungs icon, after the [Gas tab](Dive-Gas-Tab)) brings together a dive's decompression data and its oxygen exposure. It has two cards: **Decompression & Algorithm** and **Oxygen Exposure**.

Decompression data comes from your dive computer; CNS and OTU are calculated by BlueDive from the dive profile. Nothing on this tab is edited by hand: the tab's edit button shows a note explaining where the values come from.

Before BlueDive 2.3, the decompression and CNS rows were on the Gas tab. The Gas tab shows a **Deco & O₂ Have Moved** banner ("Decompression, CNS and OTU now have their own tab."): tap it to open the new tab, or tap its **X** to hide it for good. Like the other dive tabs, it can be moved or hidden in **Settings → Dive Profile → Dive Detail Tabs**.

## Decompression & Algorithm

- **Algorithm** — the decompression model reported by the dive computer, such as "Bühlmann ZH-L16C" or "VPM-B". Shows a dash when none was recorded.
- **GF Low** and **GF High** — the gradient factors, shown as percentages. They are read from the algorithm description (for example, "ZHL-16C GF 40/85" gives a GF Low of 40% and a GF High of 85%) and appear only when the description contains them.
- **Dive Type** — **"With mandatory deco stops"** when the dive required decompression, or **"No-deco (NDL)"** when it stayed within the no-decompression limits.
- **Deco Stops** — a table of decompression stops, shown only when the dive required mandatory stops, with one row per stop:
  - **Depth** — the stop depth in your preferred depth unit.
  - **Duration** — how long the stop lasted.
  - **Type** — **Safety Stop**, **Deco Stop**, **Deep Stop**, or **NDL**.

  When the table doesn't fit (for example on a narrow iPhone at a large text size), each stop is shown as its own row with the labels repeated. VoiceOver reads each stop as a single item.

## Oxygen Exposure

This card shows the dive's two kinds of oxygen toxicity, each as a gauge measured against the limit that applies, with the parts it adds up from in a line below it.

### CNS O₂ Toxicity

The central-nervous-system oxygen exposure at the end of the dive, as a percentage with a status: **Low** (under 50%), **Moderate** (50% to under 75%), **High** (75% to under 100%), or **Critical** (100% or more). The gauge's colour follows the same bands: green, yellow, orange and red.

- The line below names its parts: **At start** (what is left of the dives of the previous 24 hours) and **This dive** (the dive's own exposure).
- A smaller row, **24 h, NOAA daily limit**, compares the dives that ended in the 24 hours before this dive ended with NOAA's 24-hour limits, with the same statuses and colours (**Low**, **Moderate**, **High**, **Critical**), or a dash when a dive in those 24 hours cannot be calculated.
- When the profile has no ppO₂ data to calculate from, the value your dive computer recorded is shown instead, with the note **Reported by the dive computer.** When the dive computer reported a CNS, the notes in **How These Are Calculated** show it ("The dive computer reported … (it may include CNS from earlier dives)").
- When there is nothing to show, the row shows a dash.

### OTU

The pulmonary oxygen exposure, in OTU (oxygen tolerance units), against NOAA's REPEX limits:

- The gauge is titled **OTU, Today** for a single day of diving, measured against NOAA's single-day limit (850 OTU), or **OTU, Day N in a Row** when you dived on several calendar days in a row, measured against the total allowed for the series. It shows **Within limit** or **Over limit**.
- A smaller row under it compares today's OTU with the daily figure: **Today, NOAA single-day limit** for a single day of diving, or **Today, average for N days in a row** (REPEX's daily average, a pace rather than a limit). It shows **Within limit** (single day) or **Within average**, **Above daily average** (yellow), or **Over limit** above 850 OTU (red), and a dash when a dive of the day cannot be calculated.
- The line below names its parts: **Earlier days**, **Earlier today** and **This dive**.
- **If you dive tomorrow** — how much you could still take the next day: "… OTU on average" (the daily pace to keep on a trip that continues) and "up to … OTU" (the most allowed for one more day). When less than the average is left, only "up to … OTU" is shown.

### How These Are Calculated

Tap **How These Are Calculated** to open the notes on the method (they close again when you move to another dive):

- CNS uses NOAA's 1991 single-exposure limits, extended down to 0.5 bar (Baker), from the profile's ppO₂. When this dive, or a dive in the 24 hours before it, went above NOAA's table (1.6 bar), a note explains that the limits are extended further there, then 1% is added every 4 seconds (Shearwater's method).
- The CNS carried over from earlier dives is what is left of the dives of the previous 24 hours, halved every 90 minutes at the surface, as dive computers do.
- OTU uses NOAA's REPEX limits: 850 OTU for one day of diving, and a total for a series of calendar days in a row.
- **A dive in this period has no ppO₂ data.** appears when an earlier dive that counts has nothing to calculate from; the values that depend on it show a dash.
- The notes also mention a 2025 consensus on CNS limits, which BlueDive does not apply.

These values are for your logbook only. BlueDive is not a dive planning tool: always follow your dive computer and your training.

## Earlier dives

CNS and OTU include your earlier dives of the same period, as recorded in your logbook (for the same diver). A dive missing from the logbook, or one whose time is wrong, changes the totals. See [Dive Times & Time Zones](Dive-Times-and-Time-Zones) for how dive times are kept.

**Merged dives:** a dive made of two merged dives counts the merged surface interval as time at the surface, so its CNS decreases across it. See [Merging Dives](Merging-Dives).

## On Mac and on a wide iPad

The **CNS** and **OTU** gauges sit side by side, and the deco stops get their own column beside the algorithm and dive type. On iPad this layout is used when the dive page is at least 900 points wide and the text size is below the accessibility sizes. See [BlueDive on Mac](BlueDive-on-Mac).

## Related pages

- [Dive Detail — Gas Tab](Dive-Gas-Tab)
- [Dive Detail — Samples Tab](Dive-Samples-Tab)
- [Merging Dives](Merging-Dives)
- [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
