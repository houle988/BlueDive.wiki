# Edit Multiple Dives

**Edit Multiple Dives** changes the same fields on several dives at once — for example, the dive center and boat of a whole trip, a buddy you forgot to add, the site of a series of shore dives, or the gear you used all week. You choose the dives, turn on the fields to change, and BlueDive applies them to every selected dive. Fields you leave off keep each dive's own value.

## How to open it

- On the Dives tab, open the more options menu (**•••**) and choose **Edit Multiple Dives** (shown once you have two or more dives, in the menu's last group with **Merge Dives**).
- Or start from a dive: swipe it to the right and choose **Options → Edit Multiple Dives**, or choose **Edit Multiple Dives** in its context menu (right-click on Mac). The sheet then opens with that dive already selected (see [The Main Screen](The-Main-Screen#dive-options)).

The sheet has two pages: first the dives, then the fields.

## Page 1: choosing the dives

The first page, titled **Edit Dives**, lists the dives your Dives list shows, in the same order: the diver filter, the filters and the list's search all apply. Use them to narrow the list first (for example a Date filter for a trip, or a diver). If no dive is listed, the page shows **No matching dives**.

- **Selection** card — shows how many dives are selected, with a **Select All** button (it becomes **Select None** once every dive shown is selected).
- **Dives** card — one card-style row per dive: the country's flag, the dive number and the site, then the place, then the start date and time and the duration, as in the dive list. Tap a dive to select it or clear it; a selected dive is outlined and checked.

When more than five dives are listed, a search field appears above them. It searches the site name, location, country and dive number (typed as plain digits or as it is shown, with a "#" or your region's thousands separator), and the **×** button clears it. **Select All** and **Select None** act only on the dives the search shows. Dives the search hides stay selected and are edited too: an orange line under the count says how many (for example "3 hidden by the search").

Tap **Next** (available once at least one dive is selected) to choose the fields. The selection is fixed at that moment: the second page edits exactly those dives, even if the list changes meanwhile.

## Page 2: choosing the fields

The second page is titled with the number of dives being edited. Its fields are grouped by the dive page's tabs — **Overview**, **Site Details**, **Conditions** and **Equipment** — in the same cards and order as each tab's edit sheet.

Every field starts **off**. Turn on a field's switch to change it on every selected dive; its editor appears under the switch. Fields left off keep each dive's own value. A text field turned on and left empty is **cleared** on the selected dives; numbers and GPS coordinates use **Clear** instead.

### Overview

- **Diver** — with the names of your divers as suggestions. When **Auto-update dive numbers** is on (Settings → Dive Sequence), dive numbers and surface intervals are recalculated for the new diver and for the divers the dives are moved from, as when you move a single dive; dives without a diver are numbered as one group.
- **Operator** card — **Dive Center**, **Guide/Instructor**, **Captain**, **Boat** and **Entry Type**, each with suggestions from your logbook.
- **Buddies**
- **Weight** — in the unit the selected dives store it in (for example **Weight (kg)**).
- **Type & Rating** card — **Dive Types** and **Rating**.
- **Tags**

### Site Details

- **Copy from Existing Site** card (shown when your logbook has sites) — choose a site, decide with **Include GPS Coordinates (Entry & Exit)** whether its coordinates and altitude come too, then tap **Copy Site Information**. It turns on the site fields below and fills them with the chosen site's values; fields the site has no value for are left as they are. An altitude is converted into the selected dives' unit.
- **Location** card — **Site Name**, **Country**, **Location** and **Difficulty**.
- **Water** card — **Water Type** and **Body of Water**.
- **GPS Coordinates (Entry)**, with **Altitude** (in the selected dives' unit).
- **GPS Coordinates (Exit)**.

A GPS field set to **Set** offers **Pick on Map**, **Use Current Location** and, for the exit, **Same as Entry** (once the entry field sets coordinates), plus **Latitude** and **Longitude** fields. Its **Only Dives Without Coordinates** switch is on by default: dives that already have these coordinates, for example from their dive computer, keep them. Turn it off to replace the coordinates on every selected dive, including those recorded by a dive computer. **0, 0** is not accepted, since it marks a missing position.

### Conditions

- **Air Temp.** — in the unit the selected dives store it in.
- **Weather & Sea** card — **Weather**, **Wind**, **Wind Direction**, **Surface** and **Current**.
- **Visibility**

### Equipment

Turn on **Equipment Used**, then check the gear to apply. Only active gear is listed, by category, as in Edit Equipment. When you have gear groups, a **Quick Add** card lets you pick a gear group and tap **Apply Gear Group** to check the group's active items. If you have no active gear, the page says **No Equipment Available**; add it in the Equipment tab first.

## How each kind of field changes the dives

- **Lists** (Buddies, Dive Types, Tags and Equipment Used) offer **Add** (the default) and **Replace**:
  - **Add** adds the names (or the checked items) to each dive; names already on a dive are kept and not added twice.
  - **Replace** replaces each dive's names with these; leave it empty to clear them. For equipment, inactive items already on a dive are kept, since they can't be checked here; check none to clear the others.
  - A name typed but not added keeps **Apply** unavailable until you tap **Add** or clear the text.
- **Numbers** (Weight, Altitude, Air Temp.) and **GPS coordinates** offer **Set** and **Clear**. **Set** needs a valid value; **Clear** removes the value from every selected dive.
- **Choice fields** (Difficulty, Water Type, Weather, Wind, Wind Direction, Surface, Current) start with nothing chosen (**Choose…**), so turning one on never clears anything by itself: choose a value, or **Clear** to remove it from the selected dives.
- **Rating** also starts with nothing chosen: tap a star, or choose **No Rating** to clear the rating on the selected dives.

**Apply** stays unavailable while a field that is turned on is incomplete or invalid; a red note under the field says what is missing.

### Mixed units

BlueDive stores a dive's weight, altitude and air temperature in the units the dive was imported in, and these never change. So **Weight**, **Altitude** and **Air Temp.** are offered only when every selected dive stores them in the same unit: the value is typed in that unit and stored exactly as typed, without conversion. When the selected dives use different units, the field is greyed out with a note such as "The selected dives use different units (kg and lb)." To change it, select dives that share a unit.

## Applying the changes

Tap **Apply**. BlueDive first checks which dives would actually change, then asks you to confirm with **Edit Dives?**, saying how many of the selected dives will change (for example "12 of the 40 selected dives will be changed. This cannot be undone."). Only values that differ are written, so a dive that already has the new values is left untouched (and is not synced again). If no dive would change, a **No Changes** message says so.

With a large selection, a progress card shows **Checking … of … dives…** and then **Updating … of … dives…**; the sheet can't be closed until it is done. When the update finishes, the sheet closes. A dive deleted on another device while the sheet is open is skipped.

## Related pages

- [The Main Screen](The-Main-Screen)
- [Searching & Filtering Dives](Filtering-Dives)
- [Merging Dives](Merging-Dives)
- [Dive Detail — Overview Tab](Dive-Detail-Overview-Tab)
- [Dive Detail — Site Details Tab](Dive-Site-Details-Tab)
- [Dive Detail — Conditions Tab](Dive-Conditions-Tab)
- [Dive Detail — Equipment Tab](Dive-Equipment-Tab)
