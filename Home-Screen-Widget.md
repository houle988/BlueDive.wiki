# Home Screen Widget

BlueDive includes five widgets, so you can start a new dive or check your stats without opening the app. On iPhone and iPad, add them to your Home Screen from the widget gallery like any other widget. On a Mac, add them to your desktop or to Notification Centre from the macOS widget gallery (for example, Control-click the desktop and choose **Edit Widgets**).

## Small widgets

- **Manual Dive** — "Quickly log a new dive by hand." Tapping it opens BlueDive straight to the [manual add-dive](Adding-a-Dive-Manually) flow.
- **Bluetooth Dive** — "Import a dive from your dive computer via Bluetooth." Tapping it opens the [Bluetooth sync](Importing-Dives-Bluetooth-Sync) screen.
- **Dive Count** — "See your total number of logged dives at a glance." Shows your running total number of logged dives. You can configure it to show the count for a specific diver or for **All Divers** combined. When a single diver is selected, their name appears below the number; the combined view is labelled "Total Dives."
- **Days Since Last Dive** — "See how many days have passed since your last dive." Shows a large count of the days since your most recent dive, labelled "Days Since Last Dive". Days are counted as calendar days from the day of that dive as your dive computer recorded it, so it shows 0 on a dive day and a dash ("—") when there are no dives. It can be configured for a specific diver (whose name appears below the label) or for **All Divers** combined, the default. It always shows the same number as the **Days Since** statistic of the Diver Stats widget.

## Medium widget

- **Diver Stats** — "See your key diver stats at a glance." A summary panel of your key statistics, similar to the [Statistics Dashboard](Statistics-Dashboard). Like the Dive Count widget, it can be configured for a specific diver or for **All Divers** combined.

  The Diver Stats widget shows five statistics:
  - **Total Dives** — the number of logged dives.
  - **Total Time** — the total time spent underwater, shown in hours and minutes.
  - **Longest** — the duration of your single longest dive.
  - **Deepest** — your maximum recorded depth.
  - **Days Since** — the number of days since your most recent dive, counted from that dive's date as your dive computer recorded it.

  When there are no dives yet for the selected diver, each statistic shows a dash ("—") until data is available.

## Configuring a widget

Some widgets let you choose which diver they display:

1. Touch and hold the widget on your Home Screen (on a Mac, Control-click the widget).
2. Choose **Edit Widget** (on a Mac, the edit command named after the widget).
3. Choose the **Diver** option and pick a specific diver, or choose **All Divers** to see combined totals.

The Dive Count, Days Since Last Dive and Diver Stats widgets support this. If the chosen diver is no longer in your logbook (for example after erasing all data), the Days Since Last Dive and Diver Stats widgets show **All Divers** instead, and the Dive Count widget shows 0 under that diver's name. The Manual Dive and Bluetooth Dive widgets have no options, since they simply open the app.

## Units, appearance, and language

The widgets follow your app settings automatically:

- **Depth unit** — The Diver Stats widget shows the "Deepest" statistic in metres or feet to match the depth unit you have selected in the app. Metres are shown with one decimal place, feet as a whole number, followed by the unit symbol ("m" or "ft", or its translation, such as "pi" in French).
- **Appearance** — Widgets follow the light or dark appearance you have chosen in the app. If your appearance is set to follow the system, the widgets follow the system setting as well.
- **Language** — Widget labels and unit symbols appear in the language you have chosen in the app, or in the system language when set to follow the system.
- **Number format** — Numbers on the Dive Count, Days Since Last Dive and Diver Stats widgets (dive count, total time, longest dive, deepest dive and days since your last dive) use the decimal and thousands separators of your device's region, as in the app, whatever language you have chosen in BlueDive.

## Keeping in sync

The widgets read from a shared store rather than the app's private database directly, so they can display data without launching the app. That shared store is only written while BlueDive itself is running (each time it opens, and whenever your dive data changes) — so a dive added on another device reaches this device's widgets the next time BlueDive runs here, not purely in the background. The **Dive Count**, **Days Since Last Dive** and **Diver Stats** widgets re-render themselves at local midnight so their day-based numbers (like the days since your last dive) stay current even if you don't open the app that day — but that re-render still only reflects whatever was last written to the shared store, it doesn't fetch anything new on its own. The **Manual Dive** and **Bluetooth Dive** widgets are static launchers with no data to refresh, so they never update on a schedule at all.

## Related pages

- [Adding a Dive Manually](Adding-a-Dive-Manually)
- [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
- [Statistics Dashboard](Statistics-Dashboard)
- [BlueDive on Mac](BlueDive-on-Mac)
