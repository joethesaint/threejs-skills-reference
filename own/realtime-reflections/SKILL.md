---
name: realtime-reflections
description: Plan, implement and debug real-time reflections (SSR, Hi-Z SSR, stochastic SSR, reflection probes/captures, box-projected cubemaps, planar, ray-traced, hybrid, glossy, Fresnel, specular highlights, specular AA) in three.js/WebGL2 or any engine. Use when a scene needs water, wet, glossy or metallic surfaces, or when reflections look wrong, noisy, flat or too expensive.
---

# Real-time reflections

A reflection is light from the environment arriving at the eye after bouncing off a surface. Every technique
below answers the same two questions differently:

1. **What does the surface see in the mirror direction?** (the *signal*: probes, screen-space, planar, ray tracing)
2. **How much of it reaches the eye, and how blurred?** (the *BRDF*: Fresnel, roughness/glossy, specular, AA)

Get (2) right first — a physically correct Fresnel × roughness response with a mediocre signal looks better
than a perfect mirror image with the wrong strength.

## Choose a signal (decision order)

| Surface | First choice | Fallback / complement |
|---|---|---|
| Large flat water, mirrors, polished floors | **Planar** (exact, off-screen content) | probe at low tiers |
| Wet ground, puddles, glossy floors, many surfaces | **SSR** (Hi-Z on capable GPUs) | **probe** where rays miss |
| Rough/glossy surfaces | **Stochastic SSR** + temporal filter | pre-filtered probe mips |
| Everything else (default) | **Reflection probe** (pre-filtered, PMREM) | — |
| Interiors with probes | **Box-projected / parallax-corrected** probe | blend overlapping probes |
| High-end GPUs (DXR/Vulkan RT, WebGPU future) | **Ray-traced** | SSR first, RT on miss = **hybrid** |

Always: **Fresnel** on (it is the strength), **roughness → blur** consistent across all paths, **specular AA**
on thin or curved geometry, and an **energy cap / NaN guard** before any screen-space blur.

## Workflow

1. Read `references/fresnel.md` and `references/glossy-reflections.md` — set F0 and roughness per material.
2. Add a **reflection capture → probe** (`reflection-captures.md`, `reflection-probes.md`). This is the
   fallback everything else blends into, so it must exist before SSR or planar.
3. Pick the signal for each hero surface from the table; read its reference.
4. If you use any screen-space pass: mark reflective pixels (G-buffer bit, stencil, or an alpha flag),
   reconstruct view position from depth, fade at screen edges, fall back to the probe
   (`hybrid-reflections.md`).
5. Add `specular-anti-aliasing.md` to every glossy material with sub-pixel normal variation.
6. Tier it: planar/RT on high, SSR on mid, probe-only on low. Keep the *same* Fresnel and roughness on every tier
   so quality changes are about detail, never about brightness.
7. Verify: view the reflective surface head-on (should be dark/clear) and at grazing (should mirror the sky);
   orbit so content leaves the screen (SSR must fade to the probe, not to black); check for black/NaN specks
   after blurs.

## References (one per technique)

- `references/screen-space-reflections.md` — SSR
- `references/hi-z-ssr.md` — Hi-Z (hierarchical depth) SSR
- `references/stochastic-ssr.md` — stochastic SSR for glossy surfaces
- `references/reflection-probes.md` — runtime use of cubemap probes
- `references/reflection-captures.md` — producing and pre-filtering probes
- `references/box-projected-cubemaps.md` — parallax-corrected probes
- `references/planar-reflections.md` — mirrored-camera render
- `references/ray-traced-reflections.md` — hardware/software RT
- `references/hybrid-reflections.md` — SSR + RT/probe fallback
- `references/glossy-reflections.md` — roughness, pre-filtering, cone tracing
- `references/fresnel.md` — reflectance vs angle
- `references/specular-highlights.md` — analytic light reflections (GGX)
- `references/specular-anti-aliasing.md` — killing sparkle and fireflies

Each reference has: what it is, the physics, the algorithm, a three.js/WebGL2 implementation sketch, cost and
quality knobs, common artifacts and fixes, and a worked case from *Bliss, alive* (a three.js meadow with a pond)
showing where it was applied — or why it deliberately was not.

Vocabulary follows the Game Dev Dictionary (https://hypercho.com/), which also exposes an MCP server
(`https://api.hypercho.com/mcp/game-dictionary`, `get_term`, `suggest_terms`) for looking terms up while working.
