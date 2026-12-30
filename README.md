# Flunav · Mission review

[Open Flunav](https://flunav.fluidein.com/) · [Explore the demo](https://flunav.fluidein.com/#demo) · [Validation](https://flunav.fluidein.com/#validation)

This is the static website for Flunav M13, Fluidein’s research prototype for reviewing autonomous underwater vehicle mission briefs. The three landscapes respond to scrolling and pointer movement. Motion can be paused and remains off when the visitor requests reduced motion.

The 12 fictional examples contain precomputed results from the default M13 reader. Select a sentence to see extracted evidence, switch briefs to compare requirements, or export an example as JSON. The reader matched 9 of the 12 complete internal annotations. Independent validation on operational plans is still pending. This demo cannot evaluate new plans, approve a mission or control a vehicle.

## Publishing

GitHub Pages serves the repository root from the main branch. The configured domain is flunav.fluidein.com. All website assets are local. No hosting-specific runtime, private checkpoints, training files, analytics or API credentials are needed.

## Local preview

Run `python -m http.server 8000` in this directory and open http://localhost:8000/ in a browser. Check the three scene buttons, motion and audio controls, mission selector, sentence filters, missed stop example and JSON download. The Manrope font license is in media/OFL.txt.
