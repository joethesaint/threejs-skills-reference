# Box-projected / parallax-corrected cubemaps

**What it is.** A fix for the probe's biggest flaw: a cubemap assumes the environment is infinitely far away,
so reflections of nearby walls slide and scale wrongly as the viewer moves. Box projection assumes the
environment is a box (the room) and looks the cubemap up toward where the reflection ray actually hits that
box (Lagarde & Zanuttini, "Local Image-based Lighting with Parallax-corrected Cubemaps", 2012).

**Algorithm.**
```glsl
vec3 boxProject(vec3 P, vec3 R, vec3 boxMin, vec3 boxMax, vec3 probePos){
  vec3 t1 = (boxMax - P) / R, t2 = (boxMin - P) / R;
  vec3 tf = max(t1, t2);                       // far intersection per axis
  float t = min(min(tf.x, tf.y), tf.z);
  return (P + R * t) - probePos;               // direction from the probe to the hit point
}
vec3 env = textureCube(probe, boxProject(worldPos, R, bmin, bmax, probePos)).rgb;
```
Rough surfaces: lerp the corrected direction back toward R with roughness (the lobe is wide, parallax matters
less), and blend overlapping probes by influence volume.

**three.js.** Not built into MeshStandard; patch `envmap_physical_pars_fragment` via `onBeforeCompile`, or
sample the cube yourself in a ShaderMaterial. Community "box projected env map" snippets exist for three.js.

**Cost.** A ray–box intersection per pixel: trivial.

**When.** Interiors, corridors, cars' cabins, anything enclosed by roughly planar walls. Outdoors it is
replaced by capturing far content only.

**Applied in Bliss, alive — not applicable.** The world is open landscape: the probe deliberately captures only
distant content (sky, hills, trees hundreds of metres to kilometres away), so the infinite-distance assumption
holds and there is no box to project onto. Box projection would add cost without changing a pixel. It becomes
relevant if an enclosed space is added (a barn, a greenhouse, the inside of a cloche over the flies).
