# Fresnel

**What it is.** Reflectance rises as the view grazes the surface. Head-on, dielectrics reflect a few percent;
at grazing angles nearly everything reflects. That is why a lake mirrors the sky near the horizon yet is clear
at your feet (dictionary: https://hypercho.com/dictionary/games/fresnel-effect).

**Physics.** The Fresnel equations give reflectance from the refractive indices n₁, n₂ and polarisation. At
normal incidence F0 = ((n₁−n₂)/(n₁+n₂))². Air→water (n=1.33): F0 ≈ 0.02. Plant cuticle/wax (n≈1.45): ≈0.034.
Most plastics/paint ≈0.04. Metals: F0 is coloured (gold ≈ 1.0, 0.71, 0.29) and their diffuse is ~0.

**Algorithm (Schlick).** F(θ) = F0 + (1 − F0)(1 − cosθ)⁵, with cosθ = max(dot(N, V), 0) for environment
reflections, or dot(H, V) for analytic highlights (microfacet half-vector).

```glsl
float fresnelSchlick(float cosT, float F0){ return F0 + (1.0 - F0) * pow(1.0 - cosT, 5.0); }
// rough surfaces: reduce the grazing peak (Lazarov / Karis): F0 + (max(1-r, F0) - F0) * pow(1-cosT,5)
```

**three.js.** MeshStandard/Physical apply Fresnel automatically (`specularIntensity`, `ior` on Physical).
Custom ShaderMaterials (water, foliage cards) must apply it themselves. **Fresnel needs something to reflect:**
without an `envMap`/probe it only brightens analytic highlights.

**Cost.** Free.

**Artifacts and fixes.**
- *Rim-light hacks layered on PBR* double-count it. Delete the hack, add a probe.
- *Grazing glare on rough surfaces*: use the roughness-aware variant above.
- *Normal-mapped ripples making Fresnel flicker*: specular AA (see `specular-anti-aliasing.md`).

**Applied in Bliss, alive.**
- Pond: F0 = 0.02, Schlick with the rippled normal in all three paths (planar, SSR, probe). Looking down you
  see the dark water body; at the far shore it mirrors sky and grass.
- Grass: MeshPhysical with specularIntensity 0.5 (cuticle F0≈0.034) plus the probe, so wind waves read as a
  silver sheen when blades lay over toward grazing.
- Far ground: roughness lowered on gust crests, so the Fresnel sheen rolls over the hill with each wave.
