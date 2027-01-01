# Graphics Quality and Realism Checklist

Project: [name]  
Engine/version: [engine and version]  
Target platform: [platform]  
Target resolution/FPS: [target]  
Build/commit: [identifier]

## Art direction
- [ ] Original visual identity and reference board documented.
- [ ] Scale, palette, lighting mood, camera, and material rules defined.
- [ ] Gameplay readability requirements documented.

## Assets
- [ ] Hero assets have approved silhouette and scale.
- [ ] Topology, UVs, normals, pivots, and collision reviewed.
- [ ] PBR maps are consistent and physically plausible.
- [ ] Texture sizes match camera distance and memory budget.
- [ ] LOD/Nanite/HLOD strategy is documented per asset type.
- [ ] Asset source, license, version, and attribution requirements recorded.

## Lighting and effects
- [ ] Lighting/exposure works in representative scenes.
- [ ] GI, reflections, and shadows are checked for artifacts.
- [ ] Fog, clouds, particles, weather, and post effects preserve readability.
- [ ] Temporal artifacts and upscaling quality inspected.
- [ ] Accessibility options exist for intense camera effects where needed.

## Characters and animation
- [ ] Rig and deformation checked at extreme poses.
- [ ] Locomotion, transitions, IK, and contact points reviewed.
- [ ] Cloth/hair/facial animation checked where used.
- [ ] NPC and crowd costs profiled at expected density.

## Performance and QA
- [ ] Baseline and optimized frame-time captures saved.
- [ ] CPU/GPU bottleneck identified.
- [ ] Worst-case combat/traversal scenes tested.
- [ ] Memory, loading, and streaming behavior checked.
- [ ] Quality presets tested on actual target hardware.
- [ ] Known issues and unverified items documented.

## Release decision
Status: [PASS / NEEDS WORK / BLOCKED]  
Evidence: [profiling captures, test logs, screenshots, device/build details]  
Open issues: [list]
