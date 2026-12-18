# Merging Dives

Sometimes the same dive ends up logged twice — for example, a manual entry made before you had a chance to sync your dive computer. BlueDive lets you combine two entries into one.

## How to merge
From the overflow (**•••**) menu on the Dives tab, choose **Merge Dives** (only shown once you have 2 or more dives; it sits with **Edit Multiple Dives** in the menu's last group).

You can also start from a dive: swipe it to the right and choose **Options → Merge with…**, or choose **Merge with…** in its context menu (right-click on Mac). The merge sheet then opens with that dive already chosen as the first dive (see [The Main Screen](The-Main-Screen#dive-options)).

## How it works
1. In the merge sheet, select **exactly two dives** to combine by tapping them in the dive list. The list shows the dives currently shown in your Dives list, so the diver filter and any other active filters apply; clear them first if a dive you want is missing.
2. The **earlier dive is kept** as the surviving entry. When the two share the same timestamp, the one whose first tank has the higher start pressure is kept.
3. The two dives are combined: the later dive's **profile samples are appended**, time-shifted to start right after the earlier dive's last recorded sample plus the later dive's own recorded surface interval (or with no shift beyond the last sample if no surface interval was recorded). The kept dive's **maximum depth** is the deepest of the combined profile and the maximum depth each dive had stored, so a maximum your dive computer recorded between two profile samples isn't lost (the later dive's stored maximum is compared only when both dives were recorded in the same depth unit). Its **average depth** and **duration** are recalculated from the combined profile samples, its **highest and lowest temperatures** are taken from both dives, and the dive computer's **CNS %** is combined from both dives: the higher of the two when the later dive's value already includes the earlier one's, or their sum when the dive computer started again from zero (not capped at 100%). When neither dive has profile samples, the duration becomes the two durations plus the surface interval. With profile samples, the merged **Duration** is the length of the combined profile (the same as its **Profile Time**), rounded to the nearest minute. Either way the merged duration is in whole minutes: a dive time recorded to the second by the dive computer no longer describes the combined dive, so its seconds are dropped. The merged dive keeps the earlier dive's **surface pressure**, or takes the later dive's when the earlier one has none. It keeps the earlier dive's **tide** and **import time zone** only. CCR setpoints in the later dive's profile samples are carried over with them. **Tank end pressures** (tank 1 with tank 1, and so on) and the **exit GPS** location are taken from the later dive, while start pressures and entry GPS stay from the earlier one (when the earlier dive has no tanks, the later dive's tanks are used); if the later dive has no exit GPS, the merged dive has none either. **Decompression data** (deco stops and the deco-dive flag) is also carried into the merged dive; the decompression algorithm is taken from the later dive only if the earlier dive didn't already record one. Any tank used only in the later dive (for example a stage or deco bottle) is appended to the merged tank list so its gas-switch events and readings still resolve correctly. The later dive's **photos**, **marine life**, and **equipment** also move to the merged dive: photos keep their place on the combined profile, equipment already on the earlier dive isn't added twice, and a critter logged on both dives is combined into one sighting with the larger of the two quantities.
4. Tap **Merge**, then confirm with **Merge** in the **Merge dives?** dialog. The confirmation names the dive that will actually be deleted, and discloses that the merged dive keeps the surface interval between the two — so the combined duration, average depth, and SAC reflect the whole excursion, not just each dive's submerged time. On the [Deco & O₂ tab](Dive-Deco-O2-Tab), a merged surface interval (longer than 10 minutes, with both ends at 3 m or shallower) counts no oxygen exposure, and the CNS carried across it is halved every 90 minutes, as at the surface. The second (later) dive is deleted, leaving a single combined entry.

The sheet has a **Selection** card at the top and a **Dives** card below it. Each dive is shown as a card-style row: the country's flag (replaced by the slot number, 1 or 2, once the dive is chosen), the dive number and the site, then the place, then the start date and time and the duration, as in the dive list. A chosen dive is outlined and checked.

Each dive you pick fills one of the two selection slots at the top of the sheet. Tapping a selected dive again clears it, and if both slots are already full, tapping another dive replaces your second choice. You can only complete the merge once two dives are chosen. While photos are still being added to one of the selected dives, merging is unavailable and the sheet shows a note asking you to wait until the import has finished.

## Finding a dive in the list
When more than five dives are listed, a search box appears above the dive list to help you narrow things down. You can search by:
- **Dive site name**
- **Location**
- **Country**
- **Dive number** — typed as plain digits or as it is shown, with a "#" or your region's thousands separator (for example "#1,234" or "1 234"). Part of a number also matches ("12" also finds dive 125), but "12.5" does not find dive 125.

As you type, the list updates to show only dives that match; the **×** button in the field clears the search. The search box stays shown while it holds text, even if the list gets shorter. With five or fewer dives and no search text, the full list is shown without a search box.

## A note on scope
This is designed mainly for combining a manual entry with a later Bluetooth-synced one (or vice versa). It always keeps the earlier dive and folds the later dive's data into it, so it's best used when the two entries really are the same dive — not for reconciling two independent, fully-detailed logs.

Re-downloading with **Download All Dives** undoes a merge of dives from that dive computer: the kept dive goes back to the computer's original first dive, and a second dive that came from the same computer is downloaded again as a dive of its own (see [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync#download-all-dives)).

## Related pages
- [Adding a Dive Manually](Adding-a-Dive-Manually)
- [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
- [Duplicate Detection](Duplicate-Detection)
- [Edit Multiple Dives](Edit-Multiple-Dives)
