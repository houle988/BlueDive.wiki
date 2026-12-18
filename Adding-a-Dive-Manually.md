# Adding a Dive Manually

If you don't have a Bluetooth-capable dive computer, or you're logging a dive from paper notes or memory, BlueDive lets you add a dive by hand.

Adding a manual dive is a two-step process: first you create the dive by choosing its date and time, then you fill in the rest of the details from the dive's own screen. There is no single long form to complete up front — instead, BlueDive creates a blank dive and lets you edit each category at your own pace.

## Step 1: Create the dive

Start by opening the new-dive control: tap the **+** button in the top toolbar of the Dives tab, then choose **Add a dive (Manual)**.

A **New Dive Date** sheet appears so you can set when the dive took place and, optionally, who dived it. A **Date & Time** picker lets you pick the day and the exact start time together — a calendar on iPhone and iPad; **on Mac,** a date and time field that opens a calendar when you click the date. An optional **Diver (optional)** name field below the picker lets you enter the diver's name up front — start typing and BlueDive shows autocomplete suggestions drawn from divers already in your logbook. The field starts with the diver selected in the diver filter (empty for All Divers), so the new dive stays in the filtered list and is numbered among that diver's dives; while you have not changed it, it follows a change of the diver filter. You can change or clear it, or leave it blank and set the diver later from the dive's detail screen.

The picker defaults to the current date and time. Adjust it to match your dive, then tap **Add** to create the dive (or **Cancel** to back out without saving). Choosing the correct date and time matters, because BlueDive uses it to place the dive in the right order in your logbook and to calculate the surface interval automatically (see below).

Once you tap **Add**, BlueDive creates the new dive and it appears immediately in your dive list. A few fields are filled in for you:

- **Dive number** is set to one higher than the highest number already in that diver's own logbook. Each diver in your logbook maintains their own independent dive number sequence. If **Auto-update dive numbers** is turned on in Settings → Dive Sequence, creating the dive also immediately re-sequences that diver's dive numbers in date order in the background, in case the new dive's date doesn't simply slot in at the end.
- **Diver** is taken from the name you entered in the New Dive Date sheet. If you leave it blank, the dive is created with no diver name — you can assign one later from the dive's detail screen.
- **Time zone** — the dive records your device's current time zone, so its start time reads back the same on any device and in any time zone. It appears read-only in the **Import Time Zone** row of the **Edit Dive** sheet. See [Dive Times & Time Zones](Dive-Times-and-Time-Zones).
- **Surface interval** is calculated automatically from the gap between this dive's start time and the end of that same diver's most recent earlier dive — dives by other divers are never used for this calculation. It is not something you enter by hand — if you later change the date and time (or diver name) via the Overview edit sheet, BlueDive recalculates surface intervals for the affected diver(s), provided **Auto-update dive numbers** is turned on in Settings → Dive Sequence.

All other fields start empty (or at zero) and are ready for you to fill in during Step 2.

## Step 2: Fill in the details

Open the newly created dive from your list to reach the [Dive Detail View](Dive-Detail-Overview-Tab). The details are organized into categories, shown as tabs:

- **Overview** — diver, dive number, date and time, dive centre, guide/instructor, captain, boat, entry type, buddies, weight, dive types, rating, and tags. For manually created dives, this tab also lets you enter the **maximum depth**, **average depth**, **duration**, and **dive computer name and serial number**.
- **Site Details** — site name, country, location, difficulty, water type, body of water, and GPS coordinates (entry and exit) plus altitude. You can also copy all of a site's information from a previously logged dive.
- **Conditions** — air temperature, weather, wind, wind direction, water temperatures, surface conditions, current, visibility, and the **Tide Height** and **Tide State** from your local tide table. If you use the online weather lookup, the weather, air temperature, and wind can be filled in for you from the dive's GPS coordinates — see [Online Weather](Online-Weather).
- **Gas** — tank and gas mix information, including the oxygen and helium percentages (typed in, or picked from the **Gas Type** menu of standard mixes), tank volume, and start/end pressures. You can draw on your saved [Tank Templates](Tank-Templates) if you have them.
- **Deco & O₂** — the decompression data your dive computer recorded, and the CNS and OTU oxygen exposure calculated from the dive's profile, so a manual dive without a profile mostly shows dashes here. See [Dive Detail — Deco & O₂ Tab](Dive-Deco-O2-Tab).
- **Equipment** — the gear you used, picked from your equipment list, a gear group, or another dive. See [Dive Detail — Equipment Tab](Dive-Equipment-Tab).
- **Photos** and **Marine Life** — add photos and the critters you saw from their own tabs, using the buttons on their cards. See [Dive Photos](Dive-Photos) and [Species Catalogue and iNaturalist](Species-Catalogue-and-iNaturalist).
- **Notes** — free-text notes about the dive, optionally formatted as Markdown. See [Dive Detail — Notes Tab](Dive-Notes-Tab).

