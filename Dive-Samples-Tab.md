# Dive Detail — Samples Tab

The **Samples** tab (icon: waveform) exposes the raw, time-stamped profile data recorded by your dive computer. It shows the units the dive was imported in, the sync fingerprint that identifies it, and a full table of every measurement point captured during the dive.

## Sections

The tab presents its information in three stacked sections, in this order:

### 1. Imported Data Format
A four-cell grid summarising the units the dive was originally imported in. BlueDive stores each dive exactly as it was imported and never rewrites these values, so this section tells you the source units regardless of the display units you have chosen in preferences.

The grid shows:
- **Distance** — the unit used for depths (for example, metres or feet).
- **Temperature** — the unit used for temperatures.
- **Pressure** — the unit used for tank pressures.
- **Volume** — the unit used for tank volumes.

For how these interact with the units you see elsewhere in the app, see [Units & Preferences](Units-and-Preferences).

### 2. Fingerprint
The sync fingerprint associated with this dive, displayed as a spaced hexadecimal string that you can select and copy. A copy button sits at the top-right of the section; tapping it copies the fingerprint and briefly shows a checkmark to confirm. When a dive has no fingerprint, this section shows a dash. See [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints).

### 3. Raw Data
A horizontally scrollable table of every sample recorded during the dive. The section header shows the total number of points (for example, "Raw Data (240 points)"). Rows alternate shading for readability, and each column has a fixed heading:

- **Time** — the elapsed time of the sample.
- **Depth** — the depth at that moment.
- **Temp.** — the water temperature, or a dash when none was recorded.
- **Pressure** — tank pressure. With a single tank the column is labelled **Press.**; when multiple tanks are present, each gets its own column (**T1**, **T2**, and so on), with a dash where a given tank has no reading.
- **PPO₂** — the oxygen partial pressure, or a dash when none was recorded. For dives with per-sensor PPO₂ data from a CCR rebreather, individual O₂ cell columns appear alongside the composite value — labelled **S1**, **S2**, **S3**, and so on — each colour-coded by its oxygen partial pressure level.
- **CNS** — the oxygen toxicity (CNS) percentage at that moment, or a dash when none was recorded. Where the dive computer reports it, CNS is now tracked per sample, in addition to the dive's overall CNS % shown on the [Gas tab](Dive-Gas-Tab).
- **NDL** — the remaining no-decompression limit in minutes, or a dash when none was recorded.
- **Ceiling** — the decompression ceiling depth at that moment, or a dash when the dive computer doesn't report one.
- **Stop** — the remaining time for the next mandatory decompression stop, or a dash when none is owed.
- **Gas** — the active tank at that moment, shown as a tank label such as **T1** or **T2**, or a dash when unknown.
- **Events** — any events the dive computer flagged at that point, listed together and separated by commas.

The events that can appear in the **Events** column are:
- **Ascent** — an ascent-rate warning.
- **Violation** — a decompression violation.
- **Deco** — a decompression stop was required.
- **Gas Chg** — a gas change.
- **Bookmark** — a marker you or the computer placed.
- **Safety** — a safety stop (shown as **Safety (M)** when mandatory).
- **Ceiling** — a ceiling violation.
- **PPO₂** — an oxygen partial-pressure warning.
- **Deep Stop** — a deep stop.

## No samples?
Manually-entered dives have no continuous profile, so this tab shows a placeholder instead of the sections above:

> **No samples available**
> Import a dive from your dive computer to see detailed data.

## Related pages
- [Dive Detail — Overview Tab](Dive-Detail-Overview-Tab)
- [Dive Detail — Gas Tab](Dive-Gas-Tab)
- [Exporting a Dive](Exporting-a-Dive)
