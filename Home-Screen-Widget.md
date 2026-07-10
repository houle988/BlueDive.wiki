# Home Screen Widget

BlueDive includes four home-screen widgets, so you can start a new dive or check your stats without opening the app. Add them from your device's widget gallery like any other widget.

## Small widgets

- **Manual Dive** — "Quickly log a new dive by hand." Tapping it opens BlueDive straight to the [manual add-dive](Adding-a-Dive-Manually) flow.
- **Bluetooth Dive** — "Import a dive from your dive computer via Bluetooth." Tapping it opens the [Bluetooth sync](Importing-Dives-Bluetooth-Sync) screen.
- **Dive Count** — "See your total number of logged dives at a glance." Shows your running total number of logged dives. You can configure it to show the count for a specific diver or for **All Divers** combined. When a single diver is selected, their name appears below the number; the combined view is labelled "Total Dives."

## Medium widget

- **Diver Stats** — "See your key diver stats at a glance." A summary panel of your key statistics, similar to the [Statistics Dashboard](Statistics-Dashboard). Like the Dive Count widget, it can be configured for a specific diver or for **All Divers** combined.

  The Diver Stats widget shows five statistics:
  - **Total Dives** — the number of logged dives.
  - **Total Time** — the total time spent underwater, shown in hours and minutes.
  - **Longest** — the duration of your single longest dive.
  - **Deepest** — your maximum recorded depth.
  - **Days Since** — the number of days since your most recent dive.

  When there are no dives yet for the selected diver, each statistic shows a dash ("—") until data is available.

## Configuring a widget

Some widgets let you choose which diver they display:

1. Touch and hold the widget on your home screen.
2. Choose **Edit Widget**.
3. Tap the **Diver** option and pick a specific diver, or choose **All Divers** to see combined totals.

The Dive Count and Diver Stats widgets both support this. The Manual Dive and Bluetooth Dive widgets have no options, since they simply open the app.

## Units, appearance, and language

The widgets follow your app settings automatically:

- **Depth unit** — The Diver Stats widget shows the "Deepest" statistic in metres or feet to match the depth unit you have selected in the app. Metres are shown with one decimal place, feet as a whole number.
- **Appearance** — Widgets follow the light or dark appearance you have chosen in the app. If your appearance is set to follow the system, the widgets follow the system setting as well.
- **Language** — Widget labels and numbers appear in the language you have chosen in the app, or in the system language when set to follow the system.

## Keeping in sync

The widgets read from a shared store rather than the app's private database, so their numbers stay in sync with the app even when the app itself isn't running. Statistics refresh in the background and update at least once a day, so a newly added dive appears on your widgets shortly after you log it.

## Related pages

- [Adding a Dive Manually](Adding-a-Dive-Manually)
- [Importing Dives via Bluetooth Sync](Importing-Dives-Bluetooth-Sync)
- [Statistics Dashboard](Statistics-Dashboard)
