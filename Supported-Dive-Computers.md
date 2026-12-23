# Supported Dive Computers

BlueDive connects to dive computers over Bluetooth with its own Bluetooth engine, built on the open-source [libdivecomputer](https://github.com/libdivecomputer/libdivecomputer) library (LGPL-2.1), which it includes unchanged. Since BlueDive 2.2, this engine replaces the libdc-swift library earlier versions used; your known dive computers, sync bookmarks and downloaded dives carry over as they are, and dives are read as before, apart from the model-specific improvements listed below. Support spans a wide range of consumer and technical-diving brands. The same computers are supported on iPhone, iPad and Mac — on a Mac, BlueDive uses its built-in Bluetooth (see [BlueDive on Mac](BlueDive-on-Mac)).

## Compatibility status
Every model below can be downloaded over Bluetooth on iPhone, iPad and Mac. The status shows how much real-world testing each one has had:

- **Verified** — a diver downloaded dives from this model with BlueDive.
- **Same protocol** — uses the same download protocol as the verified model named next to it: expected to work, not yet confirmed.
- **Untested** — supported by the app, but no diver has reported on it yet.

Tested your dive computer? [Report your result](https://github.com/houle988/BlueDive/issues/new?template=dive-computer-report.yml) — it takes two minutes and moves your model closer to Verified. The same list, with search and filters, is on [bluedive.app/computers](https://www.bluedive.app/computers).

<!--
This table is the single source of the website's dive computer pages (bluedive.app/computers),
which read it from this wiki. When editing it:
- keep the computers:start / computers:end markers and the five columns;
- Model is the name without the brand; Brand + " " + Model must match the app's model name;
- Status is exactly one of: Verified, Same protocol, Untested;
- "Same protocol as" (Same protocol rows only) is the full name of a Verified model;
- Note is empty or one of: Bluelink Pro adapter, Works from 2.2, Works from 2.3, Works from 2.4 (the website translates these;
  a new note needs a translation added to the website first);
- never add a tester's name, a serial number or dive details.
-->

<!-- computers:start -->

| Brand | Model | Status | Same protocol as | Note |
|---|---|---|---|---|
| Shearwater | Peregrine | Verified |  |  |
| Shearwater | Peregrine TX | Verified |  |  |
| Shearwater | Petrel 2 | Verified |  |  |
| Shearwater | Petrel 3 | Verified |  |  |
| Shearwater | Perdix | Same protocol | Shearwater Perdix 2 |  |
| Shearwater | Perdix AI | Same protocol | Shearwater Perdix 2 |  |
| Shearwater | Perdix 2 | Verified |  |  |
| Shearwater | Perdix 3 | Verified |  |  |
| Shearwater | Teric | Same protocol | Shearwater Perdix 2 |  |
| Shearwater | Tern | Same protocol | Shearwater Perdix 2 |  |
| Shearwater | Tern TX | Same protocol | Shearwater Perdix 2 |  |
| Shearwater | NERD 2 | Same protocol | Shearwater Perdix 2 |  |
| Suunto | EON Steel | Verified |  |  |
| Suunto | EON Core | Same protocol | Suunto EON Steel |  |
| Suunto | D5 | Same protocol | Suunto EON Steel |  |
| Suunto | EON Steel Black | Verified |  |  |
| Scubapro | G2 | Verified |  |  |
| Scubapro | G2 TEK | Same protocol | Scubapro G2 |  |
| Scubapro | G2 Console | Same protocol | Scubapro G2 |  |
| Scubapro | G2 HUD | Same protocol | Scubapro G2 |  |
| Scubapro | G3 | Same protocol | Scubapro G2 |  |
| Scubapro | Aladin A1 | Same protocol | Scubapro G2 |  |
| Scubapro | Aladin A2 | Same protocol | Scubapro G2 |  |
| Scubapro | Aladin Sport Matrix | Same protocol | Scubapro G2 |  |
| Scubapro | Aladin H Matrix | Same protocol | Scubapro G2 |  |
| Scubapro | Luna 2.0 | Same protocol | Scubapro G2 |  |
| Scubapro | Luna 2.0 AI | Same protocol | Scubapro G2 |  |
| Heinrichs Weikamp | OSTC 2 | Same protocol | Heinrichs Weikamp OSTC Plus |  |
| Heinrichs Weikamp | OSTC 2 TR | Same protocol | Heinrichs Weikamp OSTC Plus |  |
| Heinrichs Weikamp | OSTC 3 | Same protocol | Heinrichs Weikamp OSTC Plus |  |
| Heinrichs Weikamp | OSTC 4 | Same protocol | Heinrichs Weikamp OSTC Plus |  |
| Heinrichs Weikamp | OSTC 5 | Same protocol | Heinrichs Weikamp OSTC Plus |  |
| Heinrichs Weikamp | OSTC cR | Same protocol | Heinrichs Weikamp OSTC Plus |  |
| Heinrichs Weikamp | OSTC Nano | Same protocol | Heinrichs Weikamp OSTC Plus |  |
| Heinrichs Weikamp | OSTC Plus | Verified |  | Works from 2.2 |
| Heinrichs Weikamp | OSTC Sport | Same protocol | Heinrichs Weikamp OSTC Plus |  |
| Oceanic | Geo 4.0 | Same protocol | Aqualung i300C |  |
| Oceanic | Veo 4.0 | Same protocol | Aqualung i300C |  |
| Oceanic | Pro Plus X | Untested |  |  |
| Oceanic | Pro Plus 4 | Untested |  |  |
| Oceanic | Geo Air | Same protocol | Aqualung i300C |  |
| Aqualung | i770R | Untested |  |  |
| Aqualung | i750TC | Untested |  |  |
| Aqualung | i550C | Same protocol | Aqualung i300C |  |
| Aqualung | i470TC | Same protocol | Aqualung i300C |  |
| Aqualung | i300C | Verified |  |  |
| Aqualung | i200C | Same protocol | Aqualung i300C |  |
| Aqualung | i200C (v2) | Same protocol | Aqualung i300C |  |
| Aqualung | i330R | Untested |  |  |
| Aqualung | i330R Console | Untested |  |  |
| Sherwood | Wisdom 4 | Same protocol | Aqualung i300C |  |
| Sherwood | Sage | Untested |  |  |
| Sherwood | Beacon | Untested |  |  |
| Apeks | DSX | Untested |  |  |
| Mares | Puck Pro | Verified |  | Bluelink Pro adapter |
| Mares | Puck Pro + | Same protocol | Mares Puck Pro |  |
| Mares | Smart | Same protocol | Mares Puck Pro |  |
| Mares | Smart Apnea | Same protocol | Mares Puck Pro |  |
| Mares | Quad | Same protocol | Mares Puck Pro |  |
| Mares | Quad Air | Same protocol | Mares Puck Pro |  |
| Mares | Quad Ci | Same protocol | Mares Sirius L |  |
| Mares | Quad 2 | Same protocol | Mares Sirius L |  |
| Mares | Smart Air | Same protocol | Mares Puck Pro |  |
| Mares | Sirius | Same protocol | Mares Sirius L |  |
| Mares | Sirius L | Verified |  |  |
| Mares | Puck Air 2 | Same protocol | Mares Sirius L |  |
| Mares | Genius | Same protocol | Mares Sirius L |  |
| Mares | Puck 4 | Same protocol | Mares Sirius L |  |
| Mares | Puck Lite | Same protocol | Mares Sirius L |  |
| Mares | Puck Pro EZ | Same protocol | Mares Sirius L |  |
| Mares | Puck Pro Ultra | Same protocol | Mares Sirius L |  |
| Deep Six | Excursion | Untested |  |  |
| Crest | CR-4 | Untested |  |  |
| Genesis | Centauri | Untested |  |  |
| Scorpena | Alpha | Untested |  |  |
| Deepblu | Cosmiq+ | Untested |  |  |
| Oceans | S1 | Untested |  |  |
| McLean | Extreme | Untested |  |  |
| Divesoft | Freedom | Untested |  |  |
| Divesoft | Liberty | Untested |  |  |
| Cressi | Goa | Untested |  |  |
| Cressi | Cartesio | Untested |  |  |
| Cressi | Leonardo 2.0 | Untested |  |  |
| Cressi | Donatello | Untested |  |  |
| Cressi | Michelangelo | Untested |  |  |
| Cressi | Raffaello | Untested |  |  |
| Cressi | Neon | Untested |  |  |
| Cressi | Nepto | Untested |  |  |
| Ratio | iX3M 2021 GPS Fancy | Untested |  |  |
| Ratio | iX3M 2021 GPS Easy | Untested |  |  |
| Ratio | iX3M 2021 GPS Pro | Untested |  |  |
| Ratio | iX3M 2021 GPS Deep | Untested |  |  |
| Ratio | iX3M 2021 GPS Tech+ | Untested |  |  |
| Ratio | iX3M 2021 GPS Reb | Untested |  |  |
| Ratio | iDive 2 Free | Untested |  |  |
| Ratio | iDive 2 Fancy | Untested |  |  |
| Ratio | iDive 2 Easy | Untested |  |  |
| Ratio | iDive 2 Pro | Untested |  |  |
| Ratio | iDive 2 Deep | Untested |  |  |
| Ratio | iDive 2 Tech | Untested |  |  |
| Ratio | iDive 2 Reb | Untested |  |  |
| Ratio | iX3M 2 GPS Gauge | Untested |  |  |
| Ratio | iX3M 2 GPS Easy | Untested |  |  |
| Ratio | iX3M 2 GPS Pro | Untested |  |  |
| Ratio | iX3M 2 GPS Deep | Untested |  |  |
| Ratio | iX3M 2 GPS Tech | Untested |  |  |
| Ratio | iX3M 2 GPS Reb | Untested |  |  |
| Ratio | ATOM | Untested |  |  |
| Ratio | iX3M 2 Gauge | Untested |  |  |
| Ratio | iX3M 2 Easy | Untested |  |  |
| Ratio | iX3M 2 Pro | Untested |  |  |
| Ratio | iX3M 2 Deep | Untested |  |  |
| Ratio | iX3M 2 Tech+ | Untested |  |  |
| Seac | Tablet | Untested |  |  |
| Halcyon | Symbios HUD | Same protocol | Halcyon Symbios Handset | Works from 2.3 |
| Halcyon | Symbios Handset | Verified |  | Works from 2.3 |

<!-- computers:end -->

Cressi computers are shown under their real model name in the scanner. Earlier versions of BlueDive showed many Cressi models as a Cressi Cartesio.

BlueDive also has icons for the Mares Icon HD, the Oceanic Atom 3.1 and the Sherwood Wisdom 3, shown on dives imported from files. These models can't be downloaded over Bluetooth.

## What is downloaded
Every computer sends its dive profile. Depending on the model, BlueDive also saves its gases and tank pressures, the maximum and average depth the computer recorded, its dive time to the second, the surface pressure, the time to surface (TTS) and remaining bottom time (RBT), the heart rate and, on rebreathers, the CCR setpoints — see [What BlueDive saves from your dive computer](Importing-Dives-Bluetooth-Sync#what-bluedive-saves-from-your-dive-computer).

Some models send more than others. For example, the Apeks DSX also sends its minimum and maximum temperatures, its decompression model (Bühlmann with gradient factors) and PPO₂ and CNS readings in the profile, and the Aqualung i770R its minimum temperature and water salinity. The Apeks DSX no longer reports salinity, because its value wasn't decoded correctly; DSX dives imported earlier keep the water type they were saved with.

BlueDive 2.2 also includes a newer libdivecomputer, which brings a few improvements for specific models:

- **Apeks DSX** — the helium content of gas mixes is now read correctly. To correct trimix dives downloaded earlier, download them again with [Download All Dives](Importing-Dives-Bluetooth-Sync#download-all-dives).
- **Aqualung i330R and Apeks DSX** — a failed read of the computer's memory is retried a few times instead of ending the sync.
- **Mares** (Icon HD family) — a dive whose data the computer reports as unavailable is downloaded with its summary only, instead of ending the download.

BlueDive 2.3 adds:

- **Halcyon Symbios** — downloads now work. In earlier versions, the sync ended with a timeout before any dive was downloaded.
- **Heinrichs Weikamp OSTC** models built on the Telit (Stollmann) Bluetooth module — BlueDive now performs the handshake this module needs before it sends any data; in earlier versions, the first request of a download got no reply. OSTCs on the other Bluetooth module, such as the OSTC Plus verified with BlueDive 2.2, connect exactly as before. This hasn't been confirmed with a Telit-based OSTC yet: if you have one, please [report your result](https://github.com/houle988/BlueDive/issues/new?template=dive-computer-report.yml).
- **Shearwater rebreathers** — the oxygen transmitter's tank is stored as Oxygen, diluent transmitters get the diluent mixes, and each bailout gas gets a tank of its own (see [What BlueDive saves from your dive computer](Importing-Dives-Bluetooth-Sync#what-bluedive-saves-from-your-dive-computer)).
- **Computers that already have a Bluetooth connection** to your iPhone, iPad or Mac (for example through the manufacturer's app) are now listed by **Search for Devices**.

It also updates libdivecomputer again:

- **Oceanic Geo Air** — gas mixes are now read correctly.
- **Oceanic Atom 2** models without trimix — an O₂ of 20% is read as air (21%), as on the Aqualung i330R.

To correct dives downloaded earlier from these two models, download them again with [Download All Dives](Importing-Dives-Bluetooth-Sync#download-all-dives); your tank details are kept.

BlueDive 2.4 updates libdivecomputer again and brings these changes:

- **Halcyon Symbios** — only the gases enabled on the computer are downloaded (on older firmware that doesn't record which gases are enabled, the gases used during the dive), instead of all 8 slots of its gas table, and diluents are no longer listed on open-circuit dives. On rebreather dives, a tank on a diluent gets the **Diluent (CCR)** format and is left out of RMV/SAC. The rebreather's oxygen supply is always stored as pure oxygen, so a real 100% O₂ bottle you carry (deco or bailout) keeps its own tank. A dive during which a gas was edited on the computer no longer fails to download. **Filter unused tanks** no longer applies to the Symbios. To correct Symbios dives downloaded earlier, download them again with [Download All Dives](Importing-Dives-Bluetooth-Sync#download-all-dives); your tank details are kept.
- **Shearwater Perdix 3, Tern and Tern TX** — **Sync device clock** also sets the computer's time zone (UTC offset) and daylight saving time, as on the Teric.
- **Suunto EON Steel, EON Steel Black, EON Core and D5** — profile samples now have the computer's time to surface (TTS) wherever it recorded one, and no NDL is recorded while a stop is under way. Safety stops and deep stops are still marked in the Samples tab's **Events** column. A Bluetooth read that starts in the middle of a data frame gets back in step instead of failing (also on the Divesoft Freedom); this hasn't been confirmed with a computer yet.
- **Deep Six Excursion, Crest CR-4, Genesis Centauri, Scorpena Alpha and Oceans S1** — safety stops are now marked in the Samples tab's **Events** column.
- **Ratio computers** (iX3M, iDive 2 and ATOM) with firmware 4.0.38 or later — the average depth is the one the computer recorded, instead of one calculated from the profile. On the **Ratio iDive 2** models, the minimum and maximum temperatures are the computer's own (in whole degrees Celsius). A re-download replaces the values stored earlier.
- **Heart rate** — when your dive computer records a heart rate (for example a Scubapro G2 with a heart rate belt), it is saved with each sample where the computer reported it (see [Dive Detail — Overview Tab](Dive-Detail-Overview-Tab#heart-rate)).

## Pairing and serial checks

- The Aqualung i330R and the Apeks DSX ask for a 6-digit PIN code the first time you connect; BlueDive keeps the pairing in your device's Keychain, so you are not asked again. See [Pairing with a PIN code](Importing-Dives-Bluetooth-Sync#pairing-with-a-pin-code).
- When BlueDive recognizes a computer only by its name or model, it checks the serial number before transferring any dive, so it never downloads from another unit of the same model by mistake. See [Connecting a device the app already knows under a different pairing](Importing-Dives-Bluetooth-Sync#connecting-a-device-the-app-already-knows-under-a-different-pairing).

## Models that share a model number

Some models share their model number with another model of their family and can't be told apart over Bluetooth, for example the Shearwater **Tern** and **Tern TX**, and the Scubapro **G2** and **G2 Console**: BlueDive detects the first of each pair. If you own a Tern TX or a G2 Console, choose its model once — in **Search for Devices** (the device row's **info** button or **Change Model**) or in **Edit Dive Computer** — and BlueDive names your dives after it from then on (see [Correcting the detected model](Importing-Dives-Bluetooth-Sync#correcting-the-detected-model)). Dives downloaded earlier keep their name until you download them again.

## Serial numbers

BlueDive shows each dive computer's serial number the way the computer and its maker's app show it: in decimal for Oceanic, Aqualung, Sherwood and Apeks (6 digits), Scubapro, Halcyon and the Suunto EON Steel family. Other brands, including Shearwater, show it as before. This applies to dives downloaded over Bluetooth and to the dive computers on the Sync screen; dives imported from a file keep the serial number written in the file.

## How icons are chosen
BlueDive picks the best available icon for each computer in three tiers:

1. **Model icon** — when the specific model is recognized, its dedicated icon and name are shown.
2. **Brand icon** — if the exact model isn't recognized, BlueDive falls back to a brand-level icon matched by a keyword in the Bluetooth advertisement name (for example "shearwater", "suunto", or "apeks"). Recognized brand keywords cover Shearwater, Suunto, Scubapro, Mares, Oceanic, Aqualung, Sherwood, Heinrichs Weikamp / OSTC, Cressi, Divesoft, Deep Six, Deepblu, McLean, Oceans, Seac, Halcyon, Ratio, DiveSystem, and Apeks.
3. **Generic icon** — if neither the model nor the brand is recognized, BlueDive shows a generic gauge icon. Garmin computers are a special case here: they display a watch-face icon instead of the generic gauge.

The icon is purely cosmetic. Even when BlueDive shows a brand or generic icon, syncing still works through libdivecomputer's broader hardware support, so your dives download normally.

## GPS positions and weather
Only a few dive computers record GPS coordinates and pass them on over Bluetooth. When a downloaded dive has coordinates, BlueDive can offer to fetch its weather from Open-Meteo right after the sync (see [Online Weather](Online-Weather)); for dives from other computers, add the site's coordinates yourself and fetch the weather from the dive's Edit Conditions screen.

## A known quirk: phantom tanks
Several families of dive computers report every configured gas slot as a separate "tank", even when only one gas was actually breathed on a given dive. This can create extra tanks with no pressure data in your dive log. The computers affected by this behaviour are:

- Aqualung i200C, i300C, i470TC, i550C, i750TC, and i770R
- Aqualung i330R, i330R Console, and Apeks DSX
- All Oceanic models (Geo, Veo, Pro Plus 4, Pro Plus X, Atom 3.1, Geo Air)
- Sherwood Sage, Beacon, Wisdom 3, and Wisdom 4
- All Heinrichs Weikamp OSTC models
- All Cressi models
- DeepSix Excursion, Crest CR-4, Genesis Centauri, and Scorpena Alpha
- Deepblu Cosmiq+
- Oceans S1
- McLean Extreme

Shearwater, Suunto, Scubapro/Uwatec, Mares, Divesoft, DiveSystem/Ratio and Seac computers are not affected — their dives already report only the tanks that were actually used. Since BlueDive 2.4, the Halcyon Symbios isn't affected either: it reports only the gases enabled on the computer, so an enabled gas you didn't breathe (a deco or bailout gas) is still imported.

BlueDive can filter these phantom tanks out, but the filter is turned off by default, so all configured gas slots are imported unless you opt in. To turn it on, enable **Settings → Bluetooth Import → Filter unused tanks** — it applies to every sync going forward, taking effect only when you're actually syncing an affected computer. Leaving it off is useful if you carried a configured-but-unused tank, such as a pony bottle or bailout cylinder, and want every gas slot imported. See [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints) for more on controlling this setting.

## Missing your dive computer?
BlueDive is source-available and welcomes contributions to add or improve dive computer support — see [CONTRIBUTING.md](https://github.com/houle988/BlueDive/blob/main/CONTRIBUTING.md) in the main repo.

## Related pages
- [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
- [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints)
