# Tessera: What Does One Painting Look Like Under Seven Kinds Of Light?

A digital art conservation, restoration and provenance laboratory: a single procedural painting rendered entirely by one branching shader across seven imaging modalities, with a comparison lens splitting current damage from a digital reconstruction, and navigation labels living in the conservation frame rather than a top bar.

- Live demo: https://mrrishit909.github.io/projects/tessera/demo/
- Case study: https://mrrishit909.github.io/projects/tessera/

## What is real and what is not

Everything is synthetic: the painting is a procedural generative composition (there is no scanned artwork in this project), and the 5 damage regions and conservation log come from a seeded generator. Not built: a real scanned-painting pipeline, image pyramids/tiles, PostgreSQL, true pointer-drag for the lens, auth.

## What is in the repository

One repository with the whole pipeline.
- A scripted asset: `model/build.py` builds a gilded frame and an examination easel, exports GLBs, renders a poster.
- A domain model: a deterministic craquelure density field, a damage-region score, and a toy century-range estimate, all pure and unit-tested.
- A browser runtime where the painting is one plane whose fragment shader branches on an integer modality uniform into seven genuinely different renders, plus a comparison-lens uniform that splits the frame between the current (damaged) and restored states independent of modality.
- An intro that resolves a painting from candlelight down to its canvas fibers, switches through UV and infrared, reconstructs a missing region, and hands off through a light mask.
- Fallbacks: poster for no WebGL, static keyframes for reduced motion.

## Stack

- Blender 4.5 (Python, headless)
- glTF / GLB
- TypeScript
- Next.js 16 (static export)
- React Three Fiber / three.js
- Seven-modality GLSL shader
- GSAP
- Node (http + ws)
- OpenAPI 3.1
- Playwright
- 10 unit/API tests, 19 e2e tests

## Run it

Needs Node 24.

```
npm ci
npm run seed        # writes the seeded synthetic data
npm run typecheck
npm test            # unit and API tests
npm run build       # static export of the web app
npm run e2e         # Playwright, needs a build
```

`npm run model` rebuilds the 3D assets with Blender 4.5 in the background; the script expects Blender at `~/Applications/Blender.app`.

`apps/api` serves the same data over HTTP and WebSocket for a future server deployment; the public demo is static and does not use it.

## Documents

- [`docs/architecture.md`](docs/architecture.md)
- [`docs/asset-contract.md`](docs/asset-contract.md)
- [`docs/performance-report.md`](docs/performance-report.md)
- [`docs/qa-report.md`](docs/qa-report.md)
