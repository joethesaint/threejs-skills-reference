# Ray-traced reflections

**What it is.** Trace real rays from each reflective pixel into the scene's acceleration structure (BVH) and
shade the hit. Gets everything SSR misses (off-screen, occluded, inter-reflections) and everything probes get
wrong (parallax, local objects).

**Algorithm (hardware RT: DXR, Vulkan RT, Metal).**
1. Build/refit BLAS (per mesh) and TLAS (instances) each frame for dynamic objects.
2. From the G-buffer, generate 1 ray per pixel (or per 2×2 at quarter res) in the GGX-sampled direction.
3. On hit, shade with a simplified material (no recursion, a cheaper lighting model, probe for the
   reflection's own reflections); on miss, sample the sky/probe.
4. Denoise spatio-temporally (SVGF, ReLAX/REBLUR) for glossy surfaces.

**Web status (2026).** WebGL2 has no ray-tracing pipeline. Options:
- WebGPU compute + a software BVH (three-gpu-pathtracer style); real but costly; offline or high-end only.
- *Analytic ray marching* where the scene is a function: e.g. sphere-tracing an analytic heightfield or SDFs in
  a fragment shader. Exact for those shapes, cheap, no BVH.

**Cost.** Hardware: 1–3 ms per frame at reduced resolution on current GPUs. Software on the web: tens of ms.

**Artifacts and fixes.** Noise (denoiser, TAA); BVH build time (refit, LOD in BLAS); shading cost at hits
(simplified materials).

**Applied in Bliss, alive — not used, deliberately.** The target includes low-end phones in a browser; there is no
WebGL ray-tracing pipeline, and a software BVH over 50k+ animated blades would not fit any frame budget.
Where RT would add most (off-screen content in the pond), the planar path already provides it on High.
Upgrade path the code is shaped for: the terrain is an analytic function (`terrainH`), so a ray-marched
reflection of the hill could replace the probe as the SSR fallback in the pond — a "hybrid" with an analytic
ray-traced tier.
