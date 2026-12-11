# Radiation-Free Bone Scanner: a design study

**Author:** Kolajo Enoch, radiography student, Federal University Oye-Ekiti (FUOYE), Nigeria
**Status:** Design stage. Nothing has been built or tested, and this repo claims no measured results.
**Date:** December 2026

## The idea
An automatic scanner where the operator picks a body area on a camera screen. Stepper motors then move a sensor over that area and build a 3D map of the bone underneath, without X-rays or any ionising radiation.

## Two options studied
- **Option A: Ultrasound.** Research systems have shown about 1 mm accuracy. It maps the bone surface.
- **Option B: Microwave imaging.** Higher risk and lower resolution (about 5 mm in the best published free-space device), but it works through a small air gap and suits fracture detection.

## What is already known
Research groups have built automatic robotic ultrasound systems that reconstruct bone in 3D, and microwave systems that detect fractures (see `docs/01-background.md`). This project does not claim to be first. The open question is whether a low-cost, open, hobby-parts version can be made to work.

A brief search in December 2026 found no low-cost, camera-guided, stepper-based version of either method, but prior work cannot be ruled out.

## Honest limits
- Ultrasound only sees the bone surface facing the probe, not the inside or far side. Research systems fill gaps with statistical shape models, which are estimates.
- Microwave imaging at 1-6 GHz cannot give X-ray-like detail, because wavelength inside tissue is only a few millimetres to centimetres.
- Neither method replaces X-ray, CT or MRI.

## Repo map
- `docs/01-background.md`: what already exists
- `docs/02-design-options.md`: scan geometry and signal processing for A and B
- `docs/03-bill-of-materials.md`: parts lists
- `docs/04-test-plan-and-roadmap.md`: stages with pass/fail criteria
- `docs/05-safety-and-ethics.md`: limits and what must not be done
- `docs/references.md`: sources
- `simulation/README.md`: planned software-only experiments

## Licence
Code: MIT (see `LICENSE`). Documentation: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Reuse requires keeping the author credit.

## Acknowledgements and disclaimers
Brainstorming and literature searching were assisted by an AI assistant (Claude, by Anthropic). Design decisions and any errors are the author's.

This is a personal student project. It is not an official FUOYE project and has not been reviewed or endorsed by the university. It is not a medical device and must not be used to diagnose or treat anyone.
