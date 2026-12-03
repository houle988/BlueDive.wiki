# Dive Detail — Conditions Tab

The **Conditions** tab (icon: cloud with sun) records the environmental conditions during a dive, grouped under the heading **Weather & Water Conditions**.

Every field is always shown. When a value has not been recorded, the field displays an em-dash (—) so you can see at a glance what information is still missing.

## Fields

The air conditions come first, then the water conditions. The fields appear on screen in this order:

- **Air Temp.** — the air temperature at the surface, shown in your preferred temperature unit
- **Weather** — one of: Sunny (Day), Clear (Night), Cloudy, Overcast, Fog, Drizzle, Rain, Snow, Storm, or Variable
- **Wind** — the wind strength, one of: Calm, Light, Moderate, Fresh, Strong, or Gale
- **Wind Direction** — the wind direction, one of the eight compass points: N, NE, E, SE, S, SW, W, or NW
- **Surface** — the state of the water surface, one of: Calm, Slightly choppy, Choppy, or Heavy swell
- **Surface Pressure** — the atmospheric pressure at the surface recorded by your dive computer or the imported file (see [Surface pressure](#surface-pressure) below)
- **Minimum Temperature** — the coldest temperature recorded during the dive, in your preferred unit
- **Maximum Temp.** — the warmest temperature recorded during the dive, in your preferred unit
- **Current** — the strength of the current, one of: None, Very weak, Weak, Moderate, Strong, or Very strong
- **Tide Height** — the tide height at the start of the dive, from your local tide table (see [Tide](#tide) below)
- **Tide State** — the tide at the start of the dive: Low, Rising, High, or Falling
- **Visibility** — how far you could see underwater

A divider separates each row.

**On Mac and on a wide iPad:** the card is laid out in two columns — six rows each: the air and sea surface (Air Temp., Weather, Wind, Wind Direction, Surface, Surface Pressure) on the left, and the water (Minimum Temperature, Maximum Temp., Current, Tide Height, Tide State, Visibility) on the right. See [BlueDive on Mac](BlueDive-on-Mac). On iPad, the same layout is used when the dive page is at least 900 points wide and the text size is below the accessibility sizes (see [Dive Detail — Overview Tab](Dive-Detail-Overview-Tab)); iPhone and narrower iPad windows keep one column.

## Temperatures

The three temperature fields are shown in your preferred unit (see [Units & Preferences](Units-and-Preferences)) while remaining stored in the unit they were originally recorded in.

The **Air Temp.** row reflects the surface air temperature rather than the water temperature.

## Surface pressure

**Surface Pressure** is the atmospheric pressure at the surface for this dive, as recorded by your dive computer or the file the dive was imported from. It is always shown in bar with three decimals (for example `1.013 bar`), whatever your pressure unit, and with your region's decimal separator. It shows an em-dash (—) when the dive has no recorded value. It is read-only: it does not appear in Edit Conditions.

The value comes from:

- a [Bluetooth sync](Importing-Dives-Bluetooth-Sync), for dive computers that record it (for example Shearwater, Suunto EON Steel, Heinrichs Weikamp OSTC, Mares iconHD, Divesoft and the Cressi Goa family). Downloading a dive again replaces the value only when the computer reports one;
- a UDDF, Subsurface or BlueDive XML file that contains it.

BlueDive never estimates it: dives entered by hand, dives from computers or files that record none, and dives imported with earlier versions have no value until they are downloaded again or re-imported from a file that has one. Only values between 0.4 and 1.2 bar are kept; anything else (such as the 0 some computers report) is ignored. When dives are merged, the earlier dive's value is kept, or the later one's if the earlier dive has none.

When a dive has a surface pressure, BlueDive uses it to calculate PPO₂ and the GF99 and Surface GF values on the profile chart. Otherwise those calculations use the pressure for the site's altitude (sea level when no altitude is set). The surface pressure is also printed in the Site Details section of the PDF logbook.

## Tide

**Tide Height** and **Tide State** record the tide at the start of the dive. You enter both by hand in Edit Conditions; no dive computer, file format or online service fills them.

- **Tide Height** is the height given by your local tide table, above that table's chart datum. You type it in the unit the dive was imported in (m or ft, like its depth), and it is kept exactly as typed. The card shows it in your depth unit with two decimals, as a tide table writes it (for example `2.10 m`, or `−0.30 m` below chart datum). Accepted values are −5 to +20 m (−15 to +65 ft); while the value is outside that range, a message shows the range and **Save** is disabled. On iPhone and iPad, a **+/−** button lets you type a negative height.
- **Tide State** is one of **Low**, **Rising**, **High** or **Falling**. Slack water belongs to the current: record it with the **Current** field (None or Very weak).

Tide values are for your logbook only, not for navigation. They are printed in the Site Details section of the PDF logbook, and BlueDive XML exports and imports them. UDDF has no tide element, so a UDDF export does not include them. When dives are merged, the earlier dive's tide is kept.

BlueDive doesn't fetch the tide online: the tide heights online weather services provide are a coarse model above mean sea level, which can't be compared with the heights of a tide table.

## Visibility

Visibility accepts either a number or a short description. When you enter a plain number, it is shown exactly as entered, followed by the symbol of your preferred depth unit (ft or m): entering `15` displays as `15 ft` or `15 m` depending on your preference. The number itself is not converted between feet and metres, so if you switch your depth unit later, a visibility entered as `15` meaning metres displays as `15 ft`. A decimal number typed with a comma (such as `7,5`) counts as text and gets no unit. Anything that is not purely a number, such as `Good` or `Murky`, is shown exactly as you typed it.

## Entering conditions

These fields can be entered manually, or populated automatically from recorded temperature data — whether that comes from a [Bluetooth sync](Importing-Dives-Bluetooth-Sync) or from a file import (such as a MacDive XML export) that carries temperature readings. The surface, current, tide, and visibility details are typically added by hand after the dive. A UDDF file's current is imported as the matching option (for example UDDF's mild current becomes **Weak**), and a UDDF export writes the dive's current.

To edit, select the Conditions tab and tap the pencil button. The **Edit Conditions** sheet has these sections:

- **Temperatures** — **Air Temp.**, **Min Temp.**, and **Max Temp.**, in the unit the dive was originally imported in (shown in the section title; it cannot be changed). A temperature you don't touch keeps its stored value exactly when you save.
- **Weather & Sea** — menus for **Weather**, **Wind**, **Wind Direction**, **Surface**, and **Current**. Choose **—** to clear a value.
- **Tide** — **Tide Height** (in the dive's original distance unit, shown in its field; it cannot be changed) and **Tide State**. See [Tide](#tide).
- **Visibility** — a text field with suggestions drawn from your other dives.

### Fetching the weather online

If you have turned on **Fetch weather online** in **Settings → Online Services**, the Edit Conditions sheet starts with a **Fetch weather online** section:

- **Fetch Weather** — looks up the weather from Open-Meteo for the dive site at the time the dive started, using the dive's entry GPS coordinates (or its exit coordinates when there is no entry point). It fills **Weather**, **Air Temp.**, **Wind**, and **Wind Direction**. The button is disabled until the dive has GPS coordinates — add them on the [Site Details](Dive-Site-Details-Tab) tab.
- **Replace existing weather** — when on, every field Open-Meteo returns a value for is replaced; when off, only empty fields are filled. Fields Open-Meteo has no value for are never cleared. How the switch starts each time the sheet opens is set in **Settings → Online Services → Replace existing weather**: **Off**, **On**, or **Last Used** (the default), which starts it the way you last left it — off until you have changed it once.

When Open-Meteo's free request limit has been reached, the sheet says so ("Open-Meteo's request limit was reached. Try again later."). The fetched values only fill the sheet's fields: review them, then tap **Save** to keep them, or **Cancel** to discard them. See [Online Weather](Online-Weather) for what is sent, how to update the weather for all your dives at once, and the offer to fetch the weather after a Bluetooth download.

## Related pages

- [Dive Detail — Site Details Tab](Dive-Site-Details-Tab)
- [Dive Detail — Gas Tab](Dive-Gas-Tab)
- [Online Weather](Online-Weather)
