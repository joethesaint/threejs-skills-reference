# Screen-Space Reflections (SSR)

**What it is.** Reflections reconstructed from the frame already rendered: for each reflective pixel, march the
reflected ray through the depth buffer and copy the colour where it hits. Content that is off screen or hidden
behind something cannot appear (dictionary: https://hypercho.com/dictionary/games/screen-space-reflections).

**When.** Many reflective surfaces, dynamic content, wet ground, puddles, glossy floors — at a fixed per-pixel
cost independent of scene complexity. Never alone: it needs a fallback.

**Algorithm.**
1. Identify reflective pixels (G-buffer roughness/normal; in a forward renderer an alpha/stencil flag).
2. Reconstruct view-space position P from depth (inverse projection) and the normal N (G-buffer or analytic).
3. R = reflect(−V, N). March P + R·t in view space; project each sample to screen UV; compare the ray depth
   with the scene depth there. Hit when the ray goes behind the scene within a *thickness* tolerance.
4. Refine the hit with a few binary-search steps.
5. Confidence = edge fade × (not hitting itself) × (ray facing away from camera); blend with the fallback.
6. Composite: `col = col * (1 − F) + mix(probe, hitColor, confidence) * F` (F from `fresnel.md`).

Typical: 16–64 steps, often on half-resolution depth; geometric step growth (×1.1–1.3) covers near and far.

```glsl
for (int i = 0; i < 36; i++) {
  vec3 q = p + R * stp; vec4 c = uProj * vec4(q, 1.0); vec2 uv = c.xy / c.w * 0.5 + 0.5;
  if (any(lessThan(uv, vec2(0))) || any(greaterThan(uv, vec2(1)))) break;   // left the screen → fallback
  float sceneZ = -viewPos(uv).z, rayZ = -q.z;
  if (rayZ > sceneZ && rayZ - sceneZ < stp * 2.0 + thickness) { /* binary refine, hit */ break; }
  p = q; stp *= 1.24;
}
```

**three.js.** Render the scene to a target with a `DepthTexture`, then do SSR in the full-screen post pass
(there is also `SSRPass` in examples/jsm, which needs a normal pass). Pass `projectionMatrix`, its inverse,
`matrixWorld` and the probe cubemap.

**Cost.** One full-screen pass × steps × 2 texture reads. Mid-range GPUs: fine at half resolution.

**Artifacts and fixes.**
- Holes where content left the screen: fade near edges, fall back to the probe.
- Streaks behind thin objects: thickness tolerance, or a back-face depth buffer.
- Banding from fixed steps: per-pixel random start offset (then temporal filter).
- Self-reflection (water reflecting water): reject hits whose pixel is also flagged reflective.
- Rays toward the camera: little information; fade by dot(R, viewDir).

**Applied in Bliss, alive.** Medium tier, on the pond: the water material writes alpha 0.5 as an "SSR here"
flag; the post pass reconstructs position, rebuilds the ripple normal from the shared gust texture, marches 36
geometric steps with 5 binary refinements, rejects hits on water, fades at edges and falls back to the raw probe
cube. It reflects the blades at the shore and flies passing over the water.
