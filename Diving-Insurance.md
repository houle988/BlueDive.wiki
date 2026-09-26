# Diving Insurance

Insurance records are managed from the **Documents** tab, alongside your certifications. This keeps your dive insurance policy details on hand — useful in an emergency, or simply so a policy renewal doesn't sneak up on you.

## What's tracked per policy

- **Insurer name** — the company or organisation providing your cover. Official logos for DAN, DiveAssure, and Nautilus are shown on insurance cards and update live as you type an insurer name when adding or editing a record.
- **Policy number** — your unique policy identifier
- **Coverage type** — what the policy covers (for example, Accident, Evacuation, or Equipment)
- **Diver name** - the diver this policy covers, useful when tracking insurance for more than one person
- **Start date** — when the policy begins
- **End date** — when the policy ends or comes up for renewal (this defaults to one year from today when you open the Add form — it doesn't automatically follow the start date if you change that instead)
- **Emergency contact phone** — a number to call if you need to use the policy
- **Emergency contact email** — an email address for the insurer or assistance line
- **Notes** — any free-form details you want to keep with the policy

Only the insurer name and policy number are actually required to save a policy; diver name, coverage type, phone, email, and notes are all optional (start and end date are always pre-filled, so they're effectively never blank).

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

BlueDive creates a file named `BlueDive_Insurance_<date>.bluedive` containing all of your insurance policies. Useful for backups or for moving records between devices.

## Importing insurance records
You can bring in insurance records from a previously exported file:
1. Open the **Documents** tab.
2. Tap the **more** (three dots) button in the toolbar.
3. Under the **Insurance** section, choose **Import**.
4. Select an insurance file.

You can also tap the exported insurance file directly in the Files app, Mail, or AirDrop — BlueDive navigates to the Documents tab and starts the import automatically.

Before anything is saved, a review screen shows exactly what will be added and what is already in your logbook. A policy counts as a duplicate if it shares the same record ID as one you already have, or the same insurer and policy number, or — for older exports with no policy number — the same insurer, diver name, coverage type, and start/end dates. If every policy in the file turns out to be a duplicate, the review screen is skipped and a message tells you nothing new was found.

## Related pages

- [Diver Profile](Diver-Profile)
- [Certifications](Certifications)
