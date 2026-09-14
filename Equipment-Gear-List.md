# Equipment & Gear List

The **Equipment** tab tracks every piece of gear you own — tanks, suits, regulators, BCDs, and more — along with its usage and maintenance history.

## Categories
Gear is organised by category. The available categories are:

Wetsuit, Tank, First Stage, Second Stage, BCD/Backplate, Weights, Computer, Fins, Mask, Snorkel, Undersuit, Drysuit, Reel, Gloves, Backplate, Hood, Boots, Knife, Light, Compass, SMB, Wing, Transmitter, Analyzer, SPG, Whistle, Camera, Rebreather, Tool, and Other.

Each category has its own icon and colour so you can spot items at a glance in the list. When a gear item has a manufacturer set, BlueDive displays the brand logo if it is recognised — otherwise it falls back to the category icon. Recognised manufacturers include GoPro, Crest, Genesis, Scorpena, HOG, and DIRZONE, among many others.

## What's tracked per item
- Name, category, manufacturer, and model
- Serial number
- Purchase date, price, currency, and where it was bought
- Weight contribution (used in dive weighting calculations), in kilograms or pounds
- Next service due date
- Last service date, which is recorded when you mark the item as serviced
- A structured maintenance history (individual service records with date, description, and optional cost) and general notes
- Which diver the item belongs to
- Which dives it's been used on — BlueDive automatically tracks total dive count, total bottom time, and average time per dive for each item

## Adding equipment
1. Tap the **plus** button in the Equipment tab toolbar.
2. Choose a category from the picker.
3. Enter a name (at least two characters is required to save).
4. Optionally add the diver's name, manufacturer, model, serial number, purchase details, associated weight, and personal notes.
5. To be reminded about servicing, turn on **Set a maintenance reminder** and pick a planned service date. When set, BlueDive schedules a reminder notification for that date.
6. Tap **Add** to save the item.

As you type into the diver name, manufacturer, model, and store fields, BlueDive suggests values you have entered on previous items so you can reuse them with a single tap. The manufacturer field also suggests a built-in list of known dive brands — including HOG and DIRZONE — alongside the values you've entered before.

## Editing equipment
Tap any item in the list to open it, then choose to edit its details. The edit screen mirrors the add screen and also lets you mark the item **inactive**. When you turn a maintenance reminder off, its scheduled notification is cancelled; when you set or change the date, a new reminder is scheduled.

The add and edit screens let you set the **next service due** date. The **last service date** is recorded separately when you mark an item as serviced from its service screen — see [Gear Service & Maintenance](Gear-Service-and-Maintenance).

## Finding and filtering gear
- **Search:** Use the search bar to filter by equipment name or category.
- **Category filter:** A row of category chips appears above the list. Each chip shows how many items you own in that category, and tapping one narrows the list to just that category. Tap **All** to clear the filter.
- **Diver filter:** If you track gear for more than one diver, use the diver filter to show only one diver's equipment. The category chips and their counts update to reflect the selected diver.
- **Inactive gear:** Inactive items are hidden by default. When you have any inactive items, an eye button appears in the toolbar to show or hide them.

Items are grouped by category, and you can collapse or expand each category section.

## Service reminders
When any active item is due for service within the next 30 days or is already past due, a banner appears at the top of the list. There is a single banner at any time:

- **Service Upcoming** (orange) appears when items are approaching their service date but none are overdue yet.
- **Service Required** (red) appears when one or more items are past due, and it takes priority over the upcoming state.

The banner's summary line reflects your situation, for example "2 overdue, 1 due soon", "3 overdue", or "1 due soon". Individual list rows also show a coloured warning icon — orange when service is due within 30 days, red when it is due or overdue. See [Gear Service & Maintenance](Gear-Service-and-Maintenance) for details on how reminders work.

## Marking gear inactive
Gear can be marked inactive (e.g. retired or sold equipment) without deleting its history, so past dive and usage stats stay intact. Inactive items do not trigger service reminders.

## Deleting equipment
Swipe an item in the list to delete it. Deleting an item also cancels any scheduled maintenance reminder for it.

## Import & export
The overflow menu (the "…" button in the toolbar) includes options to export and import your gear.

- **Export** writes a file named `BlueDive_Gear_<date>.bluedive` containing all of your gear items, gear groups, and tank templates. Export is unavailable when you have no gear. A save sheet appears so you can choose where to store the file.
- **Import** gives you two options:
  - **BlueDive XML** — pick a previously exported BlueDive gear file. You can also tap the file directly in the Files app, Mail, or AirDrop — BlueDive navigates to the Equipment tab and starts the import automatically. Before anything is saved, a review screen shows exactly what will be added and what is already in your logbook. BlueDive skips anything that already exists so you don't end up with duplicates. If a gear group referenced items that could not be matched, those members are skipped and noted in the result. If the file can't be read or contains no gear data, an error message explains what went wrong.
  - **MacDive CSV** — import your gear directly from a MacDive CSV export. Tap the import button, choose your MacDive gear CSV file, then select the weight unit used in that export (kilograms or pounds). BlueDive imports all items from the file, including manufacturer, model, category, serial number, purchase information, and service dates.

This makes it easy to move your inventory between devices, migrate from MacDive, or keep a backup. In all cases BlueDive avoids creating duplicates — see [Gear Deduplication](Gear-Deduplication) for details on how items are matched.

## Gear Groups
Related items can be organised into **Gear Groups** (e.g. "Cold Water Setup" or "Travel Kit"). Open Gear Groups from the overflow menu — see [Gear Groups](Gear-Groups).

## Tank Templates
Reusable tank definitions are managed under **Tank Templates**, also available from the overflow menu — see [Tank Templates](Tank-Templates).

## Related pages
- [Gear Service & Maintenance](Gear-Service-and-Maintenance)
- [Gear Groups](Gear-Groups)
- [Tank Templates](Tank-Templates)
- [Gear Deduplication](Gear-Deduplication)
