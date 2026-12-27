# POCKET BLOCKS — Handheld Falling-Block Console

**Live site:** https://guoyunfeifeifei.github.io/pocket-blocks-pages/

A text-free pocket falling-block console, rendered live in the browser with Three.js — and fully playable.

![POCKET BLOCKS preview](preview.png)

## About

POCKET BLOCKS is a contemporary reimagining of the pocket falling-block handheld: a warm chalk ultra-matte front shell, deep ink smoked rear shell, anodised copper seam, glossy dark glass lens and coral / amber candy buttons. Every part, material, texture and LCD pixel is generated procedurally — there are no external 3D models, HDRIs or image assets.

**Zero text on the hardware.** The LCD shows only pixel blocks, progress pips, level diamonds and combo bars. The lens, buttons and rear window carry no letters, digits, logos or brand marks. All words on the page belong to DOM overlays outside the handheld.

## Highlights

- **Live game**: 10 × 20 well, 7-bag randomizer, full SRS wall kicks, ghost piece, hold, two next previews, combo scoring, levels and lock delay.
- **Auto demo**: an AI plays a real game on load with one visible keypress at a time. Press an arrow key, or click / tap A, B or the D-pad, to take over the current board.
- **Interactive hardware**: raycasted 3D buttons that press and tilt, a sliding copper power switch, a draggable knurled volume wheel, a working reset pinhole, and four animated camera views.
- **Detail**: beveled shell, real cut-through speaker slots over acoustic mesh, slanted twin pill keys, lathe-turned concave candy keys, copper hairline rings, USB-C and headphone ports, a smoked rear inspection window with PCB artwork, coin latch, embossed battery door and torx-style copper screws.
- **Studio rendering**: custom procedural softbox environment for reflections, shadow-mapped studio lighting, restrained bloom, LCD reflections and a drifting key light. Procedural WebAudio key thocks and bleeps.
- **Responsive**: separate portrait and landscape phone layouts that keep the 3D controls unobstructed.

## Controls

| Physical control | Keyboard | Action |
| --- | --- | --- |
| D-pad ← → | ← / → | Move left / right |
| D-pad ↓ | ↓ | Soft drop |
| D-pad ↑ / A | ↑ / X | Rotate clockwise |
| B | Z | Rotate counter-clockwise |
| — | Space | Hard drop |
| SELECT | C / Shift | Hold / swap |
| START | Enter | Start / pause / restart |
| Reset pinhole | R | Fresh run |
| Power slider | F | Power on / off |
| Volume wheel | Drag up / down | Volume |
| — | 1–4 | Hero / Front / Screen / Rear view |
| — | M | Mute |

Drag empty space to orbit the camera; scroll to zoom.

## Tech

Three.js 0.188, Vite 8, vanilla ES modules, procedural Canvas 2D textures, Web Audio, PMREM studio lighting, EffectComposer with multisampled HDR target. Self-hosted Manrope and JetBrains Mono via `@fontsource-variable` so the page works offline. This repository contains the production build only; it is served from the `main` branch root with GitHub Pages and `.nojekyll`.

## Credits

Design research references are openly licensed Wikimedia Commons photographs; per-file author, license and takeaway are listed in [CREDITS.md](CREDITS.md). None of those images, trademarks or labels are included in this site. All code, geometry, textures, LCD art and audio in this repository are original procedural work.
