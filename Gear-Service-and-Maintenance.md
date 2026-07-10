# Gear Service & Maintenance

BlueDive tracks maintenance for each piece of equipment and can remind you when service is due.

## Setting up tracking
Open a gear item and choose **Mark as Serviced** to record its first service. When you record a service you can also schedule the next service date, which starts the countdown to the next due date. Until a service is recorded, the item shows "No Maintenance Recorded" and the maintenance panel shows "No Maintenance Scheduled."

## What's tracked
- **Last service date** — the most recent date you marked the item as serviced, along with how many days ago that was.
- **Next service due date** — an optional date you set when recording a service. When set, BlueDive shows a countdown gauge with the days remaining.
- **Maintenance Log** — a free-text log where you can keep notes about service events. You edit this from the equipment's edit screen, not from the Mark as Serviced flow.
- **Usage statistics** — the total number of dives logged with the item and the total submerged time on it.

Usage statistics reflect the item's entire history: they count every dive ever logged with the gear and all of that submerged time, not just activity since the last service. Use them alongside the calendar-based due date to get a fuller picture of wear.

## Status indicators
When the next service due date is within 30 days, or on or past that date, the item shows a highlighted status banner at the top of its detail screen. The banner reads one of the following:
- **SERVICE OVERDUE** — the due date is today or has already passed. The banner shows the due date and how many days ago it was.
- **SERVICE DUE IN _N_ DAYS** — the due date is within the next 30 days. The banner shows the due date and how many days remain.

When the due date is more than 30 days away, no status banner appears; the countdown gauge still shows the days remaining. If no next service date has been set at all, there is no due-date status to display.

These statuses also feed into the counts shown on the [Equipment list](Equipment-Gear-List) (for example, "2 overdue, 1 due soon").

## Recording a service
1. Open the gear item.
2. Choose **Mark as Serviced** — either from the status banner or from the menu in the top-right corner.
3. Pick the **Service Date** (today or any past date).
4. Optionally turn on **Schedule Next Service** and pick the next service date to start a new countdown. Leaving this off records the service without setting a new due date.
5. Tap **Confirm**.

Recording a service updates the last service date (and the next due date, if you scheduled one). It does not add anything to the Maintenance Log and does not prompt for notes — keep written notes in the Maintenance Log via the edit screen.

## Resetting maintenance
The menu in the top-right corner includes **Reset Maintenance**. This clears the recorded last service date so the item returns to an unserviced state. It does not change usage statistics — the dive count and submerged time always reflect the item's full history and are not reset here.

## Notifications
If enabled in [Notifications & Reminders](Notifications-and-Reminders), BlueDive can send a reminder as a gear item's next service date approaches. Recording a service reschedules the reminder based on the new due date, and tapping the notification opens the item directly.

## Related pages
- [Equipment & Gear List](Equipment-Gear-List)
- [Notifications & Reminders](Notifications-and-Reminders)
