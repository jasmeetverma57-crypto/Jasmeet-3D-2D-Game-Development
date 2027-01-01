# AAA-Style Vertical Slice Plan

A vertical slice is a small, polished, playable section that demonstrates the intended game quality and core loop. It is not a full game.

## Recommended scope
Build one compact level or district with:
- One player character and one core movement set.
- One small environment with a clear landmark and interior/exterior transition.
- One short mission or encounter.
- A limited set of original props, materials, foliage, and effects.
- One vehicle or traversal mechanic only if essential to the game concept.
- Basic UI, audio, save/checkpoint behavior, and settings.

## Milestones
1. **Pre-production:** game brief, reference board, target platform, frame budget, technical risks.
2. **Greybox:** playable route, encounter layout, camera, controls, collision, and objective.
3. **Hero art:** player, key prop, landmark, and representative environment kit.
4. **Rendering:** materials, lighting, GI/reflections, shadows, sky, and atmosphere.
5. **Animation/audio:** locomotion, interactions, combat or traversal feedback, ambience.
6. **Gameplay polish:** mission logic, NPC behavior, checkpoints, accessibility, and feedback.
7. **Optimization:** profile CPU/GPU/memory; tune LOD, streaming, effects, and quality tiers.
8. **QA and review:** test on target hardware, capture evidence, fix blockers, document limitations.

## Definition of done
- A new player can understand and complete the slice without developer intervention.
- The visual target is consistent across gameplay camera views, not only cinematic shots.
- Controls, collision, animation, and feedback are stable.
- The target frame-time and memory budgets are met on the declared hardware.
- All third-party assets have verified usage rights.
- The build, settings, known issues, and test evidence are documented.

## Do not scale prematurely
Do not build a huge map, dozens of vehicles, large crowds, or extensive multiplayer systems before the vertical slice proves the core gameplay, rendering pipeline, and performance budget.
