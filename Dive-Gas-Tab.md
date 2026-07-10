# Dive Detail — Gas Tab

The **Gas** tab (icon: bubbles) covers breathing gas, tank pressures, consumption rates, and decompression data for a dive.

## Tanks
- **Tank** and **Tank and Gas Blend** — the cylinder(s) used and the gas mix in each. Tank specs can be filled from your saved [Tank Templates](Tank-Templates).

## Pressure & Consumption
- Starting/ending tank pressures.
- Per-tank **RMV** (Respiratory Minute Volume) and **SAC** (Surface Air Consumption).
- Two notes appear when these can't be calculated:
  - "Multi-tank RMV/SAC requires dive computer data"
  - "Usage time required for per-tank RMV/SAC"

## Decompression & Algorithm
- **GF Low** and **GF High** — the gradient factors used by the dive computer.
- **CNS O₂ Toxicity** — cumulative central-nervous-system oxygen exposure.
- **Dive Type** as reported by the computer.
- **Deco Stops** — a table of required stops with **Depth**, **Duration**, and **Type**.

Most of this section is populated from dive computer data during a [Bluetooth sync](Importing-Dives-Bluetooth-Sync); manually-entered dives will have less of it filled in.

## Phantom tanks
Some dive computer brands report every gas slot configured on the computer, not just the ones actually used on the dive — see [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints) if unused tanks appear here after a sync.

## Related pages
- [Dive Detail — Samples Tab](Dive-Samples-Tab)
- [Tank Templates](Tank-Templates)
