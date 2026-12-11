# Design options

## Shared concept
1. A camera shows the body area. The operator selects the region on screen.
2. Software converts the selection into scan positions for the motors.
3. Motors move the sensor over the region.
4. The sensor data and positions are sent to a computer, which reconstructs the image.
5. A web dashboard shows the result.

## Scan geometry
Published microwave systems scan along a curved path around the limb (semi-cylindrical). For this project: one rotary axis moving the sensor around the limb, and one linear axis moving it along the bone. Stacking the arcs gives a 3D map. For flat areas, an XY raster is enough.

## Option A: Ultrasound

**Principle.** The probe sends sound pulses and records echoes. Each 2D frame, together with the probe's known position, becomes part of a 3D volume.

**Coupling.** Two ways to avoid an air gap:
- Gel plus gentle, constant pressure. Research robots use force sensors for this.
- Water bath: the limb and probe sit in water, so no gel or pressure is needed. This suits arms and legs, not the trunk.

**Hardware strategy.** Use a ready-made ultrasound probe instead of building a high-voltage pulser and a fast ADC. Open question: whether a low-cost probe lets custom software access its image stream.

**Processing.**
1. Find the bone surface in each frame (a bright echo with a dark shadow beneath it).
2. Convert each surface point plus the probe position into a 3D point.
3. Build a point cloud and surface.
4. Research systems use machine learning for step 1 and statistical shape models to fill gaps.

**Limits.** Only the surface facing the probe is visible. Missing parts are estimates, not measurements.

## Option B: Microwave imaging

**Principle.** A vector network analyser (VNA) sweeps a range of frequencies at each scan position and records the reflection (S11). The sweep can be turned into a time-domain response, and radar-style delay-and-sum imaging turns many positions into an image. Bone and muscle differ in their dielectric properties, so they reflect differently.

**Frequency range.** About 1-4 GHz for a limb, up to about 6 GHz for thin parts such as a finger. Higher frequencies give sharper images but are absorbed more strongly, so they reach less deep. Rough wavelength in muscle: about 2 cm at 2 GHz, under 1 cm at 5-6 GHz.

**Main problem.** Without contact, the skin's reflection can overshadow the bone or fracture signal. Removing it (for example by subtracting a reference) must be tested in simulation.

**Ideas proposed by the author (untested, no published validation found).**
- *Multi-frequency blending:* low frequencies for depth, high frequencies for surface detail, with weights based on how well the images agree.
- *Coarse-to-fine scanning:* scan low frequency to find the bone, then scan high frequency only around it.
- *Kalman-style fusion:* combine noisy readings over time to track drift or small limb movement.
- Switching frequencies one after another at each position gives the same information as sending them simultaneously for a still object, and is much simpler.

**Expected output.** Where the bone is, its rough size, and thin cracks near the surface. Not a detailed bone shape.

## Suggested order
1. Simulate both options (no cost).
2. Build and test Option A first on phantoms, since it has the stronger published results.
3. Treat Option B as a research extension, starting with the cheap tests in `docs/04-test-plan-and-roadmap.md`.
