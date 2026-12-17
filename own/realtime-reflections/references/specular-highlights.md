# Specular highlights

**What it is.** The reflection of a *light source* (sun, lamp) rather than the environment: the bright spot or
streak whose size reveals roughness and whose shape reveals the light. Engines compute it analytically per
light; reflections of the sky/environment come from probes/SSR.

**Physics / model.** Cook-Torrance microfacet BRDF:
f = D(H)·F(V,H)·G(L,V,H) / (4 (N·L)(N·V)), with GGX for D, Schlick for F, Smith for G. Radiance = f · E · (N·L).
Small, bright sources (the sun subtends 0.53°) give tiny, intensely bright highlights on smooth surfaces;
roughness spreads them and lowers the peak (energy conserved).

```glsl
float D_GGX(float NoH, float a){ float a2 = a*a, d = NoH*NoH*(a2-1.0)+1.0; return a2 / (3.14159*d*d); }
// spec = D_GGX(NoH, a) * fresnelSchlick(VoH, F0) * V_SmithGGXCorrelated(NoV, NoL, a) * NoL * lightRadiance;
```
Cheap water glint stand-in: pow(max(dot(R, L), 0), 2/α²) · (1/α²) — a normalised Phong lobe.

**three.js.** Standard/Physical compute GGX highlights for every light automatically; `roughness`,
`specularIntensity`, `specularColor`, `ior` control them. Custom shaders (water) must add their own.

**Artifacts and fixes.** Fireflies and crawling sparkle on bumpy/thin geometry (`specular-anti-aliasing.md`);
HDR overflow when a glint hits 1/α² ~ 10⁴ (clamp before blurs; half-float max is 65504); NaNs from normalising
zero vectors in hand-written normals (guard with a length check).

**Applied in Bliss, alive.**
- Fly compound eyes: roughness 0.12–0.25 → a tight, bright corneal highlight; wing membrane smoother than the
  body cuticle (parts identified by their baked vertex colour).
- Pond: sun glint with α derived from ripple slope variance; multiplied by the cloud-shadow map so glints vanish
  in cloud shadow.
- Grass and leaves: GGX highlights from the sun through MeshPhysical/Standard, AA-widened.
- Post pass clamps colour to [0, 500] and rejects non-finite samples so glints and stray negatives can't blow up
  into dark or bright discs in the depth-of-field gather (a real bug found while building this).
