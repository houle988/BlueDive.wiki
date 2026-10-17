# Filtering Dives

The filter sheet is available on the Dives tab (titled **Filters & Sort**, since sorting only applies to the Dives tab) and on the Map tab and Statistics dashboard (titled simply **Filters**, with no sort options). The Marine Life and Equipment tabs have filter sheets of their own — see [Species Catalogue and iNaturalist](Species-Catalogue-and-iNaturalist) and [Equipment Gear List](Equipment-Gear-List).

**On Mac:** the sheet uses the extra width — chip rows wrap onto as many lines as needed instead of scrolling sideways, **Depth range** sits beside **Minimum rating**, and the sort options are in two columns. See [BlueDive on Mac](BlueDive-on-Mac).

## How to open it

Tap or click the filter icon in the toolbar. The icon turns orange and shows a small badge with the number of active filters whenever one or more filters are active, so you can tell at a glance that the list isn't showing everything. On the Dives tab, the icon also turns orange when the sort order isn't the default (Date, newest first) — though sort alone never adds to the badge's count. Otherwise the icon is cyan.

## Sorting

At the top of the sheet, the Sort card lists four fields: **Date**, **Depth**, **Duration**, and **Dive #**. Every field can be sorted in either direction:

- Tap an unselected field to select it — it always starts descending (newest, deepest, longest, or highest dive number first).
- Tap the already-selected field again to reverse its direction.

The selected field is highlighted with a checkmark and shows a direction arrow next to its name — the arrow briefly pulses whenever a field becomes selected (including when the sheet first opens), unless Reduce Motion is turned on, as a hint that tapping again reverses it. VoiceOver announces the current direction ("Ascending"/"Descending") along with a hint describing what tapping the row will do.

The default is **Date**, descending (newest dives first). Dives with no recorded depth or duration sort to the end of the list when sorting that field ascending, rather than appearing first. Dives with no dive number sort to the end in either direction.

Your chosen sort field and direction are remembered and restored the next time you open the app. To return to the default sort, use **Settings → Data Management → Reset preferences** (see [Settings Overview](Settings-Overview)).

## Filters

Most sections build their chip options from your own logbook, so you only ever see values that actually appear in your data, and a category with no data of that kind is hidden automatically. This applies to Country, Dive type, Gas type, Tags, and Marine life. **Year**, **Depth range**, and **Minimum rating** are always shown regardless of your data, since they're plain numeric/star inputs rather than data-driven chip lists.

### Include / Exclude filters

Year, Country, Dive type, and Gas type each let you pick a single value from a row of chips. Tap **All** to clear the filter. Once you've selected a specific value, a small **Include / Exclude** switch appears — except Year, which has no **None** chip and always shows the switch once a year is picked. For Country, Dive type, and Gas type, selecting **None** hides the switch again (there's nothing to include/exclude when nothing is selected), and it resets back to **Include**:

- **Include** — show only dives that match the selected value.
- **Exclude** — hide dives that match the selected value (the selected chip turns orange to signal exclusion).

The individual categories:

- **Year** — filter by the calendar year a dive took place.
- **Country** — filter by the country of the dive site. A **None** chip is available to find dives with no country set.
- **Dive type** — filter by the dive types you've assigned to your dives, such as Reef, Wreck, Cave, or Night. The list is drawn from the types you've actually used. A **None** chip finds dives with no type set. A dive can carry several types, and it matches whenever the selected type is among them.
- **Gas type** — filter by the breathing gas used on the dive. Every tank counts, not just the first: the options include every gas used in any tank (so a gas used only as a deco or stage gas has its own chip), **Include** keeps dives where any tank uses the selected gas, and **Exclude** keeps dives where no tank uses it. The **None** chip shows dives that have no tanks recorded. Gas names (Air, Nitrox, Trimix, Heliox, Hypoxic) are shown in the app's language.

### Tags

Separate from Dive type, the **Tags** section lets you filter by any tags you've added to your dives. Like Dive type, the list of tags is built dynamically from your own data. Choose a tag to show only dives carrying it, tap **All** to clear the filter, or tap **None** to find dives with no tags. Tags do not offer an Include/Exclude switch.

### Marine life

The **Marine life** section filters by species logged on your dives. Start typing in the search field and matching species appear as suggestions (with an "and N more…" hint when there are more than eight matches). Tap a suggestion to add it; added species appear as removable chips. Only species already logged in your dives can be added — typing a name that matches nothing and pressing return simply clears the field.

