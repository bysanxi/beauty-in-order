# Planetary Rosettes

[简体中文](README.zh-CN.md)

![Seven planet views and the combined orbit map](docs/screenshots/overview.png)

Planetary Rosettes is a browser-based orbit animation. As Earth and another planet orbit the Sun, a series of lines between them builds up into a rosette. The overview arranges seven planet views around a combined map that uses a common astronomical-unit scale.

## Getting started

Download or clone this repository and open [`planetary-rosettes.html`](planetary-rosettes.html) directly in your browser.

- Each planet view runs through one cycle, with Earth taking the same time per orbit in every view. Use the bottom-left zoom selector to inspect the combined map. Select **1×** to fit the outer orbits on screen.
- Click an outer disc to watch its rosette form. Click the canvas or press `Space` to pause or resume, and press `Esc` to return to the overview. The bottom controls adjust playback speed and whether planets stay visible at the end.
- The PNG button saves a 3200 × 3200 image. The MP4 button records the overview at its current zoom or the open planet detail. Click it again to finish early. Browsers that only support WebM recording save a WebM file.

Orbit radii use [NASA JPL’s planetary semi-major axes](https://ssd.jpl.nasa.gov/planets/approx_pos.html), with Earth set to 1 AU. The animation uses circular orbits and adjusts the periods so that each rosette closes after a whole number of revolutions.

## Screenshots

**Jupiter detail in motion**

![Lines between Earth and Jupiter midway through the animation](docs/screenshots/jupiter-detail.png)

## License

[Apache License 2.0](LICENSE)
