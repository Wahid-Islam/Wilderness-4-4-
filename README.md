# Wilderness 4×4 — Off-Road Simulator

A browser-based 3D off-road driving prototype built with Three.js.

## Play
Open the GitHub Pages URL after the Pages deployment workflow succeeds.

## Controls
- **W / ↑** accelerate
- **S / ↓ / Space** brake / reverse
- **A / ←** steer left
- **D / →** steer right
- **C** cycle chase, hood and wide camera
- **R** reset vehicle
- On touchscreens, use the on-screen steering, brake and throttle controls.

## Features
- 12 selectable 4×4 vehicle profiles
- Procedurally generated hilly wilderness, rocks, trees and trail
- Follow, hood and wide camera modes
- Speed, gear, distance and terrain radar HUD
- Responsive desktop and mobile controls

## Technology
Three.js is loaded as an ES module from jsDelivr; an internet connection is required.

## Deploy
The included GitHub Actions workflow deploys the repository root to GitHub Pages on every push to `main`. In repository Settings → Pages, set the build and deployment source to **GitHub Actions** if it is not already selected.