When you've added more than one species, an **OR / AND** switch appears:

- **OR** — show dives where any of the selected species was sighted.
- **AND** — show dives where all of the selected species were sighted.

Species are matched by the name each sighting was recorded under, ignoring capitals.

**From Marine Life:** tapping **View Dives** on a species page, or on the group banner of the Marine Life tab, fills the Dives tab's **Marine life** filter (in OR mode) with every name that species — or every species in that group — was recorded under, then switches to the Dives tab. See [Species Catalogue and iNaturalist](Species-Catalogue-and-iNaturalist).

### Depth range

Enter a minimum and/or maximum depth to show only dives within that band. Leave both fields empty for "all depths," or fill in just one for an open-ended range (for example, a minimum only means "at least this deep"). If you set the minimum higher than the maximum, an orange warning stays visible for as long as the range is inverted — but the filter already treats the two values as a low-to-high band regardless of which field is larger, so your results are correct either way. Pressing Return in either field (with a hardware keyboard, or on Mac) also swaps the two numbers displayed in the fields to match; the on-screen numeric keypad on iPhone/iPad has no Return key, so this tidy-up doesn't happen there, but the filter itself doesn't need it to work correctly. The depth range does not have an Include/Exclude switch.

### Minimum rating

Filter to dives at or above a chosen star rating. Choose **All** for any rating, or select 1 to 5 stars to show only dives rated at least that highly.

## Resetting

When any filter is active, a reset button appears at the top of the sheet, labelled with the number of filters that will be cleared (for example "Reset 1 filter" or "Reset 3 filters"). Tapping it clears every filter and sets the Marine life switch back to OR.

Resetting filters does not change your sort order — sort is a saved preference rather than something tied to a single filtering session. To return sorting to the default (Date, newest first), use **Settings → Data Management → Reset preferences**.

## Which filters are kept

Unlike the sort order, filters are not saved:

- The Dives tab, the Map tab, and the Statistics dashboard each have their own filters — a filter set on one doesn't affect the others.
- Dives tab and Map filters stay in place while the app is running, and are cleared when you quit it.
- Statistics filters are cleared every time you close the dashboard.

## Searching

The search field on the Dives tab works alongside the filters: a dive must match both. See [The Main Screen](The-Main-Screen) for what the search looks at. To have the search also look in each dive's notes, turn on **Search dive notes** in **Settings → Dive Profile** (off by default). Notes are matched ignoring capitals and accents — for example "epave" finds "Épave" in a note — while the other search fields still match accents exactly. While the setting is on, the search field's placeholder also lists "notes"; with a large logbook, results can take a moment longer to appear.

## Diver filter

Separate from the Filters & Sort sheet, a **Diver filter button** appears on every screen that supports it (Dives, Map, Statistics, Trips, Marine Life, Calendar, Documents, Equipment, and Diver Profile) — regardless of how many divers you have logged. On the main tabs (Dives, Map, Equipment, Marine Life, and Documents), it sits at the leading edge of the toolbar, next to the Settings and iCloud sync status buttons. Tap it to switch between viewing **All Divers** or a single specific diver. The list of divers offered is the same everywhere: anyone with a logged dive, a piece of gear, a certification, or an insurance policy on file. When a named diver is selected, the button shows their initials in a colour badge so you can see at a glance whose log you're viewing. The choice is remembered across the app.

If the selected diver has no matching records, most screens name them directly in the empty state — Dives, Statistics, Calendar, Marine Life, Trips, Documents, and Equipment each show their own version (for example "No Dives for Anna," "No Trips for Anna," "No Equipment for Anna"). The two exceptions: the **Map** tab has no special empty state at all — it just shows a map with no pins — and **Diver Profile** shows the diver's name in its header with all-zero stats, but falls back to the generic (non-personalized) "No Certifications for Diver" / "No Insurance for Diver" for those two sections specifically.

On the Dives tab, when the diver filter is the only reason the list is empty (no search text and no other filters active), the empty state also offers a one-tap **Show All Divers** button. If search text or other filters are also active, the Dives tab instead shows its normal "No dives found" message; a **Clear filters and diver** button appears there too, but only once a filter (not just search text) is also active. Elsewhere, clear the diver filter by reopening the diver filter button and choosing **All Divers**.

## Related pages

- [Dive Logbook](The-Main-Screen)
- [Statistics Dashboard](Statistics-Dashboard)