To edit any category, select its tab and tap the **pencil** (edit) button. An edit sheet opens with the fields for that category (on the Overview tab, the **Edit Dive** sheet). Make your changes and tap **Save** to apply them, or **Cancel** to discard them. Repeat for as many categories as you need.

The depth-over-time profile chart (on the Overview tab) and the raw sample data table (on the **Samples** tab, shown only when it is turned on in Settings → Dive Profile → Dive Detail Tabs) both come from a dive computer and cannot be entered or edited by hand.

## Depth, duration, and computer fields

The depth, duration, and dive computer fields can only be edited on dives you created manually. For dives imported from a computer or a file, these values come straight from the source and are locked to preserve their accuracy. Because you created this dive yourself, the extra **Dive Stats** (**Max Depth**, **Avg Depth**, and **Duration (min)**) and **Dive Computer** (**Computer Name** and **Serial Number**) sections appear on the Overview edit sheet just for you.

Duration is stored in whole minutes: a decimal entry is rounded to the nearest minute (for example, 45.9 becomes 46). An entry that can't be read, or that is negative or far too large, is ignored and the stored duration is kept.

## Entering values

- Numeric fields accept both a period (`.`) and a comma (`,`) as the decimal separator, so you can type numbers the way you normally would.
- Many fields show a clear (✕) button to quickly empty them.
- A field you don't change keeps its stored value exactly when you save, even if it is shown rounded — editing one field never rounds the others.
- Several fields offer autocomplete suggestions drawn from your existing dives — for example diver names, buddies, dive types, tags, sites, and dive centres — so repeated entries are faster and stay consistent. Suggestions are gathered when the edit sheet opens, so a value saved on another device while the sheet is open appears the next time you open it.

### Buddies, dive types and tags

In the **Edit Dive** sheet, **Buddies**, **Dive Type** and **Tags** are lists: type a name in **Add a buddy**, **Add a dive type** or **Add a tag** and tap **Add** (shown in grey and unavailable while the field is empty). As you type, up to five matching names already used in your logbook appear below the field; tap one to add it. Each entry appears as a chip with an ✕ to remove it.

Capitals are ignored when checking for duplicates: if the dive already has "Reef", adding "reef" does nothing, and names already on the dive are not suggested. Names are always stored exactly as typed.

## Units

When you create the dive, each of its units — depth, temperature, pressure, volume, and weight — is taken from your display-unit preference for that measurement at that moment (for example metres, °C, psi, litres and kg if that is how your preferences are set), and the dive remembers each one as its stored unit. This stored unit cannot be changed after the dive exists, so mixing metric and imperial entries across your logbook is safe. Elsewhere in the app (the Overview and Site Details tabs, Statistics, and so on), values are always converted and shown in your current display-unit preferences; only the **edit sheet fields themselves** show and accept the dive's original stored unit, shown in the field label.

## After saving

The new dive behaves like any other entry in your logbook. It can be edited again at any time, merged with another dive (see [Merging Dives](Merging-Dives)), or exported to XML, UDDF, or PDF.

## Related pages

- [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
- [Importing Dives From a File](Importing-Dives-From-File)
- [Tank Templates](Tank-Templates)
- [Dive Detail — Deco & O₂ Tab](Dive-Deco-O2-Tab)
- [Dive Times & Time Zones](Dive-Times-and-Time-Zones)
- [Merging Dives](Merging-Dives)
- [Filtering Dives](Filtering-Dives)
