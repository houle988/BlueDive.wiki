# Diving Insurance

Insurance records are managed from the **Documents** tab, alongside your certifications. This keeps your dive insurance policy details on hand — useful in an emergency, or simply so a policy renewal doesn't sneak up on you.

## What's tracked per policy

- **Insurer name** — the company or organization providing your cover. Official logos for DAN, DiveAssure, and Nautilus are shown on insurance rows and update live as you type an insurer name when adding or editing a record.
- **Policy number** — your unique policy identifier
- **Coverage type** — what the policy covers, in your own words (for example, Comprehensive, Liability, or Evacuation)
- **Diver name** — the diver this policy covers, useful when tracking insurance for more than one person
- **Start date** — when the policy begins
- **End date** — when the policy ends or comes up for renewal (this defaults to one year from today when you open the Add form — it doesn't automatically follow the start date if you change that instead)
- **Emergency contact phone** — a number to call if you need to use the policy
- **Emergency contact email** — an email address for the insurer or assistance line
- **Notes** — any free-form details you want to keep with the policy

Only the insurer name and policy number are actually required to save a policy; diver name, coverage type, phone, email, and notes are all optional (start and end date are always pre-filled, so they're effectively never blank).

## Adding a policy

1. Open the **Documents** tab.
2. Tap the **+** button in the toolbar and choose **Add Insurance** (or tap **Add Insurance** directly on the empty screen).
3. In the **Insurer** card, optionally enter the diver name, then enter the **Insurer Name**, the **Policy Number** and, optionally, the **Coverage Type**. When a diver is selected in the diver filter, the diver name is already filled in with that diver; the field also suggests every diver known in the app.
4. In the **Validity** card, set the **Start Date** and the **End Date / Renewal**.
5. Optionally fill in the **Emergency Contact** card (phone and email) and the **Notes** card.
6. Tap **Add** to save. The button stays disabled until the policy has an insurer name and a policy number.

## Viewing, editing and deleting

To see only your policies, set the picker at the top of the Documents tab to **Insurances** (or keep **All** to see them with your certifications). Policies are grouped by insurer, and each group can be collapsed or expanded. Expired policies are not listed under their insurer; they appear in the **Expired** banner at the top of the screen instead. If all of your policies have expired, the list says "All insurance records have expired." Tap a policy — anywhere on its row — to open its details, where you can tap **Edit** to make changes or tap the trash button to delete it (after the same confirmation as below). A small coloured dot on each row shows its status: blue for active, orange for expiring soon, red for expired.

You can also:
- **Swipe** a policy to the left and tap **Delete**. BlueDive asks you to confirm ("Delete insurance?") before deleting it. On Mac, swipe left on the row with two fingers on a trackpad.
- Long-press a policy (iPhone and iPad) or right-click it (Mac) to open its context menu: **View Details**, **Edit**, or **Delete** (which asks for the same confirmation).

**On Mac, and on iPad in a wide window:** each policy fits on one line, with its values in columns under a header row: **Insurer**, **Diver**, **Coverage Type**, **Policy Number**, **Start Date**, **End Date**, and the status dot. When the picker is set to **Insurances**, the header row stays visible at the top while you scroll; in **All**, each insurer section has its own header row. A narrower window goes back to the stacked rows. **On Mac**, the insurance details screen also shows its fields two per line. See [BlueDive on Mac](BlueDive-on-Mac).

## Status

Each policy is flagged with a status based on its end date:

- **Active** — the end date is more than 30 days away
- **Expiring Soon** — the end date is within the next 30 days
- **Expired** — the end date has already passed

For policies expiring within that 30-day window, the number of days remaining until the end date is shown; policies further from expiry just show as Active without a day count. Expired and expiring policies are also surfaced in banners at the top of the Documents screen — see [Certifications](Certifications) for details on those banners.

The Diver Profile screen also shows a preview of your policies (up to five, with a "+N more" indicator beyond that), each with a status icon (blue for active, orange for expiring soon, red for expired) and a trailing badge — "Expired" or a days-remaining count for a policy expiring soon, or just the end year for a policy that's still comfortably active. Tap one to open its details, or see [Diver Profile](Diver-Profile) for more.

A diver filter button is always shown in the toolbar of the Documents tab and applies to both insurance and certifications together — see [Certifications](Certifications#filtering-by-diver).

When notifications are enabled, adding or editing a policy also schedules an **Insurance expiration** reminder ahead of its end date, and deleting a policy cancels that reminder automatically — see [Notifications & Reminders](Notifications-and-Reminders).

## Exporting insurance records
You can save a copy of your insurance records as a file:
1. Open the **Documents** tab.
2. Tap the **more** (three dots) button in the toolbar.
3. Under the **Insurance** section, choose **Export**.
4. Pick where to save the file.

BlueDive creates a file named `BlueDive_Insurance_<date>.bluedive` containing all of your insurance policies. Useful for backups or for moving records between devices. Export is unavailable when you have no insurance policies to save.

## Importing insurance records
You can bring in insurance records from a previously exported file:
1. Open the **Documents** tab.
2. Tap the **more** (three dots) button in the toolbar.
3. Under the **Insurance** section, choose **Import**.
4. Select an insurance file.

You can also tap the exported insurance file directly in the Files app, Mail, or AirDrop — or, on Mac, double-click it in Finder (or Control-click it and choose **Open With → BlueDive**). BlueDive navigates to the Documents tab and starts the import automatically.

Before anything is saved, a review screen shows exactly what will be added and what is already in your logbook. A policy counts as a duplicate if it is the same record as one you already have (for example, from an earlier export of the same logbook), or has the same insurer and policy number, or — for policies with no policy number — the same insurer, diver name, coverage type, and start/end dates. If every policy in the file turns out to be a duplicate, the review screen is skipped and a message tells you "All records in the file are already imported."

## Related pages

- [Diver Profile](Diver-Profile)
- [Certifications](Certifications)
