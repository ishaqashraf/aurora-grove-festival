# Aurora Grove — Immersive Festival Website

A concept website for a fictional music and light festival. It shows three things festival sites often need, in a single page:

- **5 languages** — English, French, Spanish, German and Arabic, with a full right-to-left layout for Arabic.
- **Editable CMS** — an admin drawer where you can edit texts, places and the line-up in any language. The site and the 3D map update live.
- **3D interactive map** — the festival grounds built with Three.js: terrain, a lake, a forest, glowing stages and fireflies. Drag to orbit, scroll to zoom, and click a stage to fly to it and see who is playing there.

**Live site:** https://ishaqashraf.github.io/aurora-grove-festival/

## Features

- Three.js scene with OrbitControls, smooth camera fly-to, raycast selection and HTML labels (CSS2DRenderer)
- Procedural terrain that flattens around each stage, instanced trees and animated particles
- Language switcher that sets `lang` and `dir` on the page; Arabic uses its own font and mirrored layout
- CMS with three tabs (Texts, Places, Line-up): rename or recolour a stage, move it on the map with sliders, and add or remove artists and places
- Content saved in the browser (localStorage) with JSON export and reset
- Responsive down to phone width, keyboard accessible, and respects `prefers-reduced-motion`
- The map pauses rendering when it is off screen

## Tech

- Vanilla JavaScript (ES modules), HTML and CSS — no build step
- [Three.js](https://threejs.org/) r160, loaded from a CDN with an import map

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. (The page needs to be served over HTTP, not opened as a file, because it uses ES modules.)

## Production notes

In a real build, the content would live in a headless CMS with fields for every language and roles for editors, and the front end would move to Next.js with static generation per language and image and asset optimisation.

## Notes

The festival, places and artists are all made up.

Built by [Ishaq Ashraf](https://github.com/ishaqashraf).
