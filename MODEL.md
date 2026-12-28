# Modeling methods and scientific interpretation

## Target and scientific question

West Clearwater Lake (Wiyâshâkimî Lake), Québec, is a recognized terrestrial complex impact structure. The project uses the approximately circular basin and the exposed internal island ring as a morphology target. The specific question is whether an adjustable directional deformation can improve agreement with the current land/water geometry compared with a vertical-impact or erosion-only model. It does not attempt to determine the original impactor uniquely.

Published constraints used for context include a 36 km apparent diameter, reported age approximately 286.2 ± 2.6 Ma, and an island ring approximately 6–10 km from the center. Impact melt, breccia and crystalline basement rocks are associated with the structure. Glacial and erosional modification can dominate present surface morphology. The original rim and ejecta have been eroded; the island ring must not be interpreted automatically as an intact peak ring.

## Calculated physics

For a sphere of diameter d (meters), density ρ (kg/m³), speed v (m/s):

- Mass: m = πρd³/6.
- Kinetic energy: E = ½mv².

With d = 2 km, ρ = 3,000 kg/m³ and v = 20 km/s, mass is approximately 1.2566 × 10¹³ kg and kinetic energy is approximately 2.5133 × 10²¹ J.

The program's deliberately illustrative size relation is:

    D = 36 (E/E₀)^0.28 [sin(θ)/sin(60°)]^0.30 km
    E₀ = 2.5132741228718345 × 10²¹ J

Here θ is descent angle above horizontal, not zenith angle. This relation is an anchored scenario-scaling heuristic, not a calibrated crater-scaling equation. If the diameter lock is enabled, D = 36 km independently of the other inputs. A fixed crystalline target is assumed; no material equation of state is solved.

## Geometric forward model

Coordinates x and y are normalized by modeled crater radius R = D/2, with x east and y north. For travel bearing φ clockwise from north:

    u = x sin φ + y cos φ
    w = x cos φ − y sin φ

A tunable deformation coefficient q = s max(0, cos θ), where s is the directional-deformation slider, vanishes at vertical descent. The outer basin is only mildly stretched, while the inner annular relief is shifted downrange by 0.085 q R and stretched along the bearing by a factor 1 + 0.37 q. A second, attenuated annular contribution is offset downstream to create a tapered extension. These coefficients are arbitrary phenomenological choices, not measured strain or shock relationships.

The surface is a sum of analytic components: a low-relief background with deterministic sinusoidal roughness; an excavation depression; a transient rim; a Gaussian central uplift; a Gaussian annular band; angular lobes representing discontinuous relief; differential erosion; and optional parallel directional erosion grooves. Smooth interpolation across the six timeline phases creates an illustrative sequence. Timeline values are normalized sequence progress rather than physical elapsed time. No material trajectories, stress fields or mass balance are computed. Flooding compares final elevation to user-selected water level; render colors show exposed vs submerged terrain.

The angular lobes were selected visually to resemble regional island distribution. Thus, fitting the same reference is conditional optimization of a prestructured model and is not independent validation.

## Reference registration and segmentation

The public reference image is a 788 × 554 binary land/water classification. Original imagery is not embedded. Local user images are resampled to these dimensions and processed entirely on-device.

Default registration in image pixels:

- Center: (378, 278).
- Horizontal scale: 276 px per normalized reference radius.
- Vertical scale: 260 px per normalized reference radius.
- The image is provisionally assumed north-up; no map projection or georeferenced raster is available.
- The default focus radius is 0.68 R, and the outer scoring region extends to 1.10 R.

For an image pixel with channels (r, g, b), classify land when b − r is below the adjustable threshold (default 6) or b − g < −5, otherwise water. This color heuristic is deliberately simple: shadows, ice, vegetation, sediment, labels and image compression can cause errors. Use the preview and adjust registration or provide a more appropriate mask. The default mask uses this same original-image classification, re-encoded in two colors.

