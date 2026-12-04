# RIFT//RUSH — Browser Playable Alpha

A self-contained browser racing build for Vercel. It uses Three.js from a CDN and requires no build step.

## Play
Open the deployed site in a modern desktop browser. Click **Start race** or **Time attack**.

## Controls
- W / Up: accelerate
- S / Down: brake / reverse
- A / D or arrows: steer
- Space: handbrake
- Shift: boost
- C: cycle chase / close / hood camera
- R: reset to the road
- Esc / P: pause

## Current playable scope
- Procedurally generated 3D mountain-pass environment
- Player car with visible wheels, steering, acceleration, braking and boost
- Seven AI opponents in Street Race
- Two-lap race, position, timer, minimap and results
- Solo Time Attack
- Local-only race session; no accounts or online multiplayer in this alpha

## Technical note
This is the lightweight, self-contained browser-playable release. The supplied larger TypeScript/Rapier project remains a separate development source and needs dependency installation/build validation before it can replace this static alpha.

Three.js is loaded from jsDelivr at runtime. A network connection is required.
