# Duplicate Detection

When importing dives — whether from a file or over Bluetooth — BlueDive tries to avoid creating duplicate entries for a dive you've already logged.

## How matching works

BlueDive uses different strategies depending on how a dive was imported. Each strategy is tried in order from most to least reliable; the first one that produces a match wins.

### Bluetooth sync

During a Bluetooth sync, BlueDive builds a fingerprint index from dives already in your logbook that share the same dive computer serial number, then checks each incoming dive against that index. The index spans from 24 hours before the earliest dive in the incoming batch to 24 hours after the latest, and is only built when the batch has a resolvable, non-sentinel serial number. No user-facing duplicate sheet is shown — matched dives are either silently skipped (normal sync) or silently merged (re-download mode).

### File import

When importing from a file (BlueDive XML, MacDive XML, UDDF, Subsurface XML, or Garmin FIT), BlueDive runs each incoming dive through up to six matching paths in order:

| Path | Reason shown | Confidence | Signal used |
|---|---|---|---|
| A | **BlueDive ID** | High | SwiftData UUID from `<id>` tag — only present in files exported by this app |
| A-L | **Same logbook record (Legacy)** | High | UUID found in the old `<identifier>` field (files exported by an earlier version of this app) |
| B | **Same dive computer & fingerprint** | High | Dive computer serial number + dive fingerprint + profile sanity (depth ±1 m, duration ±2 min) |
| C | **Same dive ID & serial** | Medium | Computer-assigned dive identifier + confirmed-equal serial, timestamps within 3 minutes |
| D | **Same dive ID & profile** | Medium | Computer-assigned dive identifier + compatible serial, timestamps within 24 h (or 2 h when serials are not both confirmed equal), depth and duration within tolerance |
| E | **Same date, depth and duration** | Low | Timestamp within ±3 min, maximum depth (±1 m), and duration (±2 min) — heuristic fallback; dives where both sides have a site name, serial number, or diver name and those values differ are excluded even when date and profile match |

A dive only reaches a given path if all higher-confidence paths missed. For example, a BlueDive XML file produced by a current export always carries a UUID in `<id>`, so its identity is always resolved conclusively via Path A's ID lookup — either it matches an existing dive with that same ID (a duplicate), or it doesn't (correctly treated as new) — and it never needs to fall through to the lower-confidence heuristic paths either way.

### Match confidence

The confidence level tells you how certain BlueDive is that the matched dive is genuinely the same dive:

- **High** — a unique identifier or cryptographic fingerprint was matched; false positives are extremely unlikely.
- **Medium** — a computer-assigned ID was matched alongside a compatible serial number and timestamp; reliable for well-formed imports.
- **Low** — date, depth, and duration were matched; dives where both sides have a site name, serial number, or diver name and those values differ are excluded. Correct for most dives but more likely to produce false positives when dives at the same site are very similar.

## The Duplicates Detected review

When BlueDive finds one or more dives in a file that already appear in your logbook, it shows a **Duplicates Detected** review before anything is imported, so you stay in control of what gets added.

At the top, a summary card gives you the counts at a glance:

- **In file** — the number of dives parsed from the file with a valid date; dives without a timestamp are excluded before matching begins.
- **Duplicates** — how many of those dives already exist in your logbook.
- **New** — how many dives are not yet in your logbook.

Tapping the **Duplicates** or **New** tile filters the list below to show only that category, making it easier to track progress and review what's new before importing. The list always shows one category at a time — it opens on **Duplicates**; tap **New** to switch.

If the file has a name, it is shown beneath the counts so you can confirm you're reviewing the right import.

Below the summary, BlueDive lists every dive it flagged as already in your logbook. Each entry shows:

- The dive site name.
- The date and time of the dive.
- The maximum depth and duration.
- The dive number from your logbook, when one exists.
- The reason it was matched — one of the six reasons in the table above.

When there are many duplicates, only the first few are shown at first. Use **See All** to expand the full list and **Show Less** to collapse it again.

## Choosing what to do

The review offers three choices:

- **Skip Duplicates and Import the Rest** — adds only the new dives and leaves your existing dives untouched, so nothing is overwritten. When every dive in the file is already in your logbook, this option instead reads "Skip — Nothing New to Import" and there is nothing to add.
- **Import All Anyway** — imports every dive in the file, including the ones flagged as duplicates. This creates a second copy of each matched dive, so use it only when you intentionally want the duplicates added.
- **Cancel** — closes the review without importing anything.

