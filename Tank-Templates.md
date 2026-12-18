# Tank Templates

Tank Templates save you from re-entering the same cylinder specs every time you log a dive. Set up a template once for each cylinder you use, then pick it when logging a dive to fill in the tank details instantly.

## What a template stores
- **Name** (e.g. "AL80", "Steel HP100") — required, at least 2 characters
- **Diver** — optional; leave it empty to use the template for every diver (see [Templates and divers](#templates-and-divers))
- **Working pressure** — required
- **Volume** — optional
- **Material** — Steel, Galvanized Steel, Aluminium, or Carbon
- **Format** — Single tank, Twinset, Sidemount, Pony, Stage, Bailout, Drysuit, Rebreather (other), Diluent (CCR), O₂ (CCR), or Other (see [Dive Detail — Gas Tab](Dive-Gas-Tab#tank-and-gas-blend) for how each format counts in RMV and SAC)
- **Manufacturer** and **Model** — optional
- **Gas mix** — optional oxygen (O₂) and helium (He) percentages
- **Match on Bluetooth import** — off by default; offered only with a gas mix (see [Filling new Bluetooth dives](#filling-new-bluetooth-dives))

Material and Format are chosen from fixed dropdown lists rather than typed in, and both can be left unset. Manufacturer and Model are free-text fields.

## Units
A template's volume and working pressure are *stored* in whichever units your global preferences were set to at the moment you created it (litres or cubic feet for volume; bar, psi, or Pa for pressure) — the unit labels shown on the New Template form reflect your preferences at that moment. Once created, a template's stored units are fixed: they are never re-stored in a different unit just because you later change your global unit preferences, and there's no per-template unit override. To create a template in different units, change your unit preferences first, then create the template.

That said, a template's stored values are always *displayed* converted to whatever is current: the Tank Templates list shows each template's summary converted to your current unit preferences (so it keeps reading correctly even after you change them), and copying a template into a dive (see below) converts its values into that specific dive's own units.

## Where to find Tank Templates
Tank Templates are managed from the **Equipment** tab. Tap the **…** (More) button in the Equipment toolbar and choose **Tank Templates** to view, add, edit, and delete them. While you have equipment but not yet both a tank template and a gear group, a **Save Time with Templates** tip at the top of the Equipment list also links to **Tank Templates** (see [Equipment & Gear List](Equipment-Gear-List#save-time-with-templates)). In a dive's **Edit Gas** sheet, a **Create Tank Template…** row opens the New Template form while you have no template.

## The Tank Templates list
The list is sorted by name. Each template shows:

- its name;
- its summary description (combined volume, working pressure, material, and format), or a placeholder when no details are set;
- when set, its gas mix and its manufacturer and model on one line (for example "Air · Aqualung / Calypso"), each alone when the other is missing. A gas mix whose percentages are outside the limits of Edit Gas (for example from an imported file) is shown in orange, and VoiceOver reads "Outside the limits of Edit Gas";
- when set, its diver and a **Bluetooth** tag for a template set to **Match on Bluetooth import**.

The list follows the diver filter: with a diver selected, it shows that diver's templates and those for every diver, with a line saying so ("Templates for Anna and for every diver."). When every template belongs to another diver, the screen says **No Tank Templates for** that diver; choose **All Divers** in the diver filter to see the others. With no template at all, the screen shows **No Tank Templates**.

## Creating a template
1. In the Equipment tab, tap **…** (More) and choose **Tank Templates**.
2. Tap the **+** button to open the New Template form.
3. Enter a **Name** (at least 2 characters).
4. Optionally enter a **Diver Name**. It starts with the diver selected in the diver filter (empty for All Divers); clear it for a template for every diver. As you type, the field suggests the divers in your logbook.
5. Enter the **Working Pressure** — this field is required and must be a number greater than zero; Save stays disabled until a valid pressure is entered. The field is marked with a red asterisk.
6. Optionally enter a **Volume**.
7. Optionally choose a **Material** and a **Format** from the dropdowns, or leave them unset by choosing the dash ("—") option.
8. Optionally add a **Manufacturer** and **Model**.
9. Optionally, in the **Gas Mix** card, turn on **Include gas mix** and pick a mix from the **Gas Type** menu or type the **Oxygen (O₂)** and **Helium (He)** percentages (with steppers). The same limits as in Edit Gas apply: whole numbers, O₂ from 1 to 100%, He from 0 to 99%, and the two together no more than 100%; Save is disabled while the mix breaks one. With a gas mix, you can also turn on **Match on Bluetooth import**.
10. Tap **Save**.

If required information is missing, an on-screen message explains what needs fixing:
- "Template name must be at least 2 characters"
- "Working pressure is required"
- "Working pressure must be a valid number"

The form's **i** button (in the toolbar, and beside **Match on Bluetooth import**) opens **Gas Mix & Bluetooth Import**, which explains what a template's gas mix does and how a template matches a downloaded tank. Its **Settings → Dive Profile** link opens the tolerances it uses.

When you create a template from a dive's **Edit Gas** sheet (**Create Tank Template…**), the **Diver** field starts with the dive's diver instead of the diver filter's.

## Editing a template
1. Open the Tank Templates list.
2. Tap a template to open the Edit form, which has the same cards as the New Template form.
3. Change any field, keeping in mind that Name and Working pressure remain required. If either is missing, a **Validation required** message explains what to fix ("The name must contain at least 2 characters" or "Working pressure is required").
4. Tap **Save**.

The Edit form shows the units the template already uses and confirms that they cannot be changed.

The Edit form shows the volume rounded to one decimal and the working pressure to a whole number. If you save without changing those fields, the stored values are kept exactly as they were. A gas mix imported from a file with percentages outside the limits is kept unchanged until you edit it, but Edit Gas does not copy it; the card says so.

## Deleting a template
1. In the Tank Templates list, swipe a template to the left to delete it. On Mac, swipe left on the row with two fingers on a trackpad.
2. Confirm when asked "Delete tank template?".

Deleting a template is permanent and cannot be undone. It does not affect dives you have already logged.

## The template's gas mix
A template's gas mix recognizes a tank; it never changes a tank's mix on its own:

- **Bluetooth import:** a new dive's tanks always keep the gas mix your dive computer reported.
- **Edit Gas:** a tank keeps its own mix unless you choose **Use** for it in Apply Tank Templates, or turn on **Also copy gas mix** under Copy from Tank Template. A tank you add with **Add Tanks** in Apply Tank Templates starts with the template's mix.

If you dive the same cylinder with different gases, create one template per gas (for example an aluminium 80 with EAN32 and another with EAN50), so each tank is matched to the template of the gas it was filled with.

## Where templates are used
Templates are applied from the [Gas tab](Dive-Gas-Tab)'s **Edit Gas** sheet, in two ways (see [The Edit Gas sheet](Dive-Gas-Tab#the-edit-gas-sheet)):

- **Copy from Tank Template** — for the tank being edited. Select a template in the **Template** menu, then tap **Copy Tank Information**. When the template's gas mix differs from the tank's, the **Also copy gas mix** switch copies it too.
- **Apply Tank Templates…** — for several tanks at once, and to add new tanks from templates. A template is already chosen for each tank whose gas mix matches exactly one template within the suggestion tolerances, without contradicting the tank's size, working pressure, material or format; only the templates for every diver and for the dive's diver are chosen this way. When the template's mix differs, each tank offers **Keep** its mix or **Use** the template's; a template chosen this way starts on Keep.

Both convert the template's working pressure and volume into the dive's own units without rounding them, and copy its material and format into the tank, replacing the tank's values, also those from the dive computer. A value the template leaves unset never clears the tank's, and a value the tank already has is left as stored. Manufacturer and model are not copied.

How **Also copy gas mix** and **Keep** / **Use** start for a template you pick is set in **Settings → Dive Profile → Use the template's gas mix**: **Off**, **On**, or **Last Used** (the default, which keeps the choice you made the last time and starts off). The same page sets the **O₂ tolerance** (±2 points by default) and **He tolerance** (±5 points by default) used to recognize a tank's mix; 0 matches only the same mix.

The template menus show each template's name only, so give your templates distinct names.

## Filling new Bluetooth dives
With **Match on Bluetooth import** on, a template fills the empty tank details of new dives downloaded from your dive computer over Bluetooth (see [Importing Dives — Bluetooth Sync](Importing-Dives-Bluetooth-Sync)):

- **Only new dives:** dives downloaded again (**Download All Dives**) are not changed. For dives already in your logbook, use **Edit Gas → Apply Tank Templates**.
- **How a template matches a tank:** its gas mix must be within the O₂ and He tolerances of **Settings → Dive Profile** of the tank's mix; it must not contradict a size, working pressure, material or format your dive computer reported; and it must be the only template that matches the tank. When several templates match, nothing is filled: give a size or a material to templates with the same mix to tell them apart. A template without a gas mix never matches.
- **The kind of dive:** a template's format must suit the kind of dive your dive computer reports. On a rebreather dive, a template set to Single tank, Twinset, Sidemount, Pony or Stage is not used; on an open-circuit dive, one set to Bailout, Diluent (CCR), O₂ (CCR) or Rebreather (other) is not used. Oxygen and diluent cylinders your dive computer marks keep their format. When your dive computer marks the oxygen or diluent cylinders, its other gases are bailouts: they take only a template set to Bailout, a template without a format, or one set to Drysuit or Other, so a bailout you breathed is never counted as a diluent or oxygen cylinder. A template of the wrong kind does not match at all. A dive in gauge or freediving mode, or without a dive mode, can use every format. Apply Tank Templates does not use this rule.
- **What is filled:** only the size, working pressure, material and format the tank is missing. The gas mix and every value your dive computer reported are kept; nothing is replaced.
- **Divers:** a template with a diver is used only for that diver's dives — the diver of the dive computer in your Equipment list. A template without a diver is used for every diver. Dives from a dive computer that has no diver in Equipment use only the templates for every diver.

The sync results show how many tanks were filled (for example "2 tanks filled from tank templates").

## Templates and divers
A template's **Diver** decides where it is used: Equipment's Tank Templates list shows it under that diver, and Apply Tank Templates' pre-chosen templates and the Bluetooth import use it only for that diver's dives. A template without a diver is used for every diver. Diver names are compared ignoring spaces before and after them.

## Backup and reset
Tank Templates are included in the Equipment tab's gear export and import, with their gas mix, diver and **Match on Bluetooth import** setting, so they travel with the rest of your equipment data (an imported template keeps Match on Bluetooth import only with a gas mix the editors can show; a gas mix that is not valid is left out), and in **Settings → Data Management → Backup database** (see [Backing Up & Restoring Your Data & iCloud Sync](Data-Backup-iCloud-Sync)). **Settings → Data Management → Erase all data** permanently removes all tank templates along with your other data — see [Resetting Preferences & Erasing Data](Reset-and-Erase-Data).

## Related pages
- [Equipment & Gear List](Equipment-Gear-List)
- [Dive Detail — Gas Tab](Dive-Gas-Tab)
- [Importing Dives — Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
