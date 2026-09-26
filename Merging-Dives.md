# Merging Dives

Sometimes the same dive ends up logged twice — for example, a manual entry made before you had a chance to sync your dive computer. BlueDive lets you combine two entries into one.

## How to merge
From the overflow (**•••**) menu on the Dives tab, choose **Merge Dives** (only shown once you have 2 or more dives).

## How it works
1. In the merge sheet, select **exactly two dives** to combine by tapping them in the dive list.
2. The **earlier dive is kept** as the surviving entry. When the two share the same timestamp, the one with the higher tank start pressure is kept.
3. The two dives are combined: the later dive's **profile samples are appended**, time-shifted to start right after the earlier dive's last recorded sample plus the later dive's own recorded surface interval (or with no shift beyond the last sample if no surface interval was recorded). The kept dive's **maximum depth, average depth, duration, and highest/lowest temperatures** are recalculated from both dives together, and **CNS %** is summed from both dives (capped at 100%). **Tank end pressures** and the **exit GPS** location are taken from the later dive, while start pressure and entry GPS stay from the earlier one. **Decompression data** (deco stops and the deco-dive flag) is also carried into the merged dive; the decompression algorithm is taken from the later dive only if the earlier dive didn't already record one. Any tank used only in the later dive (for example a stage or deco bottle) is appended to the merged tank list so its gas-switch events and readings still resolve correctly.
4. Confirm the merge. The confirmation names the dive that will actually be deleted, and discloses that the merged dive keeps the surface interval between the two — so the combined duration, average depth, and SAC reflect the whole excursion, not just each dive's submerged time. The second (later) dive is deleted, leaving a single combined entry.

Each dive you pick fills one of the two selection slots at the top of the sheet. Tapping a selected dive again clears it, and if both slots are already full, tapping another dive replaces your second choice. You can only complete the merge once two dives are chosen.

## Finding a dive in the list
When your logbook has more than five dives, a search box appears above the dive list to help you narrow things down. You can search by:
- **Dive site name**
- **Location**
- **Dive number**

As you type, the list updates to show only dives that match. With five or fewer dives, the full list is shown without a search box.

## A note on scope
This is designed mainly for combining a manual entry with a later Bluetooth-synced one (or vice versa). It always keeps the earlier dive and folds the later dive's data into it, so it's best used when the two entries really are the same dive — not for reconciling two independent, fully-detailed logs.

## Related pages
- [Adding a Dive Manually](Adding-a-Dive-Manually)
- [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
- [Duplicate Detection](Duplicate-Detection)
