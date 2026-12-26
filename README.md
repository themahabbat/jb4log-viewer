# JB4 log viewer

Browser-based viewer for JB4 datalogs. Open a CSV to split it into runs, graph boost, AFR, timing and fuel pressure, and overlay pulls by time or RPM. No install, no build step.

Open `index.html` in a browser and drop in a log.

## Features

- Splits a log into runs and finds the pull in each one
- Run table: peak boost, typical AFR, largest timing correction, intake temperature, speed range and an adjustable speed split (such as 60–80 mph)
- Graphs with a shared cursor and drag-to-zoom: boost against target, RPM, pedal, throttle, wastegate duty, AFR, timing, fuel pressure and more
- Overlay up to 6 runs, by time or by RPM
- Flags boost over target or over the BoostSafety setting, gaps in the data, and channels that stopped updating
- Raw values table and the JB4 settings stored in the log
- Works on phones, with light and dark themes

## Privacy

Logs are read in your browser and are not uploaded. The last log you opened is kept in that browser's local storage.

## Notes

- Plain HTML, CSS and JavaScript, with no libraries. Fonts load from Google Fonts when online.
- Timestamps are detected as tenths of a second or seconds. You can override this in the app.
- Built and tested with one JB4 log (firmware 358, iOS app v1.5.9). Other versions may name channels differently.
- For viewing only, not tuning advice. Not affiliated with Burger Motorsports.

## License

MIT. See [LICENSE](LICENSE).