When the 36 km diameter lock is disabled, candidate terrain is sampled in the fixed reference coordinate system (candidate normalized coordinate = reference normalized coordinate × 36 / D). This avoids silently rescaling different crater diameters to a common size.

## Inverse scoring

At the final flooded stage the candidate mask is calculated directly at the scoring-grid coordinates; the application does not save an image per candidate. The model's current geology, density, velocity, diameter settings and registration are snapshotted and held fixed throughout the two-parameter search.

- Dice = 2|A ∩ B| / (|A| + |B|), for inner-island land pixels. Outer basin Dice instead uses water pixels in the outer region.
- Shoreline proximity uses symmetric mean nearest edge distance with an approximate 8-neighbor chamfer transform. The score is exp(−d/0.075), where d is the mean symmetric distance in normalized reference-radius units.
- Elongation: connected-component covariance moments for islands of at least three cells define axial orientation vectors and eccentricity-like anisotropy. Weighted vector and anisotropy differences provide a normalized similarity, not a one-to-one island correspondence.
- Spatial distribution: histogram intersection of normalized island area in 12 angular × 3 radial bins.
- Combined score = 0.35 Dice + 0.25 shoreline + 0.20 elongation + 0.15 distribution + 0.05 outer basin Dice.

The weights and distance scale are selected exploratory parameters. Values between 0 and 1 are descriptive similarity values; multiplying by 100 expresses them as percentages. An exact nondegenerate mask self-comparison returns 100%, but 100% does not imply physical validity.

The exhaustive search evaluates unique integer-angle and bearing combinations in the chosen bounds (bearing intervals may wrap around 0°). Vertical descent is evaluated once, since horizontal azimuth is not meaningful. Accelerated mode first evaluates 5° intervals and endpoints, then evaluates 1° neighborhoods around up to five separated high-scoring seeds. It may miss remote optima. Gray cells on the heatmap indicate unevaluated combinations. Heatmap colors are stretched across the observed score range, not probabilities. Compare absolute scores from the table.

## Limitations and proposed validation

No shock propagation, pressure/temperature evolution, thermodynamic melting, material strength law, porosity, stratification, gravitational collapse solver, conservation of mass/momentum/energy, glacial flow or sediment transport is implemented. Water level and bedrock elevations are synthetic. The reference is not a georeferenced digital elevation or bathymetric dataset. Unknown original impactor size, velocity, angle, trajectory, target properties, glaciation and erosion are confounded.

A high similarity score is neither a confidence interval nor evidence for a historical trajectory. Nearly equal scores among widely different parameters should be reported as non-identifiability under the assumed model. A stronger investigation should use independently documented geology, DEM/bathymetry, paired parameter sensitivity, repeated registrations/thresholds, matched spatial resolution, and comparison to validated hydrodynamic models.

## Geological references

- Western University, Impact Earth database: [Clearwater West hypervelocity impact crater](https://impact.uwo.ca/impact-craters/map/?crater_id=30).
- Scott, R. G., Pilkington, M., and Tanczyk, E. I. [Magnetic studies of the Clearwater Lake impact structures](https://www.lpi.usra.edu/meetings/lpsc1995/pdf/1631.pdf). Lunar and Planetary Science Conference, 1995.
- [Zircon microstructures record high temperature and pressure conditions during impact melt evolution at the West Clearwater Lake impact structure, Canada](https://www.sciencedirect.com/science/article/pii/S0012821X2400147X). Earth and Planetary Science Letters, 2024.
- Pierazzo, E., and Melosh, H. J. (2000). [Understanding oblique impacts from experiments, observations, and modeling](https://doi.org/10.1146/annurev.earth.28.1.141). Annual Review of Earth and Planetary Sciences, 28, 141–167. The final crater outline can remain nearly circular even for oblique impacts; ejecta patterns may be more diagnostic than modern shoreline orientation.
