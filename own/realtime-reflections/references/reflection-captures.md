# Reflection captures

**What it is.** The *production* side of probes: rendering the scene into the six faces of a cubemap from the
probe position, then pre-filtering it for roughness. Unreal calls the actors "Reflection Captures"; Unity,
"Reflection Probes" with baked/realtime modes.

**Capture policy.**
- *Baked*: once at build/load. Free at runtime; static lighting only.
- *On change*: when the sun, weather or level state changes (debounced).
- *Time-sliced realtime*: one face (or one probe) per frame; full refresh every 6+ frames.
- *What to include*: far/static content (sky, terrain, buildings). Exclude small dynamic objects and anything
  near the probe (it would dominate the cube and show up wrongly scaled everywhere).

**Algorithm.**
1. Place the camera at the probe position; 90° FOV per face.
2. Render each face with a layer mask that keeps only "environment" objects (and the lights they need).
3. Pre-filter: GGX-convolve into roughness mips (PMREM / split-sum); optionally project the lowest mip to SH9 for
   diffuse.
4. Swap the new texture into materials; dispose the old one.

**three.js.**
```js
cubeCam.children.forEach(c => c.layers.set(1));     // capture only layer 1
sky.layers.enable(1); ground.layers.enable(1); trees.traverse(o => o.layers.enable(1));
sun.layers.enable(1); hemi.layers.enable(1);         // lights are filtered by camera layers too
cubeCam.update(renderer, scene);
const next = pmrem.fromCubemap(cubeRT.texture);
materials.forEach(m => { const had = !!m.envMap; m.envMap = next.texture; if (!had) m.needsUpdate = true; });
previous?.dispose();
```

**Cost.** Six scene renders + PMREM (~1–3 ms on desktop at 128²). Debounce slider-driven recaptures.

**Artifacts and fixes.** Forgetting to put lights on the capture layer (a black probe); capturing the camera's
own nearby grass (green smear in every reflection); fog density tuned for a low camera looking wrong from the
probe height.

**Applied in Bliss, alive.** Captured at load, on preset change, on sun-slider change (250 ms debounce), and
every 15 s on Medium/High so drifting cumulus and the autumn sun-gap appear in reflections. Grass, flies, pond
and pollen are excluded; sky, terrain (with its baked cloud shadows) and oaks are included.
