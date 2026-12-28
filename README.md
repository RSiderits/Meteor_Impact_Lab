# Meteor Impact Lab

**Interactive 3D impact morphology and inverse modeling for West Clearwater Lake (Wiyâshâkimî Lake), Québec, Canada.**

Meteor Impact Lab is a single-file, browser-based research and educational workbench for exploring how asteroid impact geometry, geological modification and flooding can generate a complex crater with an internal island ring. The specific research target is the West Clearwater impact structure (approximately 36 km apparent diameter): can a hypothesized impact angle and azimuth reproduce its present island and shoreline morphology, and are those parameters distinguishable from a vertical impact or an erosion-only explanation?

> **Important:** This is a phenomenological terrain model, not a validated shock-physics hydrocode, numerical fluid dynamics solver, digital elevation model, bathymetric survey or reconstruction of the true impact trajectory. Similarity scores measure agreement with an illustrative land/water classification; they are not probabilities.

## Get started

- Download [index.html](index.html) using the GitHub file's **Download raw file** control. Open the saved file in Chrome or Edge; no installation, server, build process, plugins or external libraries are required.
- For static hosting, serve the same file as `index.html` (for example, GitHub Pages from the root of the main branch).
- All simulations, mask processing, fitting and exports occur locally in the browser. A WebGL-capable desktop browser is recommended for the highest-resolution terrain. A Canvas fallback is available. The fitting worker requires browser support for local Blob workers.
- The public version ships with a two-color segmented shoreline reference rather than republishing satellite imagery. To compare an authorized image, select **Load local reference image**; the image is normalized to 788 × 554 and stays on the device. Adjust registration and threshold as needed. **Restore default mask** returns to the bundled mask.

## Experiment 1 — forward modeling

1. Select a hypothesis: **Westward impact**, **Vertical control**, **Erosion only** or **Original model**.
2. Set **Impact angle** above horizontal (5–90°) and **Travel bearing** (0–359°, clockwise from geographic north). A 270° bearing means travel toward the west, from the east; 90° descent is vertical.
3. Adjust diameter, velocity and density of the spherical impactor. Toggle the 36 km diameter lock to hold the apparent structure fixed while comparing morphology.
4. Adjust ring radius, annular relief, central uplift, erosion, directional erosion and water level.
5. Click **Play sequence** or scrub the timeline: approach/contact, excavation, rebound, annular collapse, erosion, flooding.
6. Orbit/zoom the 3D terrain; change the section bearing by clicking the synthetic plan view. Select Standard, High, Ultra or Extreme display resolution.
7. Save the current plan as an annotated PNG, or export a closed bedrock terrain STL (no water geometry).

The default westward hypothesis is a 35° descent traveling toward bearing 270°. It is a starting assumption, not an inferred historical trajectory.

| Display setting | Grid cells | Triangular facets |
|---|---:|---:|
| Standard | 128 × 128 | 32,768 |
| High | 240 × 240 | 115,200 |
| Ultra | 384 × 384 | 294,912 |
| Extreme | 512 × 512 | 524,288 |

The selected resolution is used when supported by the GPU. Animation uses lower resolution; the Canvas fallback and browsers without 32-bit WebGL indices use reduced resolution.

## Experiment 2 — inverse morphology / automatic best fit

1. Click **Automatic best fit** in the sidebar. Confirm the reference mask and adjust center, horizontal/vertical scale, land/water threshold and inner-island focus radius if needed.
2. Choose the descent interval and clockwise travel-bearing interval. The default 45–89° × 0–359° exhaustively evaluates 16,200 unique geometries plus one optional vertical control (90° has no meaningful horizontal bearing).
3. Select **Coarse 5° + local 1° refinement** for a quick search, or **Exhaustive 1° search** for complete enumeration. Use the 64, 80 or 96 square scoring grid.
4. Run the search. The geology and registration are frozen at launch; only angle and travel bearing vary. The search runs in a worker and can be stopped.
5. Inspect the ranked table, clickable angle–bearing similarity heatmap, reference/synthetic masks and agreement map. Orange = reference-only land; magenta = model-only land; green = shared land; blue = shared water. The dashed circle denotes the inner-island scoring region.
6. The best candidate loads automatically after a completed search. Click another ranked result or colored heatmap cell and **Load selected into 3D** to examine it.
7. Export all evaluated scenarios to CSV, or save the top ten annotated PNGs as a ZIP.

