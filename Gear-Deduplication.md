# Gear Deduplication

When importing gear — whether from a BlueDive XML backup, a MacDive CSV file, or as part of a dive import — BlueDive checks each incoming item against your existing inventory and skips anything that already appears to be there. This prevents your gear list from accumulating duplicates every time you restore from a backup or re-import a logbook.

## When deduplication runs

- **Standalone gear import** — when you import a BlueDive Gear XML or a MacDive CSV from the Equipment tab.
- **Dive import** — when dives are imported from any file format (BlueDive XML, MacDive XML, UDDF, Subsurface XML) and those dives reference gear items, each item is checked against your inventory before being linked to the dive.

## How matching works

BlueDive uses a two-level matching strategy. It tries the most reliable method first, then falls back if needed.

### Level 1 — Unique ID match (BlueDive exports only)

BlueDive's own XML export embeds a unique identifier for every gear item. When you import a BlueDive XML file, each item's ID is looked up directly in your inventory. If a match is found, that item is reused — nothing new is created.

This level only applies to BlueDive-exported files. MacDive XML, Subsurface XML, UDDF, and CSV files do not carry these identifiers.

### Level 2 — Semantic match (all formats)

When no ID match is found — or when the file format doesn't carry IDs — BlueDive compares the following fields:

1. **Name** — compared case-insensitively after trimming whitespace. Must match.
2. **Category** — must match exactly (e.g., "Tank", "First Stage").
3. **Serial number vs. diver name** — the result depends on whether the items have a serial number:
   - **Both items have a serial number** — the serial numbers are compared (case-insensitive, trimmed). If they match, the items are considered the same piece of gear, regardless of who owns it.
   - **Neither item has a serial number** — the diver name is compared instead. Both the name and diver must match for the items to be considered the same.
   - **One has a serial and the other doesn't** — the items are treated as different and no merge occurs.

Serial numbers that are placeholder values — `n/a`, `na`, `unknown`, `none`, `0`, `00`, `-`, or `--` — are treated the same as having no serial number.

## What happens when a match is found

BlueDive reuses the existing item rather than creating a new one. No duplicate appears in your inventory.

If the incoming item includes service history, BlueDive also checks whether that history should be carried over to the existing item:

- The service history and last service date are updated only if the imported date is more recent than what's already recorded. If the import has no date at all, its history is used only when the existing item has no service history of its own. In any other case, nothing changes.
- When the incoming data does win, its service history replaces what was stored — records are not combined. Plain-text notes from an older import are never used to overwrite a structured maintenance history (individual service entries with date, description, and cost).

## Import format summary

| Format | Unique ID | Deduplication method |
|---|---|---|
| BlueDive Gear XML | Yes | ID match, then semantic match |
| MacDive CSV | No | Semantic match only |
| BlueDive Dive XML | Yes (gear) | ID match, then semantic match |
| MacDive Dive XML | No | Semantic match only |
| Subsurface XML | No | Semantic match only |
| UDDF | No | Semantic match only |

## Related pages

- [Equipment & Gear List](Equipment-Gear-List)
- [Gear Service & Maintenance](Gear-Service-and-Maintenance)
- [Importing Dives From a File](Importing-Dives-From-File)
- [Duplicate Detection](Duplicate-Detection)
