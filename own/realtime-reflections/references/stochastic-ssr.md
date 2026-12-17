# Stochastic SSR

**What it is.** SSR for rough/glossy surfaces: instead of one mirror ray, each pixel traces a *random* ray drawn
from the surface's GGX lobe, and many frames/pixels are averaged. Correct glossy blur that stretches vertically
on wet roads, contact hardening, and no fixed blur kernel (Stachowiak, "Stochastic Screen-Space Reflections",
SIGGRAPH 2015).

**Algorithm.**
1. Importance-sample a microfacet normal H from GGX(α) with a low-discrepancy sequence (blue noise / Halton),
   R = reflect(−V, H). Store the sample's PDF.
2. Trace (linear or Hi-Z, see `hi-z-ssr.md`), usually at half resolution.
3. **Ray reuse (resolve):** each full-res pixel gathers hits from ~4 neighbours, weighting each by
   BRDF / PDF — this is where most of the noise goes.
4. **Temporal accumulation:** reproject last frame's result with motion vectors, clamp to the neighbourhood
   colour box, blend 5–10%.
5. Optional bilateral spatial filter guided by roughness/depth/normal.

**WebGL2 / three.js.** Needs a history buffer (ping-pong render targets), motion vectors (or camera-only
reprojection from depth) and the resolve pass. Without temporal accumulation, keep the jitter cone small or
the result reads as salt-and-pepper noise.

**Cost.** Half-res trace + resolve + temporal: similar to SSR plus ~2 cheap passes; the quality per cost is far
better than a large blur kernel.

**Artifacts and fixes.** Noise (more resolve samples, blue noise, TAA); ghosting (history clamping);
fireflies from bright hits (clamp luminance per sample, `specular-anti-aliasing.md`).

**Applied in Bliss, alive (partially).** The pond's SSR path jitters each pixel's reflected ray inside a small
cone that widens with wind (ripple roughness), with a per-pixel randomised start offset to break banding.
Because the scene has no temporal history buffer yet, the cone is deliberately small (0.004 + 0.02·wind
radians): a first test with a wider cone produced visible salt-and-pepper noise, the textbook symptom of
stochastic SSR without accumulation. Upgrade path: add a 2-target history with camera reprojection and
neighbourhood clamping, then widen the cone to the true GGX lobe.
