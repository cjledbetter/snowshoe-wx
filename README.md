# Snowshoe Ridge Weather & Snowmaking (`snowshoe-wx`)

Hyper-local elevation-pinned weather, **hourly wet-bulb snowmaking windows (`≤28°F WB` / `≤24°F Prime`)**, multi-model snowfall ensemble (`NOAA HRRR/GFS + European ECMWF`), and live **KXI74 (`162.525 MHz` / `Zone WVZ523`)** NOAA Weather Radio telemetry for Snowshoe Mountain Resort, WV.

- **Live Direct-Booking Integrated Forecast:** [`https://snowshoeresortrentals.us/weather`](https://snowshoeresortrentals.us/weather)
- **GitHub Pages Standalone Dashboard (Weather + Snow & Snowmaking Tabs):** [`https://cjledbetter.github.io/snowshoe-wx/`](https://cjledbetter.github.io/snowshoe-wx/) ([`#snow` direct tab link](https://cjledbetter.github.io/snowshoe-wx/#snow))

## Terminal App Shortcuts (Omarchy / Linux / macOS)

```bash
chmod +x snowshoe-wx
ln -sf "$(pwd)/snowshoe-wx" ~/.local/bin/snowshoe-wx
ln -sf "$(pwd)/snowshoe-wx" ~/.local/bin/wx
```

| Shortcut / Command | View |
| :--- | :--- |
| `wx` (`snowshoe-wx`) | At-a-glance 4,848' Summit vs. 3,348' Base + 10-day 24h snowgun bars + 7-day forecast |
| `wxs` (`snowshoe-wx -s`) | 10-day 24-hour snowgun timeline + 72-hour ASCII wet-bulb curve (`≤28°F` threshold) |
| `wx14` (`snowshoe-wx -e`) | Full 14-day NOAA GFS + Euro ECMWF snowfall & wet-bulb table |
| `wxr` (`snowshoe-wx -r`) | Live `KXI74 (162.525 MHz)` Zone `WVZ523` broadcast & official NWS 2.5km narrative |
| `wxi` (`snowshoe-wx -i`) | Interactive live TUI (`1/2/3` switch Summit/Ridgewood/Base, `s/e/r/a` views, `w` web, `q` quit) |
| `wxweb` | Opens `https://snowshoeresortrentals.us/weather` in your default browser |
| `SUPER + ALT + W` | Omarchy Hyprland global shortcut launching the interactive Snowshoe Weather TUI |
