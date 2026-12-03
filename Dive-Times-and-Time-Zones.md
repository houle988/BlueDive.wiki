# Dive Times & Time Zones

BlueDive shows each dive at the time your dive computer (or the imported file) recorded it, wherever you open your logbook. A dive logged at 10:00 in Bonaire still shows 10:00 when you look at it back home, on another device, or after travelling to another time zone.

## How it works

When a dive is downloaded or imported, BlueDive records its **import time zone**: the time zone its time was read in. With it, the dive's time reads back the same in any time zone and on any device, and the dive stays on its own calendar day (in the Calendar, Statistics, Trends and the year filters).

The import time zone is the zone of the device that downloaded or imported the dive, not necessarily the dive site's. A dive downloaded at home after a trip records your home zone, and that is correct: it is the zone the dive computer's time was read in.

Where each kind of dive gets its time zone:

- **Bluetooth downloads** — the device's time zone at the download. Downloading a dive again keeps its zone; an older dive without one gets it when the downloaded start time is the same as the one in the logbook.
- **MacDive XML and Subsurface files** — the device's time zone.
- **UDDF files** — the offset written in the file (for example `+02:00`); a time in UTC (`Z`) gives none; a time without a zone gives the device's.
- **Garmin FIT files** — the device's time zone, when the watch recorded its own local time.
- **BlueDive XML files** — the zone written in the file, when it has one. A file exported by an earlier version has none.
- **Dives added by hand** — the device's time zone.
- **The [MacDive migration script](Migrating-From-MacDive)** — the time zone MacDive kept for each dive, so BlueDive shows MacDive's time and day.

The dive's start time itself is never changed to add a time zone.

## Dives without a time zone

Dives saved in BlueDive before version 2.3 have no import time zone, nor do dives imported from a file that carries none (a UDDF time in UTC, a BlueDive XML file from an earlier version, a Garmin FIT file without the watch's local time). They are shown in your device's current time zone, as before, and are marked:

- In the dive list, an orange clock with a question mark follows the start time (VoiceOver and the Mac tooltip read "Time zone missing").
- On the dive page, a **Time zone missing** line appears under the dive number and site. Tap it to open the dive's overview editor.

The mark goes away once the dive's time zone is recorded. You can record it for one dive in the editor, or for all your older dives at once with **Review Older Dive Times** (below).

## Import Time Zone in the dive editor

The dive's overview editor has an **Import Time Zone** row under **Date & Time**:

- A dive with a recorded zone shows it **read-only**. It is a fact about how the time was read, not a setting to correct to the dive site's zone, which would make the time shown wrong.
- An older dive shows **Not recorded**. Tap it to open the **Import Time Zone** page and choose, under **Where was this dive imported?**:
  - **At the Dive Site** — the dive site's time zone, looked up with Apple Maps from the site's GPS coordinates when the page opens. It is a suggestion you confirm.
  - **Keep the Time Shown** — your device's time zone, which the dive is already shown in.
  - **Somewhere Else** — any time zone, with a **Search Time Zones** field.

Choosing a zone never changes the dive's start time unless you edit it too; the start time shown above updates as you choose. When you edit the start time, it is read in the dive's zone.

**Photos:** when the new zone would move the dive's photos on its profile, saving asks **Move the photos with the dive?**:

- **Move Photos with the Dive** — adjusts each photo's camera clock correction so it stays at its place on the profile (its recorded capture time is not changed).
- **Keep Photos' Camera Time** — saves the new zone and leaves the photos' camera time unchanged.
- **Cancel** — saves nothing.

## Review Older Dive Times

**Settings → Data Management → Review Older Dive Times** (the **Older Dive Times** page) records the time zone of all your older dives at once. Nothing happens until you tap **Review Older Dives**, check the proposals and tap **Record Time Zones**. Back up your logbook first (see [Backing Up & Restoring Your Data](Data-Backup-iCloud-Sync)), and use the page on a device in the time zone your dives were imported in. The **i** button in the toolbar (on Mac, in the sheet's bottom bar) opens **How It Works**, which explains the review.

BlueDive groups the dives by what it can tell about them. Tap a group to see its dives: its **Include These Dives** switch includes or leaves out the whole group, and you can leave out any dive:

- **Matches the MacDive Export** (on by default) — dives imported from MacDive. In the **MacDive Export** card, tap **Add MacDive Export…** (**Choose Another MacDive Export…** once one is added) and choose a MacDive XML export of your logbook: BlueDive matches each dive with it and records the zone MacDive showed the dive in. The file is only read, never kept.
- **Imported Here** — the dive computer's own data shows the dive was imported in this device's time zone. Nothing changes on screen.
- **Downloaded at the Dive Site** — the dive was downloaded in its dive site's time zone. The dive shows the dive computer's time again.
- **Keep the Time Shown** — BlueDive cannot tell where the dive was imported (no dive computer data, an edited start time, or a computer whose data doesn't say). It records your device's zone, so the time shown today is kept.
- **Needs Review** (off by default) — the dive's data fits neither this device's zone nor the site's (downloaded elsewhere, or its start time was edited). Included dives show the dive computer's time.
- **Dive Computer Clock** (off by default) — the dive computer was still on home time during a trip: the dive's time is not its site's local time. Turn on **Correct These Dives** to also correct their start time to the site's local time. Run **Look Up Dive Sites** first: this group needs the sites' time zones.

**Look Up Dive Sites** looks up the time zone of your dive sites with Apple Maps, from their GPS coordinates, up to 40 sites per tap (the button then reads **Look Up More Dive Sites**). It helps find the dives downloaded at their site and the dive computer clocks left on home time.

When start times are corrected and **Auto-update dive numbers** is on, surface intervals and dive numbers are recalculated. The same photo question as in the editor is asked once for all the dives.

## Exports

- **BlueDive XML** keeps each dive's time zone, for a lossless round-trip.
- **UDDF** writes each dive's time with its offset (for example `2026-03-10T10:00:00-04:00`).
- The PDF logbook, the Statistics CSV and the names of exported files use the dive's time as recorded.

## Related pages

- [Dive Detail — Overview Tab](Dive-Detail-Overview-Tab)
- [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
- [Importing Dives From a File](Importing-Dives-From-File)
- [Migrating From MacDive](Migrating-From-MacDive)
- [Dive Photos](Dive-Photos)
- [Exporting a Dive](Exporting-a-Dive)
