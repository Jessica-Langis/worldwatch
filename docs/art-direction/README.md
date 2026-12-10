# Stillwater art direction

Painted naturalism is the goal. Use irregular silhouettes, layered blue-hour shadows, restrained warm accents, and details that read well from across a living room.

## Visual references

- [Wildlife study](wildlife-study.png) shows the doe and fawn, black bear, beaver, and Canada geese. Use it for anatomy, posture, scale, and broad coat or feather color patterns.
- [Stillwater inlet](stillwater-inlet.png) is a recreation of the landscape study. Use it for shoreline composition, ambient light, plant silhouettes, and calm water.
- [Riverside town](riverside-town.png) is a recreation of the companion concept. Modest buildings and a few amber windows sit against the same wooded landscape. It is a future design reference.

## How the screensaver is built

[The standalone entry point](../../index.html) embeds the Three.js bundle, world setup, rendering and simulation. Terrain, trees, rocks and shoreline vegetation are generated in code. Repeated scenery uses instancing, with simplified geometry at a distance. The world clock drives lighting, seasons, and weather. Animal routines and terrain contact drive motion, and the camera director selects visible activity or quiet views.

For wildlife, start with the silhouette and how the animal carries its weight. Use geometry and broad color changes at the shoulder, flank and head. For landscape, start with overlapping ridges, irregular trees and the value contrast between foreground and distance. Preserve the calm surface and adaptive water path. The concept images are review references outside the runtime.