### Scoring function

| Component | Weight |
|---|---:|
| Island-mask spatial overlap (Dice) | 35% |
| Symmetric shoreline proximity (chamfer-based distance) | 25% |
| Connected-island elongation / orientation similarity | 20% |
| Angular and radial distribution of island area | 15% |
| Outer-basin water-mask Dice | 5% |

The score is a weighted 0–100% measure. It is not a likelihood, confidence interval, or evidence of a unique physical impact trajectory. The reference registration, segmentation, fixed nuisance parameters, scoring resolution and empirically selected weights can alter the ranking.

### Illustrative preliminary run

An accelerated run against the originally supplied reference using the default geology, 80 × 80 mask grid, 45–89° descent, all compass bearings and a vertical control evaluated 1,329 scenarios. The best sampled scenario was 86° descent and 107° travel bearing (ESE), with 69.52% weighted morphology similarity. The vertical control achieved 68.91%; the difference of 0.61 percentage points does not establish a direction. These are computational trial results, not geological findings or exhaustive-search results. Re-run with the bundled mask and identical parameters to explore reproducibility.

## Physics and geology

The model calculates spherical projectile mass and kinetic energy from user-selected input parameters, uses an illustrative relative crater-size scaling law, and interpolates analytic surfaces for crater excavation, rebound, annular collapse, erosion and flooding. Directional warping and asymmetric relief are deliberately adjustable geometric hypotheses. Full equations, assumptions and limitations are described in [MODEL.md](MODEL.md).

The West Clearwater structure has an apparent diameter of approximately 36 km and a reported age of about 286 Ma. Its island ring exposes impact-modified rocks, including impactites; erosion and glaciation have reshaped the present surface. The current shoreline cannot be treated as an intact original crater rim.

## Outputs

- PNG: 1440 × 1204 annotated plan view with descent angle, compass bearing, current stage, model diameter, scale and directional arrow.
- STL: synthetic watertight terrain solid, 51,072 facets, selectable 100/150/200 mm width, 3 mm base and selected vertical exaggeration. No actual topographic or bathymetric elevations are implied.
- CSV: evaluated scenarios, individual similarity-score components, rankings and frozen model / registration parameters.
- ZIP: annotated images of the ten top-scoring evaluated scenarios.

Example PNG filename: `Clearwater_Plan_Descent_35deg_Travel_270deg_W_Stage100pct.png`.

## Repository layout

- `index.html` — self-contained application, including public shoreline mask.
- `README.md` — project overview, operating instructions and reproducibility notes.
- `MODEL.md` — mathematical model, fitting methodology, limitations and scientific references.

## Development and verification

The program is plain HTML, CSS, JavaScript, Canvas and WebGL, with no external runtime dependencies. A numerical final-stage elevation implementation used by the fitting worker has been checked against the interactive surface at sampled coordinates, and the extreme terrain mesh and STL geometry have been programmatically checked. The initial fitting workflow and sample PNG generation were exercised programmatically; browser/GPU performance may vary. Scientific validation against independent topography, bathymetry and geological constraints has not been performed.

Research directions include parameter sensitivity, joint optimization of erosion and water level, independent elevation/bathymetric constraints, held-out morphology features, and comparison with published impact-simulation results.

## Reference imagery and use

The default land/water mask is a binary classification of the supplied Clearwater reference geometry: it contains no satellite texture, original map labels or aerial photography. Use locally supplied imagery only when authorized to do so. No explicit software license is included; public visibility by itself does not grant an open-source license. Contact the repository owner regarding reuse.