Because "Import All Anyway" creates additional copies rather than combining dives, importing the same file more than once can leave you with repeated entries. **Don't use [Merge Dives](Merging-Dives) to clean up a duplicate pair** — it's built for combining two genuinely *different* dives (for example, a manual placeholder entry and a later Bluetooth-synced copy of the same real-world dive), and appends one dive's full profile after the other's with a time offset. Run on two copies of the *same* already-imported dive, it would splice a second copy of the same profile onto the first as if they were sequential dives, corrupting the data. If a duplicate carries a detail — a note, a photo, a tag — you want to keep, copy it over by hand and delete the extra copy; there's no automated way to combine an imported duplicate into an existing dive.

## Technical reference — import type path map

This table shows which paths are reachable for each import type, in the order they are attempted. BLE sync uses a separate code path (shown as `fp`) and is not included in the six-path chain: it is a direct serial-scoped fingerprint lookup with no profile sanity check, so it is not the file-import Path B.

```
┌──────────────────────────────────┬───────────┬────────────────┬────────┬──────┬──────┬──────────────────────────────┬────────┐
│ Import type                      │ recordID  │ identifier     │ serial │ fp   │ Path │ Outcome                      │ Conf.  │
├──────────────────────────────────┼───────────┼────────────────┼────────┼──────┼──────┼──────────────────────────────┼────────┤
│ BLE sync · matched               │ —         │ —              │ ✓      │ ✓    │ fp   │ Silently skipped             │ —      │
│ BLE re-download · matched        │ —         │ —              │ ✓      │ ✓    │ fp   │ Merged (computer data)       │ —      │
│ BLE sync/re-download · no match  │ —         │ —              │ ✓      │ ✓    │ —    │ Inserted as new              │ —      │
│ BLE sync/re-download · no serial │ —         │ —              │ ✗      │ ✓ *  │ —    │ Always inserted (no dedup)   │ —      │
├──────────────────────────────────┼───────────┼────────────────┼────────┼──────┼──────┼──────────────────────────────┼────────┤
│ BlueDive XML · BLE · new         │ UUID ✓    │ nil            │ ✓      │ ✓    │ A    │ BlueDive ID                  │ High   │
│   └ fallback if UUID not in DB   │ UUID miss │ nil            │ ✓      │ ✓    │ B    │ Same dive computer & fp      │ High   │
│     └ fallback                   │ UUID miss │ nil            │ ✓      │ ✓    │ E    │ Same date, depth and duration│ Low    │
├──────────────────────────────────┼───────────┼────────────────┼────────┼──────┼──────┼──────────────────────────────┼────────┤
│ BlueDive XML · BLE · old         │ nil       │ nil            │ ✓      │ ✓    │ B    │ Same dive computer & fp      │ High   │
│   └ fallback (sentinel serial)   │ nil       │ nil            │ ✗      │ ✓    │ E    │ Same date, depth and duration│ Low    │
├──────────────────────────────────┼───────────┼────────────────┼────────┼──────┼──────┼──────────────────────────────┼────────┤
│ BlueDive XML · Manual · new      │ UUID ✓    │ nil            │ nil    │ nil  │ A    │ BlueDive ID                  │ High   │
│   └ fallback if UUID not in DB   │ UUID miss │ nil            │ nil    │ nil  │ E    │ Same date, depth and duration│ Low    │
├──────────────────────────────────┼───────────┼────────────────┼────────┼──────┼──────┼──────────────────────────────┼────────┤
│ BlueDive XML · Manual · old      │ nil       │ nil            │ nil    │ nil  │ E    │ Same date, depth and duration│ Low    │
├──────────────────────────────────┼───────────┼────────────────┼────────┼──────┼──────┼──────────────────────────────┼────────┤
│ BlueDive XML · MacDive · new     │ UUID ✓    │ "42"           │ ✓      │ nil  │ A    │ BlueDive ID                  │ High   │
│   └ fallback if UUID not in DB   │ UUID miss │ "42"           │ ✓      │ nil  │ C    │ Same dive ID & serial        │ Med    │
│                                  │ UUID miss │ "42"           │ ✓      │ nil  │ D    │ Same dive ID & profile       │ Med    │
│     └ fallback                   │ UUID miss │ "42"           │ ✓      │ nil  │ E    │ Same date, depth and duration│ Low    │
├──────────────────────────────────┼───────────┼────────────────┼────────┼──────┼──────┼──────────────────────────────┼────────┤
│ BlueDive XML · MacDive · old     │ nil       │ "42"           │ ✓      │ nil  │ C    │ Same dive ID & serial        │ Med    │
│                                  │ nil       │ "42"           │ ✓      │ nil  │ D    │ Same dive ID & profile       │ Med    │
│   └ fallback                     │ nil       │ "42"           │ ✓      │ nil  │ E    │ Same date, depth and duration│ Low    │
├──────────────────────────────────┼───────────┼────────────────┼────────┼──────┼──────┼──────────────────────────────┼────────┤
│ BlueDive XML · legacy (A-L)      │ nil       │ UUID           │ any    │ any  │ A-L  │ Same logbook record (Legacy) │ High   │
├──────────────────────────────────┼───────────┼────────────────┼────────┼──────┼──────┼──────────────────────────────┼────────┤
│ MacDive XML direct               │ nil       │ "42"           │ ✓      │ nil  │ C    │ Same dive ID & serial        │ Med    │
│                                  │ nil       │ "42"           │ ✓      │ nil  │ D    │ Same dive ID & profile       │ Med    │
│   └ fallback (no serial)         │ nil       │ "42"           │ nil    │ nil  │ E    │ Same date, depth and duration│ Low    │
├──────────────────────────────────┼───────────┼────────────────┼────────┼──────┼──────┼──────────────────────────────┼────────┤
│ Subsurface XML · with serial     │ nil       │ hash           │ ✓      │ nil  │ C    │ Same dive ID & serial        │ Med    │
│                                  │ nil       │ hash           │ ✓      │ nil  │ D    │ Same dive ID & profile       │ Med    │
│   └ fallback                     │ nil       │ hash           │ ✓      │ nil  │ E    │ Same date, depth and duration│ Low    │
├──────────────────────────────────┼───────────┼────────────────┼────────┼──────┼──────┼──────────────────────────────┼────────┤
│ Subsurface XML · no serial       │ nil       │ hash           │ nil    │ nil  │ E    │ Same date, depth and duration│ Low    │
├──────────────────────────────────┼───────────┼────────────────┼────────┼──────┼──────┼──────────────────────────────┼────────┤
│ Subsurface XML · no diveid       │ nil       │ nil            │ n/a    │ nil  │ E    │ Same date, depth and duration│ Low    │
├──────────────────────────────────┼───────────┼────────────────┼────────┼──────┼──────┼──────────────────────────────┼────────┤
│ UDDF                             │ nil       │ nil            │ ✓/✗    │ nil  │ E    │ Same date, depth and duration│ Low    │
├──────────────────────────────────┼───────────┼────────────────┼────────┼──────┼──────┼──────────────────────────────┼────────┤
│ Garmin FIT · with serial         │ nil       │ "serial-ts" †  │ ✓      │ nil  │ C    │ Same dive ID & serial        │ Med    │
│                                  │ nil       │ "serial-ts" †  │ ✓      │ nil  │ D §  │ Same dive ID & profile       │ Med    │
│   └ fallback                     │ nil       │ "serial-ts" †  │ ✓      │ nil  │ E    │ Same date, depth and duration│ Low    │
├──────────────────────────────────┼───────────┼────────────────┼────────┼──────┼──────┼──────────────────────────────┼────────┤
│ Garmin FIT · no serial           │ nil       │ "timestamp" †  │ ✗      │ nil  │ E    │ Same date, depth and duration│ Low    │
└──────────────────────────────────┴───────────┴────────────────┴────────┴──────┴──────┴──────────────────────────────┴────────┘

*  fp stored on the dive by libdcswift but unused for dedup — dict is empty when serial
   cannot be normalised.
†  FIT identifier is a non-UUID numeric string ("serial-FITtimestamp" or bare "FITtimestamp"),
   not a logbook integer — routes to the identifier dict (C/D/E), not Path A or A-L.
§  Path D fires only when the stored dive's timestamp was manually edited >3 min after
   first import (identifier + serial still match; Δt then exceeds C's 3-min window,
   falling through to the profile check).
```

