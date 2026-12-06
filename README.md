# Planetary Rosettes

[简体中文](README.zh-CN.md)

![Seven planet views and the combined orbit map](docs/screenshots/overview.png)

Planetary Rosettes is a browser-based orbit animation. As Earth and another planet orbit the Sun, a series of lines between them builds up into a rosette. The overview arranges the selected planet views around a combined map with a common astronomical-unit (AU) scale.

## Getting started

Download or clone this repository and open [`planetary-rosettes.html`](planetary-rosettes.html) directly in your browser.

- Use the language selector in the bottom settings bar, before the planet filter, to switch between English and Chinese. The selected language applies to the interface, canvas, and exports, and is remembered by the browser.
- Each planet view runs through one cycle, with Earth taking the same time per orbit in every view. The central map shows the full orbits and keeps the planets visible when playback ends.
- The overview and combined detail share the bottom-left planet filter. It switches between all seven planets and Mercury, Venus, Mars, Jupiter, and Saturn, including in PNG and video exports.
- The overview speed selector ranges from 0.25× to 4× and applies to both playback and recording.
- Click an outer disc to watch its rosette form. Click the canvas or press `Space` to pause or resume, and press `Esc` to return to the overview. The bottom controls adjust playback speed and whether planets stay visible at the end.
- Click the central combined map to see the selected planets follow elliptical orbits on a shared timeline starting at J2000. Each planet's trail stops at the end of its drawing interval while its position continues to follow the shared clock. This view supports pausing, replay, speed controls, and exports.
- Use **按日期查看** in the combined detail to view a snapshot at a date and time in Beijing time (UTC+8). A blank time uses midnight. Optional longitude and latitude provide approximate local azimuths and geometric altitudes. Export the snapshot as PNG or use **返回动画** to return to the animation.

## Orbit data and model

The semi-major axes and elliptical-orbit coefficients come from NASA Jet Propulsion Laboratory's Solar System Dynamics site. The page embeds these values and calculates the orbits in the browser. [JPL · Approximate Positions of the Planets](https://ssd.jpl.nasa.gov/planets/approx_pos.html)

- **Circular rosettes (overview and individual detail).** The planets' fixed radii use the J2000 semi-major axes from **Table 1**, and Earth's radius is set to **1 AU**. The animation adjusts the periods so both bodies complete a whole number of revolutions and the rosette closes.
- **Elliptical orbits (combined detail).** The simulation uses the J2000 Keplerian elements and rates per Julian century from **Table 2a**, with the mean-longitude rates for Venus and Mars taken from **Table 1**. It applies the **Table 2b** mean-anomaly corrections to Jupiter, Saturn, Uranus, and Neptune. The browser solves Kepler's equation numerically and projects the approximate heliocentric positions onto the J2000 ecliptic plane. The Earth marker follows the Earth–Moon barycenter. The simulation starts at J2000.

## Export

- **PNG.** Save a 3200 × 3200 image. An overview export shows the completed trails for the selected planets. A detail export saves the current frame.
- **Video.** Click the MP4 button to record the current view from the start at its selected speed. Click it again to finish early. Overview and combined-detail videos are 1440 × 1440. Individual-detail videos are 2400 × 2400. The fixed-frame-rate MP4 encoder uses 30 fps. The browser can fall back to WebM when MP4 recording is unavailable.

## Screenshots

**Jupiter detail in motion**

![Lines between Earth and Jupiter midway through the animation](docs/screenshots/jupiter-detail.png)

**Combined elliptical view with the five classical planets**

![Elliptical orbits of Earth, Mercury, Venus, Mars, Jupiter, and Saturn projected onto the ecliptic plane](docs/screenshots/elliptical-detail.png)

## License

[Apache License 2.0](LICENSE)
