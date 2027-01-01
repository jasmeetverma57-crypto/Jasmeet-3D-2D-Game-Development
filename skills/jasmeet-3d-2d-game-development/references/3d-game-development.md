# 3D Game Development Playbook

## Define the target

Confirm target platform, camera perspective, gameplay style, visual direction, and performance budget before selecting an engine or rendering approach.

## Scene architecture

Plan:
- Scene hierarchy and reusable prefabs/scenes.
- Coordinate system, scale, and units.
- Player and camera controllers.
- Physics bodies, collision shapes, and interaction layers.
- Lighting, environment, and post-processing.
- Animation state machines and rig structure.
- Audio, UI, save data, and scene transitions.

Keep scene responsibilities clear and avoid putting unrelated systems into one large script.

## Assets and materials

- Choose formats supported by the target engine, such as glTF/GLB or FBX where appropriate.
- Apply consistent scale, pivots, naming, and texture conventions.
- Use physically based materials where supported.
- Optimize polygon counts, texture dimensions, and material count.
- Create levels of detail and texture compression when the platform benefits.
- Track each asset's creator, source, license, and required attribution.

Do not claim an asset is original or license-free without evidence.

## Visual quality

Realistic visuals depend on geometry, textures, lighting, animation, camera, renderer, and target hardware. Treat "realistic" as a quality goal, not a guaranteed result. Show a small scene prototype before scaling up the world.

## Performance

Measure before optimizing. Check frame time, draw calls, shader cost, memory, loading, physics cost, and CPU/GPU bottlenecks. Set different quality settings when platforms vary significantly.

## Verification checklist

- [ ] Player controller handles slopes and collisions.
- [ ] Camera motion is stable and avoids clipping.
- [ ] Lighting and materials are consistent.
- [ ] Animation transitions do not pop unexpectedly.
- [ ] Physics interactions are reproducible.
- [ ] Scene loading and unloading work.
- [ ] UI scales to target resolutions.
- [ ] Performance is profiled on target hardware.

## Delivery

Provide engine/version, required plugins, asset formats, controls, setup instructions, run/export instructions, tests, performance notes, and known limitations.
