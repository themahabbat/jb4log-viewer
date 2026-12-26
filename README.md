# JB4 log viewer

Browser-based viewer for JB4 datalogs. Open a CSV to split it into runs, graph boost, AFR, timing and fuel pressure, and overlay pulls by time or RPM. No install, no build step.

Open `index.html` in a browser and drop in a log.

## Features

- Splits a log into runs and finds the pull in each one
- Run table: peak boost, typical AFR, timing corrections (or typical timing), intake temperature, speed range and an adjustable speed split (such as 60–80 mph)
- Graphs with a shared cursor and drag-to-zoom: boost against target, RPM, pedal, throttle, wastegate duty, AFR, timing, fuel pressure and more
- Overlay up to 6 runs, by time or by RPM
- One-graph view with every channel laid over the others, for the runs you tick or the whole log, with each line switched on or off
- Flags boost over target or over the BoostSafety setting, gaps in the data, and channels that stopped updating
- Switch between psi and bar, °F and °C, and mph and km/h
- Works with logs from the JB4 Pro and from earlier JB4s (tested on N54 and S58 logs from 2015 to 2025)
- A box beside the mouse shows every visible value at that moment
- Raw values table and the JB4 settings stored in the log
- Works on phones, with light and dark themes

## Privacy

Logs are read in your browser and are not uploaded. There are no accounts, ads, analytics or tracking cookies. The last log you opened and your display settings are kept in that browser's local storage, and the page has a button to clear them. The public site is hosted on GitHub Pages, and GitHub logs visitors' IP addresses for security.

## Disclaimer

For viewing logs only. This is not tuning, mechanical or safety advice. Figures and warnings are worked out automatically and can be wrong or incomplete, so check the original log and ask a qualified tuner before changing anything. Provided as is, with no warranty. Independent project, not affiliated with or endorsed by Burger Motorsports.

## Notes

- Plain HTML, CSS and JavaScript in one file. No libraries, no web fonts, nothing loaded from other sites.
- Timestamps are detected as tenths of a second or seconds. You can override this in the app.
- Built and tested with one JB4 log (firmware 358, iOS app v1.5.9). Other versions may name channels differently.

## License

MIT. See [LICENSE](LICENSE).
