# Planar reflections

**What it is.** Render the scene a second time from a camera mirrored across a flat surface, then map that image
onto the surface. Because it is a full render it includes off-screen and occluded content that SSR cannot
(dictionary: https://hypercho.com/dictionary/games/planar-reflections).

**Algorithm.**
1. Reflect the camera position and orientation across the plane.
2. Use an *oblique near plane* at the mirror so nothing below the surface leaks in (clip-space trick, Lengyel).
3. Render into a texture (half or quarter resolution is usually enough).
4. On the surface, project its position with the mirrored view-projection (`textureMatrix`) and sample.
   Offset the lookup by the surface normal (ripples) and blur by roughness.
5. Combine with Fresnel and the water/floor body colour.

**three.js.** `Reflector` (examples/jsm/objects) does steps 1–4. Pass a custom `shader` to add ripples, blur and
Fresnel. Pitfalls found in practice:
- `Reflector` takes the mirror plane from the mesh's *local +Z*: rotate the **mesh** (e.g. `rotation.x = -π/2`),
  not the geometry, or it mirrors across the wrong plane and returns a dark/empty image.
- It clones your uniforms; re-assign shared uniform objects (time, wind, textures) afterwards.
- Its internal render runs every frame the mesh is visible; hide it on lower tiers.

**Cost.** Roughly doubles draw calls/geometry for what the mirrored camera sees. Mitigate: lower resolution,
oblique clipping, lower LODs and skipping small objects in the mirror pass, one or two planes only. Best for
mirrors and calm water.

**Artifacts and fixes.** Seams where ripples distort beyond the texture (clamp, or overscan the render);
reflections of objects intersecting the plane (oblique near plane); aliasing at a distance (mips or blur).

**Applied in Bliss, alive.** High tier, on the pond: 512² `Reflector` with a custom shader — ripple normals from
the shared gust texture distort the lookup, a 7-tap disk blur grows with wind, Schlick Fresnel (F0 0.02) blends
with a depth-graded water body, and a GGX-like sun glint with specular AA sits on top.
