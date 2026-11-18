# Supported Dive Computers

BlueDive connects to dive computers over Bluetooth with its own Bluetooth engine, built on the open-source [libdivecomputer](https://github.com/libdivecomputer/libdivecomputer) library (LGPL-2.1), which it includes unchanged. Since BlueDive 2.2, this engine replaces the libdc-swift library earlier versions used; your known dive computers, sync bookmarks and downloaded dives carry over as they are, and dives are read as before, apart from the model-specific improvements listed below. Support spans a wide range of consumer and technical-diving brands. The same computers are supported on iPhone, iPad and Mac — on a Mac, BlueDive uses its built-in Bluetooth (see [BlueDive on Mac](BlueDive-on-Mac)).

## Brands with specific model icons/recognition
BlueDive has explicit model-level recognition for the following computers, showing the correct model name for each and, for most of them, a dedicated icon too (the Scubapro Aladin Sport Matrix, the only recognized model without its own artwork, shows the Scubapro brand icon instead):

- **Shearwater**: Perdix, Perdix 2, Perdix 3, Perdix AI, Peregrine, Peregrine TX, Petrel 2, Petrel 3, Teric, Tern, Tern TX, NERD 2
- **Suunto**: D5, EON Core, EON Steel, EON Steel Black
- **Scubapro**: G2, G2 Console, G2 HUD, G2 TEK, G3, Aladin A1, Aladin A2, Aladin H Matrix, Aladin Sport Matrix, Luna 2.0, Luna 2.0 AI
- **Mares**: Genius, Icon HD, Puck 4, Puck Air 2, Puck Lite, Puck Pro, Puck Pro +, Puck Pro EZ, Puck Pro Ultra, Quad, Quad 2, Quad Air, Quad Ci, Sirius, Sirius L, Smart, Smart Air, Smart Apnea
- **Aqualung**: i200C (incl. 2nd generation), i300C, i330R, i330R Console, i470TC, i550C, i750TC, i770R
- **Oceanic**: Atom 3.1, Geo 4.0, Geo Air, Pro Plus 4, Pro Plus X, Veo 4.0
- **Heinrichs Weikamp (HW)**: OSTC 2, OSTC 2 TR, OSTC 3, OSTC 4, OSTC 5, OSTC Nano, OSTC Plus, OSTC Sport, OSTC cR
- **Cressi**: Cartesio, Donatello, Goa, Leonardo 2.0, Michelangelo, Neon, Nepto, Raffaello
- **Divesoft**: Freedom, Liberty
- **Halcyon**: Symbios HUD, Symbios Handset
- **Ratio**: iX3M 2021 GPS Fancy/Easy/Pro/Deep/Tech+/Reb, iDive 2 Free/Fancy/Easy/Pro/Deep/Tech/Reb, iX3M 2 GPS Gauge/Easy/Pro/Deep/Tech/Reb, iX3M 2 Gauge/Easy/Pro/Deep/Tech+, ATOM
- **Sherwood**: Beacon, Sage, Wisdom 3, Wisdom 4
- **Apeks**: DSX
- **DeepSix / Deep Six**: Excursion
- **Deepblu**: Cosmiq+
- **McLean**: Extreme
- **Seac**: Tablet
- **Oceans**: S1
- **Crest**: CR-4
- **Genesis**: Centauri
- **Scorpena**: Alpha

Cressi computers are shown under their real model name in the scanner. Earlier versions of BlueDive showed many Cressi models as a Cressi Cartesio.

## What is downloaded
Every computer sends its dive profile. Depending on the model, BlueDive also saves its gases and tank pressures, the maximum and average depth the computer recorded, its dive time to the second, the surface pressure, the time to surface (TTS) and remaining bottom time (RBT) and, on rebreathers, the CCR setpoints — see [What BlueDive saves from your dive computer](Importing-Dives-Bluetooth-Sync#what-bluedive-saves-from-your-dive-computer).

Some models send more than others. For example, the Apeks DSX also sends its minimum and maximum temperatures, its decompression model (Bühlmann with gradient factors) and PPO₂ and CNS readings in the profile, and the Aqualung i770R its minimum temperature and water salinity. The Apeks DSX no longer reports salinity, because its value wasn't decoded correctly; DSX dives imported earlier keep the water type they were saved with.

BlueDive 2.2 also includes a newer libdivecomputer, which brings a few improvements for specific models:

- **Apeks DSX** — the helium content of gas mixes is now read correctly. To correct trimix dives downloaded earlier, download them again with [Download All Dives](Importing-Dives-Bluetooth-Sync#download-all-dives).
- **Aqualung i330R and Apeks DSX** — a failed read of the computer's memory is retried a few times instead of ending the sync.
- **Mares** (Icon HD family) — a dive whose data the computer reports as unavailable is downloaded with its summary only, instead of ending the download.

## Pairing and serial checks

- The Aqualung i330R and the Apeks DSX ask for a 6-digit PIN code the first time you connect; BlueDive keeps the pairing in your device's Keychain, so you are not asked again. See [Pairing with a PIN code](Importing-Dives-Bluetooth-Sync#pairing-with-a-pin-code).
- When BlueDive recognizes a computer only by its name or model, it checks the serial number before transferring any dive, so it never downloads from another unit of the same model by mistake. See [Connecting a device the app already knows under a different pairing](Importing-Dives-Bluetooth-Sync#connecting-a-device-the-app-already-knows-under-a-different-pairing).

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

Shearwater, Suunto, Scubapro/Uwatec, Mares, Divesoft, DiveSystem/Ratio, Seac, and Halcyon computers are not affected — their dives already report only the tanks that were actually used.

BlueDive can filter these phantom tanks out, but the filter is turned off by default, so all configured gas slots are imported unless you opt in. To turn it on, enable **Settings → Bluetooth Import → Filter unused tanks** — it applies to every sync going forward, taking effect only when you're actually syncing an affected computer. Leaving it off is useful if you carried a configured-but-unused tank, such as a pony bottle or bailout cylinder, and want every gas slot imported. See [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints) for more on controlling this setting.

## Missing your dive computer?
BlueDive is source-available and welcomes contributions to add or improve dive computer support — see [CONTRIBUTING.md](https://github.com/houle988/BlueDive/blob/main/CONTRIBUTING.md) in the main repo.

## Related pages
- [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
- [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints)
