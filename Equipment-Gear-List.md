# Equipment & Gear List

The **Equipment** tab tracks every piece of gear you own — tanks, suits, regulators, BCDs, and more — along with its usage and maintenance history.

## The Equipment toolbar
Like every main tab, Equipment has the diver filter, **Settings** and iCloud sync status buttons at the top left. The buttons on the right belong to Equipment:

- **plus** — add a piece of equipment (accessibility label "Add Equipment").
- **Filter** — opens the Filters sheet (see [Finding and filtering gear](#finding-and-filtering-gear)). The button turns orange and shows the number of active filters while any are in use.
- **…** (More) — Tank Templates, Gear Groups, Export, and Import.

## Categories
Gear is organized by category. The available categories are:

Wetsuit, Tank, First Stage, Second Stage, BCD/Backplate, Weights, Computer, Fins, Mask, Snorkel, Undersuit, Drysuit, Reel, Gloves, Backplate, Hood, Boots, Knife, Light, Compass, SMB, Wing, Transmitter, Analyzer, SPG, Whistle, Camera, Rebreather, Tool, and Other.

Each category has its own icon and colour so you can spot items at a glance in the list. When a gear item has a manufacturer set, BlueDive displays the brand logo if it is recognized — otherwise it falls back to the category icon. Recognized manufacturers include GoPro, Crest, Genesis, Scorpena, HOG, and DIRZONE, among many others.

## What's tracked per item
- Name, category, manufacturer, and model
- Serial number
- Purchase date, price, currency (CAD, USD, EUR, GBP, CHF, AUD, JPY, or Other — CAD by default), and where it was bought
- Weight contribution, in kilograms or pounds (recorded for reference: a dive's Equipment tab shows the total **Gear Weight** of the gear used on it, but it is not added to the dive's weights)
- Next service due date
- Last service date, which is recorded when you mark the item as serviced
- A structured maintenance history (individual service records with date, description, and optional cost) and general notes
- Which diver the item belongs to
- Which dives it's been used on — BlueDive automatically tracks total dive count and total bottom time for each item (see [Adding gear to a dive](#adding-gear-to-a-dive))

## Adding equipment
1. Tap the **plus** button in the Equipment tab toolbar.
2. Choose a category from the picker.
3. Enter a name (at least two characters are required to save).
4. Optionally add the diver's name, manufacturer, model, serial number, purchase details, associated weight, and personal notes. The diver's name starts with the diver selected in the diver filter (empty for All Divers), so the new item stays in the filtered list; you can change or clear it.
5. To be reminded about servicing, turn on **Set a maintenance reminder** and pick a planned service date (it starts one year from today). When set, BlueDive schedules a reminder notification 30 days before that date (or a catch-up reminder for the next 9:00 AM if the date is already closer than that), provided equipment reminders are enabled in Settings → Notifications.
6. Tap **Add** to save the item.

A dive computer can also be added from the results of a Bluetooth sync, with its serial number and the diver its dives are saved for (see [The Dive Computer card](Importing-Dives-Bluetooth-Sync#the-dive-computer-card)).

As you type into the manufacturer, model, and store fields, BlueDive suggests values you have entered on previous items so you can reuse them with a single tap. The diver name field suggests from every diver known anywhere in the app — dives, gear, certifications, and insurance — not just names used on previous gear items. The manufacturer field also suggests a built-in list of known dive brands — including HOG and DIRZONE — alongside the values you've entered before.

## Editing equipment
Tap any item in the list to open it, then choose to edit its details — or choose **Edit Equipment** from the item's context menu (see [Item context menu](#item-context-menu)). The edit screen mirrors the add screen and also lets you mark the item inactive with the **Inactive Equipment** switch. When you turn a maintenance reminder off, its scheduled notification is cancelled; when you set or change the date, a new reminder is scheduled.

The add and edit screens let you set the **next service due** date. The **last service date** is recorded separately when you mark an item as serviced from its service screen — see [Gear Service & Maintenance](Gear-Service-and-Maintenance).

The purchase price is shown rounded to two decimals on the edit screen. If you save without changing it, the stored price is kept exactly as it was.

## Attachments
Each piece of equipment has an **Attachments** card on its page, to keep the files that matter with it: a receipt, a warranty card, a service or inspection report, notes on a modification, or photos of the gear. Attachments sync through iCloud and are included in database backups.

- **Adding** — tap the **+** button on the card and choose **Apple Photos** or **Import from Files** (images and PDF files). In the **Attachment** sheet, give it a title (optional: an attachment without one is listed under its file name, else its category), a category (**Photo**, **Receipt**, **Warranty**, **Service / Inspection Report**, **Modification** or **Other**), a date and a note, then tap **Save**. The **File** section shows the file's **Name** and **Size**.
- **Opening** — tap an attachment to open it in Quick Look. Its **⋯** menu offers **Open**, **Edit** and **Delete** (BlueDive asks you to confirm before deleting).
- **Files are kept as they are**: BlueDive stores the file unchanged and only makes a small thumbnail for the list. A thumbnail synced from another device may show a placeholder for a moment.
- **Limits** — each file can be up to 25 MB; a larger one is refused (**File Too Large**). The same file can't be attached twice to the same equipment (**Already Attached**). A file from iCloud Drive that has not finished downloading can be added again once it has.

BlueDive is not a document manager: attach only the files that matter for each piece of equipment, since large files can slow down iCloud sync. Attachments are not included in the gear export file (see [Import & export](#import--export)); the database backup keeps them.

## The equipment list
Items are grouped by category, and you can collapse or expand each category section. Each row shows the item's brand logo or category icon, its name with a status dot (green for active, red for inactive), its weight contribution (when set), the number of dives it has been used on, the diver's name (when set), and a service warning icon when service is due soon or overdue. Tap anywhere on a row to open the item.

**On Mac, and on iPad in a wide window:** each item fits on one line, with its values in columns under a header row that stays visible while you scroll: **Name**, **Model** (manufacturer and model), **Weight**, **Dives**, **Diver**, and **Next Service** — the next service date, shown in orange within 30 days and in red when service is due. In a narrower window the list goes back to the stacked rows described above. See [BlueDive on Mac](BlueDive-on-Mac).

## Finding and filtering gear
- **Search:** Use the search field to filter by equipment name or category. Categories are matched by their name in the app language as well as in English (for example "Fins" or "Palmes"). On iPhone and iPad the search field is always shown below the navigation bar; on Mac it is in the window toolbar.
- **Filters sheet:** Tap the filter button in the toolbar to open **Filters**:
  - **Show Inactive Equipment** — inactive items are hidden by default; turn this on to include them. This switch only appears when you have inactive items (or while it is on).
  - **Category** — tap a category to show only that kind of gear, or **All** to show every category. Only categories that have gear the list can currently show are offered (for the selected diver, and counting inactive items only while they are shown).
  - When any filter is active, a **Reset** button (for example "Reset 1 filter" or "Reset 2 filters") appears at the top of the sheet to clear them all.
- **Diver filter:** Use the diver filter to show only one diver's equipment — it includes anyone with a piece of gear, a certification, an insurance policy, or a logged dive on file. The categories offered in the Filters sheet follow the selected diver, and a category filter is cleared if the newly selected diver has no gear in it. If the selected diver has no gear, the screen names them directly (for example "No Equipment for Anna").

If nothing matches your search or filters, BlueDive shows **No equipment found**. When a filter is active, a **Clear filters** button on that screen resets them.

## Item context menu
Long-press an item (iPhone and iPad) or right-click it (Mac) to open its context menu:

- **View Details** — opens the item's service and details screen.
- **Edit Equipment** — opens the edit screen directly.
- **Delete** — asks you to confirm ("Delete equipment?") before deleting the item.

## Save Time with Templates
While you have equipment but not yet both a tank template and a gear group, a **Save Time with Templates** tip appears at the top of the list, above the service banner. Its **Tank Templates** and **Gear Groups** links open those lists, which are also in the **…** (More) menu (see [Tank Templates](Tank-Templates) and [Gear Groups](Gear-Groups)). Tap the tip's **X** to hide it for good on this device; it also goes away once you have at least one tank template and one gear group.

## Service reminders
When any active item is due for service within the next 30 days or is already past due, a banner appears at the top of the list. There is a single banner at any time:

- **Service Upcoming** (orange) appears when items are approaching their service date but none are overdue yet.
- **Service Required** (red) appears when one or more items are due today or past due, and it takes priority over the upcoming state.

The banner's summary line reflects your situation, for example "2 overdue, 1 due soon", "3 overdue", or "1 due soon". The banner stays in place at the top while the list scrolls beneath it. Tap the **X** button on the banner to hide it; it comes back the next time you open the app. Hiding the banner does not affect reminder notifications or the warning icons on the rows.

Individual list rows also show a coloured warning icon — orange when service is due within 30 days, red when it is due or overdue. See [Gear Service & Maintenance](Gear-Service-and-Maintenance) for details on how reminders work.

## Marking gear inactive
Gear can be marked inactive (e.g. retired or sold equipment) without deleting its history, so past dive and usage stats stay intact. Inactive items are excluded from the service-due banner at the top of the list, but a reminder notification still fires for one if it has a next-service date set and notifications are enabled — turn its maintenance reminder off directly if you don't want to be notified about retired gear.

## Deleting equipment
There are two ways to delete an item:

- **Swipe** the item to the left and tap **Delete**. BlueDive asks you to confirm before the item is deleted. On Mac, swipe left on the row with two fingers on a trackpad.
- Choose **Delete** from the item's [context menu](#item-context-menu). This asks you to confirm first, which makes it the easy way to delete with a mouse.

Deleting an item also cancels any scheduled maintenance reminder for it. When the item has [attachments](#attachments), the confirmation says they will be deleted too.

## Import & export
The overflow menu (the "…" button in the toolbar) includes options to export and import your gear.

- **Export** writes a file named `BlueDive_Gear_<date>.bluedive` containing all of your gear items, gear groups, and tank templates. Export is unavailable when you have no gear. A save sheet appears so you can choose where to store the file.
- **Import** is a single item that auto-detects the file type — pick either a previously exported BlueDive gear file or a MacDive gear CSV export, and BlueDive handles it accordingly:
  - **BlueDive XML** — you can also tap the file directly in the Files app, Mail, or AirDrop (on Mac, double-click the file in Finder, or Control-click it and choose **Open With → BlueDive**) — BlueDive navigates to the Equipment tab and starts the import automatically. Before anything is saved, a review screen shows exactly what will be added and what is already in your logbook. BlueDive skips anything that already exists so you don't end up with duplicates. If a gear group referenced items that could not be matched, those members are skipped and noted in the result. If everything in the file already exists, the review screen is skipped entirely. If importing would still refresh service history on any existing item (see [Gear Service & Maintenance](Gear-Service-and-Maintenance)), that update is committed directly and a success message appears; if truly nothing would change at all, a **Nothing to Import** alert appears instead. If the file can't be read or contains no gear data, an error message explains what went wrong.
  - **MacDive CSV** — after choosing the file, select the weight unit used in that export (kilograms or pounds). BlueDive imports manufacturer, model, category, serial number, weight, purchase date, price, shop, and last service date from the file. MacDive's **Name** column is used as the item's model, and the item's name is built as "Manufacturer Name" (or just the name, if no manufacturer is given). A type BlueDive doesn't recognize is imported as **Other**, and an item with no purchase date gets today's date. There's no dedicated warranty field, so the Warranty column is stored in the item's notes instead. MacDive's gear CSV has no currency, diver, or next-service date: items are imported without a diver name, so add the diver and a maintenance reminder afterward if you want them. Shows the same review-screen and duplicate-skipping behaviour as a BlueDive XML import.

This makes it easy to move your inventory between devices, migrate from MacDive, or keep a backup. In all cases BlueDive avoids creating duplicates — see [Gear Deduplication](Gear-Deduplication) for details on how items are matched.

## Adding gear to a dive
Gear is added to a dive from the dive's own **Equipment** tab: tap the edit (pencil) button to open **Edit Equipment**, where you can remove items from the dive, add any of your active gear, or use **Quick Add** to add a whole [gear group](Gear-Groups) or copy the gear of another dive in one step. The dive's Equipment tab also shows each item's weight and next service date, with the same service warning icon as the list. See [Dive Detail — Equipment Tab](Dive-Equipment-Tab).

## Gear Groups
Related items can be organized into **Gear Groups** (e.g. "Cold Water Setup" or "Travel Kit"). Open Gear Groups from the overflow menu — see [Gear Groups](Gear-Groups).

## Tank Templates
Reusable tank definitions are managed under **Tank Templates**, also available from the overflow menu — see [Tank Templates](Tank-Templates).

## Related pages
- [Gear Service & Maintenance](Gear-Service-and-Maintenance)
- [Gear Groups](Gear-Groups)
- [Tank Templates](Tank-Templates)
- [Gear Deduplication](Gear-Deduplication)
- [Dive Detail — Equipment Tab](Dive-Equipment-Tab)
