# Reflection probes

**What it is.** A cubemap of the surroundings captured from one point; nearby glossy surfaces sample it in their
reflection direction (dictionary: https://hypercho.com/dictionary/games/reflection-probes). Cheap, can show
off-screen content, but it is what the *probe* saw from its position, not what the surface would see.

**Runtime use.**
- Specular: `prefiltered(R, roughness) * (F0 * A + B)` with the split-sum BRDF LUT (Karis 2013).
- Diffuse: the lowest mip or spherical-harmonics projection of the same probe (irradiance).
- Several probes: blend by distance/influence volumes; one per room or area, 128–512 px, pre-blurred mips for
  roughness; SSR layered on top for contact detail.

**three.js.**
```js
const cubeRT = new THREE.WebGLCubeRenderTarget(128, { type: THREE.HalfFloatType });
const cubeCam = new THREE.CubeCamera(1, 16000, cubeRT);
cubeCam.update(renderer, scene);                       // capture (see reflection-captures.md)
const pm = new THREE.PMREMGenerator(renderer).fromCubemap(cubeRT.texture);
material.envMap = pm.texture;  material.envMapIntensity = 0.6;   // per material, or scene.environment
```
The raw `cubeRT.texture` is a real `samplerCube` (sharp) — good for water and as an SSR fallback; the PMREM
output is a CubeUV atlas only three's built-in materials know how to sample.

**Cost.** One texture lookup (plus PMREM's mip selection). Captures are the expensive part.

**Artifacts and fixes.**
- Parallax mismatch: reflections slide wrongly as objects move → box projection (`box-projected-cubemaps.md`)
  indoors; outdoors capture far content only so parallax is negligible.
- Light leaking (a sunny probe used in a dark corridor): more probes, occlusion-weighted blending.
- Double ambient: if materials also get a hemisphere light, reduce one of them.

**Applied in Bliss, alive.** One outdoor probe 3 m above the area of interest, capturing only *far* content (sky,
clouds, terrain, oaks — layer 1), so parallax is negligible. PMREM feeds glossy grass, ground, leaves, stalks and
flies; the raw cube feeds the pond (probe path) and the SSR fallback. Low/Lowest tiers use only this.
