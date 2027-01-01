# Performance, Hardware Tiers, and Graphics Budgets

## Start with measurable targets
Choose a target platform and frame-rate goal before enabling expensive rendering features. A common frame budget is:
- 30 FPS: about 33.3 ms per frame.
- 60 FPS: about 16.7 ms per frame.
- 120 FPS: about 8.3 ms per frame.

These are total frame budgets, not guaranteed engine or GPU allowances. Measure CPU and GPU separately and leave headroom for spikes.

## Example quality tiers

| Tier | Typical target | Suggested approach |
|---|---|---|
| High-end PC | 1440p or 4K, 60 FPS goal | High-quality GI, dense geometry where supported, high texture detail, advanced shadows; ray tracing only after profiling |
| Mid-range PC | 1080p, 60 FPS goal | Selective GI, tuned shadows, moderate texture sizes, LOD/HLOD, upscaling if image quality holds |
| Entry PC / integrated graphics | 720p–1080p, 30–60 FPS goal | Baked or simplified lighting, conservative effects, low-cost materials, aggressive culling and LOD |
| Current consoles | Platform-specific 30/60 FPS modes | Profile on actual dev hardware; use separate quality/performance configurations |
| Mobile | Device-class-specific 30/60 FPS goal | Prefer mobile-friendly rendering (often URP or equivalent), baked lighting, compressed textures, limited transparency and particles |

These are planning examples, not hardware guarantees. GPU, CPU, RAM, VRAM, storage, thermals, engine version, resolution, and scene complexity all change results. Do not promise that a particular GPU will reach a target without a benchmark on the actual project.

## Budget categories
Track at least:
- CPU game thread, render thread, animation, physics, AI, and streaming time.
- GPU base pass, shadows, GI/reflections, translucency, post-processing, and particles.
- System RAM, VRAM, texture pool, mesh memory, audio, and streaming cache.
- Draw calls, visible actors, skeletal meshes, lights, shadow casters, and overdraw.
- Build size, load time, shader compilation, and worst-case hitch duration.

## Profiling workflow
1. Capture a representative baseline before optimizing.
2. Test a repeatable route or encounter with fixed camera and settings.
3. Identify CPU-bound, GPU-bound, memory-bound, or I/O-bound behavior.
4. Change one major variable at a time.
5. Capture again and compare frame-time percentiles, not only average FPS.
6. Test worst-case scenes: combat, crowds, rain, smoke, vehicles, interiors, and fast traversal.
7. Recheck image quality after each optimization.

## Optimization techniques
- Use LODs/HLODs, culling, occlusion, instancing, batching, and streaming appropriately.
- Reduce shader complexity and overdraw; use fewer overlapping translucent layers.
- Limit dynamic lights and shadow casters; tune shadow distance and update frequency.
- Stream textures and meshes; compress assets with platform-appropriate formats.
- Pool frequently spawned actors and effects.
- Simplify distant AI, animation, physics, and destruction.
- Use dynamic resolution or upscaling only after checking temporal artifacts and latency.
- Keep a scalable fallback for features unsupported by the target GPU.

## Release gate
- [ ] Meets the target frame-time goal in representative gameplay.
- [ ] No severe stutter during traversal or shader/asset loading.
- [ ] Memory and storage budgets have headroom.
- [ ] Low/medium/high presets have been tested.
- [ ] Thermals and sustained performance have been checked on target devices.
- [ ] Benchmarks record hardware, driver, engine version, build, resolution, and settings.
