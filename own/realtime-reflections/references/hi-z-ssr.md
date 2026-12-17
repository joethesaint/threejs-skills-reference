# Hi-Z SSR (hierarchical-depth screen-space reflections)

**What it is.** SSR that marches through a *depth pyramid* (each mip stores the closest depth of its 2×2
children) instead of the full-resolution depth buffer. Empty space is skipped in big jumps; the march descends
mip levels only near geometry. Introduced by Uludag (GPU Pro 5, 2014); used in Frostbite (stochastic SSR,
Stachowiak 2015) and most modern engines.

**Why.** Linear SSR either uses many small steps (slow) or large steps (misses thin objects, banding). Hi-Z gives
exact pixel-accurate hits in O(log n) steps, so 16–32 iterations replace 64–128.

**Algorithm.**
1. Build the Hi-Z pyramid: mip0 = depth; mipₖ(x,y) = min (or max, with reversed-Z) of the 4 texels of mipₖ₋₁.
   One small pass per level (or a single compute pass with shared memory).
2. Trace in screen space (x, y, depth) along the projected reflection ray, starting at mip 0.
3. Each iteration: step to the boundary of the current cell at the current level. If the ray stays in front of
   the cell's min depth → go up a level (bigger steps). If it crosses behind it → go down a level.
4. Hit when back at level 0 and behind the depth. Then confidence and fallback as in plain SSR.

**WebGL2 / three.js.** Feasible: render the depth into an `R32F` target, then N downsample passes into a mip
chain (`texelFetch` with explicit LOD; `WEBGL` can't render into its own mips easily, so use a chain of
separate render targets or one atlas). The ray loop uses `texelFetch(hiz, ivec2(cell), level)`. WebGPU makes this
easier (compute + storage textures).

**Cost.** Pyramid build: ~log₂(res) tiny passes. Trace: fewer, more expensive iterations than linear SSR. Wins
when screen-space rays are long (large water, floors).

**Artifacts and fixes.** Same family as SSR (off-screen, thickness). Use conservative min-depth; handle rays
leaving the near/far plane; keep a max iteration count.

**Applied in Bliss, alive — not used, deliberately.** The pond is small on screen, so the linear march
(36 geometric steps + binary refinement) already lands within a pixel, and a pyramid build every frame would
cost more than it saves on the phones the scene targets. Upgrade path: if reflective puddles or wet ground
cover large parts of the screen, build a 5-level R32F min-depth chain and swap the march for the Hi-Z loop;
the confidence/fallback code stays identical.
