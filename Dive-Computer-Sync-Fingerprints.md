# Dive Computer Sync & Fingerprints

A settings screen (under **Settings → Bluetooth Import → Sync Fingerprints**) for reviewing and managing the sync state of every dive computer you've paired with BlueDive.

## What a fingerprint is
Each time you sync a dive computer, BlueDive stores a "fingerprint" — a bookmark of the newest dive already downloaded — so future syncs only fetch dives that are new. Fingerprints are saved automatically after the first successful sync with a device; there's nothing to configure to start using them.

## What you can see and do
- A list of every registered device (shown as "No devices registered", "1 device registered", or "N devices registered" depending on your history).
- Each entry shows the device name (or "Unknown Device" if BlueDive couldn't identify it) and its serial number, or "No serial" if unavailable.
- Remove a device from known devices — the next sync with that computer will re-download all of its dives from scratch, since there's no longer a bookmark to resume from.

This is also where you'd go to troubleshoot a sync that seems to have "missed" dives, or to force a full re-download for a single computer without affecting your other paired devices.

## Filter unused (phantom) tanks
In the same **Bluetooth Import** settings section, a **Filter unused tanks** toggle addresses a known quirk with several dive computer brands: **Aqualung, Oceanic, Sherwood, HW OSTC, Cressi, DeepSix, Deepblu, Oceans, and McLean** report *all* configured gas slots on the computer, even if only one was actually used on a given dive.

- **Disabled** (the default): every gas slot the computer reports is imported as-is.
- **Enabled**: phantom/unused tanks are filtered out, so only gas mixes actually used during the dive are imported. Leave it off if you genuinely carry configured-but-unused tanks, like a pony bottle or bailout cylinder, that you want reflected in the import.

## Related pages
- [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
- [Supported Dive Computers](Supported-Dive-Computers)
