# Hybrid reflections (SSR + RT fallback)

**What it is.** Use the cheap technique where it is valid and fall back to an expensive or approximate one only
where it fails: SSR first; where the SSR ray leaves the screen, hits an occluded region or has low confidence,
trace a real ray (or, without RT, sample a probe). Used by Battlefield V, Unreal (Lumen's screen traces before
its own tracing), Unity HDRP.

**Algorithm.**
1. SSR pass outputs colour + *confidence* (edge fade, hit validity, thickness, ray direction).
2. Pixels with confidence < 1 are queued for the fallback (RT ray, or probe lookup).
3. Final = mix(fallback, ssr, confidence), then Fresnel-weighted with the surface body.
4. The fallback must share roughness/blur and brightness with SSR, or the boundary shows as a seam.

**Tiering pattern (works on the web).**
| Tier | Signal | Fallback |
|---|---|---|
| High | planar or RT | probe |
| Mid | (stochastic) SSR | probe |
| Low | probe | — |
All tiers share F0, roughness, water body colour and glint, so switching tiers changes detail, not look.

**Cost.** Pays for the expensive path only where needed; SSR typically resolves 60–90% of reflection pixels.

**Artifacts and fixes.** Visible seams at the confidence boundary (feather confidence, match blur); fallback
brighter than SSR (probe captured with different exposure or missing fog — capture with the same pipeline).

**Applied in Bliss, alive.** The pond implements exactly this tiering: High = planar, Medium = stochastic SSR
with per-pixel confidence (edge fade, self-hit rejection) blended over the raw probe cube, Low/Lowest = probe.
All three use the same Schlick Fresnel, ripple normals, water body and sun glint. The "RT fallback" is the probe,
because WebGL has no ray tracing (see `ray-traced-reflections.md` for the analytic-ray-march upgrade).
