# Test plan and roadmap

Pass/fail thresholds are proposals and can be adjusted. Always record raw data and failures. Label every result as simulated or measured.

## Stage 0: Simulation (no hardware)
See `simulation/README.md`.
Pass: in at least 9 of 10 randomised runs, the simulated bone appears within one resolution cell of its true position.

## Option B (microwave)
- **B1, hidden object:** VNA and two antennas moved by hand along a ruler, metal rod hidden behind cardboard. Pass: the response with the rod differs from the empty reference by at least 3 times the run-to-run variation, in 3 repeats.
- **B2, gelatin phantom:** 2 cm rod set in gelatin. Pass: the rod appears as a distinct spot within 1 cm of its true position.
- **B3, motorised arc scan:** repeat B2 with motors. Pass: two repeated scans agree on the rod position within 1 cm.
- **B4, thin crack:** bone phantom with a cut versus an intact control. Pass: crack detected in at least 4 of 5 trials, with at most 1 false alarm in 5 intact trials.

## Option A (ultrasound)
- **A1, single echo:** transducer in a water tank, metal plate at a known distance. Pass: echo timing matches the expected distance within 5%.
- **A2, 2D sweep:** stepper sweeps across an object in water. Pass: outline visible and measured width within 10% of true width.
- **A3, 3D surface:** rod or bone in a gelatin phantom. Pass: mean surface error of 3 mm or less against a caliper-measured object.
- **A4, camera selection:** region selected on screen maps to motor coordinates. Pass: the probe lands within 5 mm of the selected point on a flat target.

## Roadmap
1. **Phase 0:** documentation and simulation. No cost.
2. **Phase 1:** cheap tests (B1, A1).
3. **Phase 2:** automatic scanner on phantoms.
4. **Phase 3:** testing on people only with ethics approval and qualified supervision (see `docs/05-safety-and-ethics.md`). Not planned yet.
