# Glossy reflections

**What it is.** Reflections blurred by surface roughness: a lobe of directions instead of one mirror ray.
Roughness runs from 0 (mirror) to 1 (matte).

**Physics.** Microfacet theory: the surface is many tiny mirrors whose normals are spread by a distribution D
(GGX/Trowbridge-Reitz is standard). The reflected image is the environment convolved with that lobe. Lobe
width grows roughly with α = roughness². Contact matters: blur grows with the distance between the reflecting
surface and what it reflects (why a cup's reflection on a satin table is sharp at the base, soft at the top).

**Algorithms by signal.**
- *Probes*: pre-filter the cubemap per roughness into mips (split-sum, Karis 2013); sample
  `textureLod(probe, R, roughness * maxMip)`. three.js: `PMREMGenerator` does this.
- *Planar*: blur the reflection texture with a kernel scaled by roughness (and ideally by distance to the hit,
  from a depth target) — multi-tap disk or mip chain.
- *SSR*: either cone-trace the depth/colour mip pyramid (Uludag, GPU Pro 5) or jitter rays by importance-sampling
  GGX (stochastic SSR) and denoise.
- *Ray tracing*: importance-sample GGX, 1 ray/pixel, spatio-temporal denoise.

**three.js.** `roughness` on Standard/Physical with a PMREM `envMap` is the baseline. For custom passes keep one
definition: `blurRadius = k * α * hitDistance / viewDistance`.

**Cost.** Probes: free at runtime. Planar blur: N texture taps. Stochastic: needs temporal accumulation.

**Artifacts and fixes.** Mismatched blur between paths (a sharp SSR hit fading to a blurrier probe) shows as a
seam — derive both from the same roughness. Over-blurring water kills Fresnel's horizon mirror; water is
glossy only through ripples, not material roughness.

**Applied in Bliss, alive.**
- Probe pre-filtered with PMREM; grass (0.55), leaves (0.62), fly cuticle, ground (0.45–0.95 with wind) all read
  their gloss from it.
- Pond planar path: 7-tap disk blur whose radius grows with wind (rougher water → softer reflection) plus
  ripple-normal distortion.
- Pond SSR path: a small GGX-like jitter cone that widens with wind.
- Fly parts: eyes 0.12–0.25 (corneal lenses), wing membrane ×0.45, body satin.
