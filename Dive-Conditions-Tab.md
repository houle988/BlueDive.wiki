# Dive Detail — Conditions Tab

The **Conditions** tab (icon: cloud with sun) records the environmental conditions during a dive, grouped under the heading **Weather & Water Conditions**.

Every field is always shown. When a value has not been recorded, the field displays an em-dash (—) so you can see at a glance what information is still missing.

## Fields

The air conditions come first, then the water conditions. The fields appear on screen in this order:

- **Air Temp.** — the air temperature at the surface, shown in your preferred temperature unit
- **Weather** — one of: Sunny (Day), Clear (Night), Cloudy, Overcast, Fog, Drizzle, Rain, Snow, Storm, or Variable
- **Wind** — the wind strength, one of: Calm, Light, Moderate, Fresh, Strong, or Gale
- **Wind Direction** — the wind direction, one of the eight compass points: N, NE, E, SE, S, SW, W, or NW
- **Minimum Temperature** — the coldest temperature recorded during the dive, in your preferred unit
- **Maximum Temp.** — the warmest temperature recorded during the dive, in your preferred unit
- **Surface** — the state of the water surface, one of: Calm, Slightly choppy, Choppy, or Heavy swell
- **Current** — the strength of the current, one of: None, Weak, Moderate, Strong, or Very strong
- **Visibility** — how far you could see underwater

A divider separates each row.

**On Mac:** in a wide window, the card is laid out in two columns — the air conditions (Air Temp., Weather, Wind, Wind Direction) on the left and the water conditions on the right. See [BlueDive on Mac](BlueDive-on-Mac).

## Temperatures

The three temperature fields are shown in your preferred unit (see [Units & Preferences](Units-and-Preferences)) while remaining stored in the unit they were originally recorded in.

The **Air Temp.** row reflects the surface air temperature rather than the water temperature.

## Visibility

Visibility accepts either a number or a short description. When you enter a plain number, it is shown exactly as entered, followed by the symbol of your preferred depth unit (ft or m): entering `15` displays as `15 ft` or `15 m` depending on your preference. The number itself is not converted between feet and metres, so if you switch your depth unit later, a visibility entered as `15` meaning metres displays as `15 ft`. A decimal number typed with a comma (such as `7,5`) counts as text and gets no unit. Anything that is not purely a number, such as `Good` or `Murky`, is shown exactly as you typed it.

## Entering conditions

These fields can be entered manually, or populated automatically from recorded temperature data — whether that comes from a [Bluetooth sync](Importing-Dives-Bluetooth-Sync) or from a file import (such as a MacDive XML export) that carries temperature readings. The surface, current, and visibility details are typically added by hand after the dive.

To edit, select the Conditions tab and tap the pencil button. The **Edit Conditions** sheet has these sections:

- **Temperatures** — **Air Temp.**, **Min Temp.**, and **Max Temp.**, in the unit the dive was originally imported in (shown in the section title; it cannot be changed). A temperature you don't touch keeps its stored value exactly when you save.
- **Weather & Sea** — menus for **Weather**, **Wind**, **Wind Direction**, **Surface**, and **Current**. Choose **—** to clear a value.
- **Visibility** — a text field with suggestions drawn from your other dives.

### Fetching the weather online

If you have turned on **Fetch weather online** in **Settings → Online Services**, the Edit Conditions sheet starts with a **Fetch weather online** section:

- **Fetch Weather** — looks up the weather from Open-Meteo for the dive site at the time the dive started, using the dive's entry GPS coordinates (or its exit coordinates when there is no entry point). It fills **Weather**, **Air Temp.**, **Wind**, and **Wind Direction**. The button is disabled until the dive has GPS coordinates — add them on the [Site Details](Dive-Site-Details-Tab) tab.
- **Replace existing weather** (on by default) — when on, every field Open-Meteo returns a value for is replaced; when off, only empty fields are filled. Fields Open-Meteo has no value for are never cleared.

The fetched values only fill the sheet's fields: review them, then tap **Save** to keep them, or **Cancel** to discard them. See [Online Weather](Online-Weather) for what is sent, how to update the weather for all your dives at once, and the offer to fetch the weather after a Bluetooth download.

## Related pages

- [Dive Detail — Site Details Tab](Dive-Site-Details-Tab)
- [Dive Detail — Gas Tab](Dive-Gas-Tab)
- [Online Weather](Online-Weather)
