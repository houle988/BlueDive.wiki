# Tank Templates

Tank Templates save you from re-entering the same cylinder specs every time you log a dive. Set up a template once for each cylinder you use, then pick it when logging a dive to fill in the tank details instantly.

## What a template stores
- **Name** (e.g. "AL80", "Steel HP100") — required, at least 2 characters
- **Working pressure** — required
- **Volume** — optional
- **Material** — Steel, Galvanized Steel, Aluminium, or Carbon
- **Format** — Single tank, Twinset, Sidemount, Pony, Rebreather, or Other
- **Manufacturer** and **Model** — optional

Material and Format are chosen from fixed dropdown lists rather than typed in, and both can be left unset. Manufacturer and Model are free-text fields.

## Units
A template's volume and working pressure are *stored* in whichever units your global preferences were set to at the moment you created it (litres or cubic feet for volume; bar, psi, or Pa for pressure) — the unit labels shown on the New Template form reflect your preferences at that moment. Once created, a template's stored units are fixed: they are never re-stored in a different unit just because you later change your global unit preferences, and there's no per-template unit override. To create a template in different units, change your unit preferences first, then create the template.

That said, a template's stored values are always *displayed* converted to whatever is current: the Tank Templates list shows each template's summary converted to your current unit preferences (so it keeps reading correctly even after you change them), and copying a template into a dive (see below) converts its values into that specific dive's own units.

## Where to find Tank Templates
Tank Templates are managed from the **Equipment / Gear List** area of the app. Open the gear list and choose Tank Templates to view, add, edit, and delete them.

## Creating a template
1. Open the Equipment / Gear List and go to Tank Templates.
2. Tap the **+** button to open the New Template form.
3. Enter a **Name** (at least 2 characters).
4. Enter the **Working pressure** — this field is required and must be a number greater than zero; Save stays disabled until a valid pressure is entered. The field is marked with a red asterisk.
5. Optionally enter a **Volume**.
6. Optionally choose a **Material** and a **Format** from the dropdowns, or leave them unset by choosing the dash ("—") option.
7. Optionally add a **Manufacturer** and **Model**.
8. Tap **Save**.

If required information is missing, an on-screen message explains what needs fixing:
- "Template name must be at least 2 characters"
- "Working pressure is required"
- "Working pressure must be a valid number"

## Editing a template
1. Open the Tank Templates list.
2. Tap a template to open the Edit form.
3. Change any field, keeping in mind that Name and Working pressure remain required. The Edit form's validation messages are worded slightly differently from the Add form's, but enforce the same requirements.
4. Tap **Save**.

The Edit form shows the units the template already uses and confirms that they cannot be changed.

## Deleting a template
1. In the Tank Templates list, swipe a template to delete it.
2. Confirm when prompted.

Deleting a template is permanent and cannot be undone. It does not affect dives you have already logged.

## Where templates are used
- Templates are applied from the [Gas tab](Dive-Gas-Tab)'s edit sheet, under the **Copy from Tank Template** section — which only appears once you have at least one template saved. Select one in the **Template** picker, then tap **Copy Tank Information** to apply it. This converts the template's working pressure, volume, material, and format into the dive's own units and fills in the selected tank's specs; manufacturer and model are not copied.
- The Tank Templates list shows each template's full summary description (combined volume, working pressure, material, and format) for quick identification; if no details are set, a placeholder is shown instead. The picker inside the Gas tab's edit sheet shows just the template's name.

## Backup and reset
Tank Templates are included in BlueDive's gear XML import and export, so they travel with the rest of your equipment data. Performing a full data reset from Settings permanently removes all tank templates along with your other data.

## Related pages
- [Equipment & Gear List](Equipment-Gear-List)
- [Dive Detail — Gas Tab](Dive-Gas-Tab)
