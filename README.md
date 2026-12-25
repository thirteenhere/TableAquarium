# Table Aquarium — Thirtéèn

Realistic glass aquarium sitting on a wooden table in a room: procedural wood
table + props (books, mug, potted plant, warm desk lamp), window daylight,
animated betta (GLB, base64 in `betta-model.js`), FastNoiseLite-displaced
rocks/driftwood, instanced gravel + swaying plants, filter bubble stream,
heater, caustics, light rays, fresnel glass.

Physics: Jolt (`jolt-part1.js` + `jolt-part2.js`, reassembled via Blob import —
same pattern as Rally v2; CDN fallback). Food flakes are dynamic bodies that
sink with water drag and settle on gravel; the ornament ball drops, splashes,
floats on a buoyancy spring, and can be dragged/thrown or tapped for an
impulse. Arcade fallback if Jolt fails. Fixed 1/60 timestep.
Test hook: `?physicstest=1` auto-drops ball + food and exposes
`window.__phys={ballY,foodY,steps,joltReady,foodCount}`.

Modes: Day / Evening / Night (lamp glows, window dims). `?mode=night` etc.
Graphics: 🎛️ panel, 11 toggles, cheap defaults (1 + 8 ON), saved to
localStorage `table-aqua-gfx-v1`, FPS counter toggle, DPR cap 1.25,
dynamic quality toward 60 fps, context-loss safe-mode reload (`?safe=1`).

Controls: drag orbit, pinch/wheel zoom, tap tank to feed, drag ball.
Buttons: Feed / 🪩 Drop ball / Day-Evening-Night.

Static files only (text): index.html, three.module.js, addons/ (GLTFLoader,
BufferGeometryUtils, postprocessing for optional bloom), FastNoiseLite.js,
jolt-part1/2.js, betta-model.js. No build step; serve over http(s).

Made with ❤️ by Thirtéèn

Fish v2: betta (0.8x, upright, <=15deg banking, arrival/idle/flare steering) + 4 neon tetras + 3 guppies (loose school) + 2 cory catfish (bottom). Recast Navigation (local recast/ core+generators+wasm-compat) builds a tank floor-plan navmesh avoiding rocks/driftwood/plants/filter/heater; fish pathfind in XZ with eased Y, nearest fish claims each food flake. Steering fallback if Recast fails.