**"new" vs "old" format:** BlueDive XML files exported by the current app always include a `<id>` tag carrying a stable UUID (`recordID`). Files exported by an older version used `<identifier>` for the computer ID only; BLE-synced dives in those files had no stable UUID and must rely on Path B or E.

**Subsurface XML:** Each Subsurface dive carries libdivecomputer's stable dive hash (from the `diveid` attribute) as its identifier, so it routes through Paths C → D → E — plus the dive-computer serial when the file records one. It has no BlueDive `recordID` and no fingerprint, so Paths A, A-L, and B never apply. This is the same matching class as a direct MacDive XML import. Dives with no `diveid` (such as manually entered Subsurface dives) have no identifier and match through Path E only. A serial-less dive can also still reach Path D if the existing dive it matches happens to carry a serial.

**Sentinel serials:** The following serial values are treated as non-unique and excluded from fingerprint matching: `0`, `00000000`, `unknown`, `n/a`. Matching is case- and whitespace-insensitive — the serial is trimmed and lowercased before comparison, so `" UNKNOWN "` and `"N/A"` are also excluded. Empty strings (after trimming) are excluded by the same guard.

**Path C vs D:** Both require a computer-assigned identifier (`<identifier>`). Path C fires when both serials are confirmed equal and timestamps are within 3 minutes — high certainty that this is the same computer and the same dive. Path D fires when the serial is compatible (not necessarily confirmed equal) and timestamps fall within the `dateLimit` — 24 h when both serials are confirmed equal, 2 h otherwise — but additionally requires a depth and duration profile check to confirm.

