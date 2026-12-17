# Specular anti-aliasing

**What it is.** Removing the sparkle and crawl of highlights on surfaces whose normals vary faster than a pixel
can resolve (thin grass, leaf edges, normal maps, ripples, distant geometry). MSAA and TAA smooth *edges*;
they cannot fix a highlight that flickers *inside* a pixel because the shading itself is undersampled.

**Idea.** A pixel covers a range of normals. Their spread acts like extra roughness: widen the specular lobe by
the normal variance within the pixel footprint, so the averaged highlight is what the pixel should show.

**Algorithms.**
- *Toksvig (2005)*: from normal-map length shortening after mip filtering.
- *LEAN/CLEAN mapping*: store normal second moments in mips.
- *Geometric / screen-space (Kaplanyan & Hoffman 2016; Tokuyoshi & Kaplanyan 2019/2021)*: use screen-space
  derivatives of the (interpolated) normal:
```glsl
vec3 dndx = dFdx(N), dndy = dFdy(N);
float variance = 0.5 * (dot(dndx, dndx) + dot(dndy, dndy));   // σ² of the normal over the pixel
float kernel = min(2.0 * variance, 0.18);                       // κ caps the widening
float a2 = roughness * roughness;
roughness = sqrt(clamp(a2 + kernel, 0.0, 1.0));
```

**three.js.** Insert right after `#include <roughnessmap_fragment>` via `onBeforeCompile` (roughnessFactor is in
scope; `vNormal` is the interpolated view-space normal). For custom water: derive α from `fwidth(rippleNormal)`.

**Cost.** Two derivatives and a few ALU ops per pixel.

**Artifacts and fixes.** Over-blurring flat-shaded or very low-poly meshes (derivatives jump at triangle edges —
lower κ or use the geometric normal only); 2×2 quad derivative coarseness (acceptable).

**Applied in Bliss, alive.** Grass blades, grape-leaf cards and fly bodies use the screen-space kernel above
(κ = 0.18); the pond's sun glint widens its lobe by `fwidth` of the ripple normal. Distant grass and ripple glints
no longer sparkle as the wind moves them, while close-ups keep crisp highlights.
