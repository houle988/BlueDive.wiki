# Gear Service & Maintenance

BlueDive tracks the full maintenance history for each piece of equipment and can remind you when service is due.

## Maintenance history

Each gear item has a **Maintenance History** — a list of individual service records. Each record stores:
- **Date** — when the service was performed
- **Description** — what was done (e.g. "Annual overhaul", "O-ring replacement")
- **Cost** (optional) — the amount paid for the service

Records are displayed in reverse-chronological order. Once at least one record has a cost entered, a **Total Cost** line shows the combined amount at the bottom of the list.

## Logging a service

1. Open the gear item from the Equipment tab.
2. Tap **Mark as Serviced** from the status banner or the menu in the top-right corner — or tap the **+** button in the **Maintenance History** section header, which opens the same **Log Service** form (its accessibility label reads "Add Service Record"). On the status banner, the button's second line reads **Reset Counters**; it opens this same form, and the item's usage statistics are kept (see [What's tracked](#whats-tracked)).
3. Pick the **Service Date** (today or any past date).
4. Enter a **Description** of the work done (optional).
5. Optionally enter a **Cost**. If the amount can't be read as a number, "Invalid amount." appears and **Confirm** stays disabled until you correct or clear it.
6. Optionally turn on **Schedule Next Service** and pick the next due date to start a new countdown. The date starts one year after the service date.
7. Tap **Confirm**.

The new record appears in Maintenance History, and **Last Maintenance** is updated to reflect the most recent service date across all records.

## Editing or deleting a record

Tap any record in the Maintenance History list to open it in the edit sheet. You can update the date, description, and cost, then tap **Save**. The cost is shown with two decimals; if you save without changing it, the stored amount is kept exactly as it was. To remove a record, open it and tap **Delete Record** — a confirmation dialog appears before the record is permanently removed.

## Legacy notes

If a gear item was previously tracked with a single free-text maintenance note (before service records were introduced), that note is preserved and shown with a **Legacy Note** badge. Tapping it opens it in the edit sheet, where you can add a confirmed date and convert it to a proper dated record by tapping **Save**. Legacy notes without a confirmed date do not contribute to the **Last Maintenance** date.

## What's tracked

- **Last Maintenance** — the most recent real service date across all records, along with how many days ago that was. Updated automatically whenever you add, edit, or delete a record.
- **Next Maintenance** — an optional date you can set either when logging a service (via **Schedule Next Service**) or directly from the item's Add/Edit Equipment screen (via **Set a maintenance reminder**). When set, BlueDive shows a countdown gauge and can send a reminder notification.
- **Total Cost** — the sum of all record costs, shown once at least one record has a cost entered.
- **Usage statistics** — total dives and total submerged time logged with the item. These reflect the item's entire history and are not reset when you log a service.
- **Recent dives** — the five most recent dives the item was used on, each with its site, date, maximum depth, and duration (in the same "0h 42m" format as the dive list).
- **Attachments** — receipts, warranty cards, service reports and other files kept with the item, in a card at the bottom of its screen. See [Equipment & Gear List](Equipment-Gear-List).

**On Mac:** the item's screen pairs its sections side by side — the Next Maintenance gauge beside Usage Statistics, and Recent dives beside Maintenance & Notes. Gear with no next service date shows the **No Maintenance Scheduled** card and Usage Statistics one above the other at full width, and gear not yet used on any dive shows Maintenance & Notes at full width. See [BlueDive on Mac](BlueDive-on-Mac).

## Status indicators

When the next service due date is within 30 days, or on or past that date, a highlighted status banner appears at the top of the item's screen:

- **SERVICE OVERDUE** — the due date is today or has already passed. The banner shows the due date and how many days ago it was.
- **SERVICE DUE IN _N_ DAYS** — the due date is within the next 30 days. The banner shows the due date and how many days remain.

When the due date is more than 30 days away, no banner appears, but the countdown gauge still shows the days remaining. If no next service date has been set, a **No Maintenance Scheduled** card appears instead.

These statuses also feed into the counts shown on the [Equipment list](Equipment-Gear-List) — for example, "2 overdue, 1 due soon." You can hide that list banner with its **X** button until the next time you open the app.

The same warning icon (orange within 30 days, red when due or past) appears next to the item in a dive's **Equipment** tab, whose rows also show the next service date (for example "Service: 12 Mar 2027"). Tapping a row there opens the item's service screen. See [Dive Detail — Equipment Tab](Dive-Equipment-Tab).

## Clearing all records

The menu in the top-right corner includes **Clear All Records**. This permanently removes every service record for the item, and resets both the last service date and the next service (maintenance reminder) date, cancelling any scheduled reminder along with it. A confirmation dialog appears before anything is deleted.

## Notifications

If enabled in [Notifications & Reminders](Notifications-and-Reminders), BlueDive can send a reminder as a gear item's next service date approaches. Logging a new service reschedules the reminder based on the new due date, and tapping the notification opens the item directly.

## Import & export

Service records are fully preserved when you export and re-import gear using BlueDive XML. Each record is exported with its unique ID, date, description, cost, and legacy flag, so the entire history round-trips without loss. When re-importing a gear item that already exists, BlueDive only replaces its service history if the imported file's service date is newer than what's already recorded locally — it never overwrites a more recent local history with an older one. If the imported file has no service date at all, its history is used only when the local item currently has no service history of its own; otherwise the import is skipped and your local history is left untouched.

## Related pages

- [Equipment & Gear List](Equipment-Gear-List)
- [Notifications & Reminders](Notifications-and-Reminders)
- [Dive Detail — Equipment Tab](Dive-Equipment-Tab)
