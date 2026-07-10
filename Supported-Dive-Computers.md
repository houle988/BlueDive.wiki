# Supported Dive Computers

BlueDive connects to dive computers over Bluetooth using its own forks of the open-source [libdivecomputer](https://github.com/houle988/libdivecomputer) and [libdc-swift](https://github.com/houle988/libdc-swift) libraries (LGPL-2.1). Support spans a wide range of consumer and technical-diving brands.

## Brands with specific model icons/recognition
Based on the current device icon catalogue, BlueDive has explicit model-level recognition for:

- **Shearwater**: Perdix, Perdix 2, Perdix 3, Perdix AI, Peregrine, Peregrine TX, Petrel, Petrel 2, Petrel 3, Teric, Tern, Tern TX, NERD 2
- **Suunto**: D5, EON Core, EON Steel, EON Steel Black
- **Scubapro**: G2, G2 Console, G2 HUD, G2 TEK, G3, Aladin A1, Aladin A2, Luna 2.0, Luna 2.0 AI
- **Mares**: Genius, Icon HD, Puck 4, Puck Air 2, Puck Pro, Quad, Quad 2, Quad Air, Quad Ci, Sirius, Sirius L, Smart, Smart Air, Smart Apnea
- **Aqualung**: i200C, i300C, i330R, i330R Console, i550C, i770R
- **Oceanic**: Atom 3.1, Geo 4.0, Geo Air, Pro Plus 4, Veo 4.0
- **Heinrichs Weikamp (HW)**: OSTC 2, OSTC 2 TR, OSTC 3, OSTC 4, OSTC 5, OSTC Nano, OSTC Plus, OSTC Sport, OSTC cR
- **Cressi**: Cartesio, Donatello, Goa, Leonardo 2.0
- **Divesoft**: Freedom, Liberty
- **Halcyon**: Symbios HUD, Symbios Handset
- **Ratio**: iDive 2 Deep/Easy/Free, iDive Color Deep/Easy/Free
- **DiveSystem**: iDive Deep, iDive Easy, iDive Free
- **Sherwood**: Sage, Wisdom 3
- **Apeks**: DSX
- **DeepSix / Deep Six**: Excursion
- **Deepblu**: Cosmiq
- **McLean**: Extreme
- **Seac**: Tablet
- **Oceans**: S1

If a specific model isn't recognised, BlueDive falls back to a brand-level icon (matched by a keyword in the Bluetooth advertisement name, e.g. "shearwater"), and finally to a generic gauge icon if the brand itself isn't recognised — the *sync* still works via libdivecomputer's broader hardware support even when the icon doesn't.

## A known quirk: phantom tanks
Several brands (Aqualung, Oceanic, Sherwood, HW OSTC, Cressi, DeepSix, Deepblu, Oceans, McLean) report every configured gas slot on the computer, even if only one was used on a given dive. BlueDive filters these out by default — see [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints) for how to control this.

## Missing your dive computer?
BlueDive is source-available and welcomes contributions to add or improve dive computer support — see [CONTRIBUTING.md](https://github.com/houle988/BlueDive/blob/main/CONTRIBUTING.md) in the main repo.

## Related pages
- [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
- [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints)
