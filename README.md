# quilmahue-360

Interactive 360° aerial panoramas of the Quilmahue mire (Pehuenco, Lonquimay, Araucanía, Chile).
Supplementary material to Carrasco-Ilabaca et al., *Frontiers in Forests and Global Change* (manuscript 2048628).

**Viewer:** https://PelayoFlex.github.io/quilmahue-360/

**DOI:** [10.5281/zenodo.25216676](https://doi.org/10.5281/zenodo.25216676)

## Content
| Scene | Source photos | Position (WGS84) | Height | Distance to coring site |
|---|---|---|---|---|
| P1 | DJI Mini 2, series 100_0178 (26 photos) | 38.55723°S, 71.00614°W | ~169 m above take-off | ~355 m (SE) |
| P2 | DJI Mini 2, series 100_0183 (26 photos) | 38.55442°S, 71.00859°W | ~20 m above the mire | ~31 m (N) |

- Photos taken 19 December 2023 from a fixed point per scene (rotating gimbal; no photogrammetric survey).
- Stitched with Hugin 2023.0 (cpfind, autooptimiser, nona) and verdandi. Mean control-point error: 0.74 px (P1), 3.6 px (P2, parallax close to the ground).
- Sky above ~35° elevation was not photographed; it is filled with a uniform tone and the viewer limits upward view (maxPitch 36°).
- North from the drone gimbal yaw (WMM2020 declination +4.0° E); estimated uncertainty ±5°. Coring site located from field observation and cross-checked between P1 and P2.
- Panoramas document the site on a single date; they do not show change through time.

## Structure
- `index.html`: viewer configuration (scenes, hotspots, compass).
- `panos/q0178`, `panos/q0183`: multiresolution cube tiles (Pannellum `generate.py`, 512 px tiles).
- `lib/`: Pannellum 2.5.7 (MIT licence, see `lib/PANNELLUM_LICENSE`).

## Licence
Images and text: CC BY 4.0 (see `LICENSE`). Pannellum: MIT.

## How to cite
See `CITATION.cff` (Zenodo DOI to be added after the first release).
