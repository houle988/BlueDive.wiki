# Certifications

Certifications are managed from the **Documents** tab, which combines your diving qualifications and insurance records in one place. Certifications are organized by training agency, with expiry tracking and renewal reminders where relevant.

## What's tracked per certification
- Certification name
- Diver name (optional) — helpful when tracking certifications for more than one person
- Organization (PADI, SSI, CMAS, NAUI, SDI, TDI, BSAC, GUE, or Other)
- Level (Open Water, Advanced, Rescue, and so on — the list of available levels adapts to the organization you choose)
- Certification number
- Issue date and an optional expiration date
- Instructor name and instructor number
- Diving centre
- Notes

## Adding a certification
1. Open the **Documents** tab.
2. Tap the **+** button in the toolbar and choose **Add Certification** (or tap **Add Certification** directly on the empty screen).
3. Choose the **Organization** (PADI is selected to start with), then pick a **Level** from the matching list.
4. The certification name is filled in automatically from the organization and level (for example "PADI - Open Water"), but you can edit it to whatever you prefer. When the level is **Other**, no name is filled in — type your own.
5. Enter the certification number, set the issue date, and turn on **Has an expiration date** if the certification expires.
6. Optionally add the diver name, instructor name and number, diving centre, and notes. When a diver is selected in the diver filter, the diver name is already filled in with that diver. The diver name field suggests every diver known in the app, and the instructor name, instructor number, and diving centre fields suggest values from your other certifications.
7. Tap **Add** to save.

A certification can be saved once it has a name, an organization, a level, and a certification number.

## The Documents toolbar
Like every main tab, Documents has the diver filter, **Settings** and iCloud sync status buttons at the top left. On the right, the **plus** button offers **Add Certification** and **Add Insurance**, and the **…** (More) button holds the export and import options. When Documents is opened from the [Diver Profile](Diver-Profile), only the diver filter, plus and … buttons are shown, with a close button.

Once you have at least one document, a picker at the top of the screen lets you show **All** documents, only **Certifications**, or only **Insurances**.

## Viewing and editing
Certifications are grouped by organization, newest issue date first within each group, and each group can be collapsed or expanded. Expired certifications are not listed under their organization; they appear in the **Expired** banner at the top of the screen instead (see [Status](#status)). If all of your certifications have expired, the list says "All certifications have expired." Tap a certification — anywhere on its row — to open its full details, where you can review every field, tap **Edit** to make changes, or tap the trash button to delete it (after the same confirmation as below).

You can also:
- **Swipe** a certification to the left and tap **Delete**. BlueDive asks you to confirm ("Delete certification?") before deleting it. On Mac, swipe left on the row with two fingers on a trackpad.
- Long-press a certification (iPhone and iPad) or right-click it (Mac) to open its context menu: **View Details**, **Edit**, or **Delete** (which asks for the same confirmation).

Each certification row shows the official logo for recognized organizations (PADI, SSI, CMAS, NAUI, SDI, TDI, BSAC, and GUE) or a colour-coded icon otherwise, the certification name, diver name (when set), level, certification number, issue date, and expiration date. The organization itself is shown by the logo and the group heading: when the certification name begins with the organization (for example "PADI - Open Water"), the row leaves that part out and shows just "Open Water". The details screen shows the full name. The icon updates live as you pick an organization from the list when adding or editing a record. A small coloured dot indicates its current status at a glance: green for active, orange for expiring soon, red for expired.

**On Mac, and on iPad in a wide window:** each certification fits on one line, with its values in columns under a header row: **Name**, **Diver**, **Level**, **Certification Number**, **Issue Date**, **Expiration Date**, and the status dot. When the picker is set to **Certifications**, the header row stays visible at the top while you scroll; in **All**, each organization section has its own header row. A narrower window goes back to the stacked rows. **On Mac**, the certification details screen also shows its fields two per line. See [BlueDive on Mac](BlueDive-on-Mac).

## Filtering by diver
The diver filter button is always shown at the top left of the Documents tab, at any diver count, and applies to both certifications and insurance records together. Choose a diver to see only their documents, or **All Divers** to see everyone's. If the selected diver has neither certifications nor insurance on file, the screen shows "No Documents for" their name.

## Status
Certifications that have an expiration date are flagged as:
- **Active** — more than 30 days remaining
- **Expiring Soon** — within 30 days of expiring
- **Expired** — the expiration date has passed

Certifications without an expiration date are shown as **Active**, since they do not expire.

Up to four banners can appear at the top of the Documents screen — Expired and Expiring Soon, each shown separately for Certifications and for Insurance, so as many as four can be visible at once:
- A red **Expired** banner listing items whose expiry date has already passed.
- An orange **Expiring Soon** banner listing items within 30 days of their expiry date, showing how many days remain for each.

Tap an item in a banner to open its details. The banners follow the picker: with **Certifications** selected only the certification banners are shown, and with **Insurances** only the insurance banners.

Between the two domains, everything overdue or coming up for renewal is visible in one place, even though certifications and insurance each get their own banner rather than sharing one.

## Exporting certifications
You can save a copy of your certifications as a file:
1. Tap the **more** (three dots) button in the toolbar.
2. Under the **Certifications** section, choose **Export**.
3. Pick where to save the file.

BlueDive creates a file named `BlueDive_Certifications_<date>.bluedive` containing all of your certifications. This is useful for backups or for moving your certification history between devices. Export is unavailable when you have no certifications to save.

## Importing certifications
You can bring in certifications from a previously exported file:
1. Tap the **more** (three dots) button in the toolbar.
2. Under the **Certifications** section, choose **Import**.
3. Select a certification file.

You can also tap the exported certification file directly in the Files app, Mail, or AirDrop — or, on Mac, double-click it in Finder (or Control-click it and choose **Open With → BlueDive**). BlueDive navigates to the Documents tab and starts the import automatically.

Importing expects a BlueDive certification file (the same format produced by **Export**). Before anything is saved, a review screen shows exactly what will be added and what is already in your logbook, so you can confirm before the import proceeds.

To avoid creating duplicates, any imported certification that is the same record as one you already have (for example, from an earlier export of the same logbook), or matches an existing one by both certification number and organization, is skipped. Skipped certifications are shown on the review screen as already present — unless every certification in the file turns out to be a duplicate, in which case the review screen is skipped entirely and a message tells you "All records in the file are already imported."

## Renewal reminders
If enabled in [Notifications & Reminders](Notifications-and-Reminders), BlueDive can notify you as a certification's expiry date approaches and deep-link you straight to that certification for quick renewal logging. Reminders are set automatically for certifications with an expiration date, whether added by hand or brought in through import.

## Related pages
- [Diver Profile](Diver-Profile)
- [Notifications & Reminders](Notifications-and-Reminders)