**identifierRejectedIDs:** When a candidate fails the identifier path due to a diver-name mismatch, a hard serial mismatch, or a profile check failure, it is added to a per-call rejected set. The heuristic (Path E) will not re-match any dive in that set, preventing a correctly-rejected candidate from slipping through via the looser date/depth heuristic.

**consumedExistingIDs:** Once an existing logbook dive is claimed by an incoming dive during a batch import, it is added to a per-batch consumed set and excluded from all subsequent path lookups. This guarantees that a single existing dive can only be matched once per import batch, even if multiple incoming dives would otherwise qualify as matches.

### Path signal summary

```
┌──────┬─────────────────────────────────────────────────────────┬──────────────────────────────────┬────────┐
│ Path │ Signal                                                  │ Reason                           │ Conf.  │
├──────┼─────────────────────────────────────────────────────────┼──────────────────────────────────┼────────┤
│  A   │ recordID UUID → exact dict lookup                       │ BlueDive ID                      │ High   │
├──────┼─────────────────────────────────────────────────────────┼──────────────────────────────────┼────────┤
│ A-L  │ identifier parses as UUID → recordID dict (legacy)      │ Same logbook record (Legacy)     │ High   │
├──────┼─────────────────────────────────────────────────────────┼──────────────────────────────────┼────────┤
│  B   │ serial (normalised) + fingerprint → exact dict lookup   │ Same dive computer & fingerprint │ High   │
│      │ no Δt check — fingerprint alone is definitive           │                                  │        │
│      │ profile sanity guard: depth ±1m & duration ±2min        │                                  │        │
│      │ (guards against fingerprint collision; rarely fires)    │                                  │        │
├──────┼─────────────────────────────────────────────────────────┼──────────────────────────────────┼────────┤
│  C   │ identifier dict lookup                                  │ Same dive ID & serial            │ Medium │
│      │ + serials confirmed equal (non-empty & identical)       │                                  │        │
│      │ + Δt ≤ 3 min — both required; no profile check          │                                  │        │
├──────┼─────────────────────────────────────────────────────────┼──────────────────────────────────┼────────┤
│  D   │ identifier dict lookup (C not matched)                  │ Same dive ID & profile           │ Medium │
│      │ + serial compatible (present, not contradicting)        │                                  │        │
│      │ + Δt < 24 h (serials equal) or < 2 h (serials compat.)  │                                  │        │
│      │ + depth ±1m & duration ±2min profile check (required)   │                                  │        │
├──────┼─────────────────────────────────────────────────────────┼──────────────────────────────────┼────────┤
│  E   │ Δt ≤ 3 min + depth ±1m + duration ±2min                 │ Same date, depth and duration    │ Low    │
│      │ → rejected as new dive (not duplicate) when both sides  │                                  │        │
│      │   non-empty and differ:                                 │                                  │        │
│      │   site name · serial number · diver name                │                                  │        │
└──────┴─────────────────────────────────────────────────────────┴──────────────────────────────────┴────────┘

```

## Related pages

- [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
- [Importing Dives From a File](Importing-Dives-From-File)
- [Merging Dives](Merging-Dives)
- [Dive Computer Sync & Fingerprints](Dive-Computer-Sync-Fingerprints)
