# Realistic Characters, Animation, and Combat Feel

## Character pipeline
1. Define original character identity, proportions, clothing layers, equipment, and gameplay role.
2. Create a clean base mesh and high-detail sculpt.
3. Retopologize where needed; create UVs and bake high-to-low detail.
4. Build PBR skin, hair, fabric, leather, and hard-surface materials.
5. Rig with a tested skeleton, deformation-friendly topology, and control rig.
6. Create locomotion, idle, turns, starts/stops, crouch, sprint, jump, climb, interaction, hit reactions, and recovery states.
7. Add facial blendshapes/controls and lip sync only when the project needs them.
8. Test all animations in the actual camera, lighting, and gameplay context.

## Animation quality
- Use motion capture or carefully authored keyframes as source material; clean retargeting and polish remain necessary.
- Use animation state machines, blend spaces, motion matching, or equivalent systems based on scope and engine support.
- Match foot placement, root motion, weapon/hand contacts, body weight, anticipation, follow-through, and transitions.
- Add procedural look-at, aim offsets, hand IK, foot IK, and terrain adaptation where they improve contact.
- Prevent animation systems from fighting each other; define clear ownership of root motion, physics, and procedural corrections.
- Include accessibility options for camera shake, motion blur, and sensitivity.

## Facial and cloth/hair
- Use facial capture or authored facial animation for important dialogue; validate phoneme timing and eye focus.
- Simulate cloth and hair selectively. Use authored fallback animations or simplified simulation on constrained hardware.
- Test clipping, penetration, wind response, and simulation stability across frame rates.

## Combat and shooter presentation
- Prioritize readable silhouettes, clear hit feedback, consistent camera behavior, responsive controls, and fair visibility.
- Weapon handling should include original recoil patterns, reload/inspect/raise/lower states, hand IK, muzzle flash, shell ejection, and audio where relevant.
- Keep gameplay-critical effects readable; don't let smoke, bloom, camera shake, or particles conceal opponents or objectives.
- Design original fictional equipment and animations. Do not recreate proprietary weapon models, skins, sounds, animations, or branded UI from another game.

## NPCs and crowds
- Separate perception, decision-making, navigation, animation, and combat logic.
- Use behavior trees, state machines, utility AI, or navigation systems with explicit performance limits.
- Add believable variation without making NPC behavior unpredictable or unfair.
- Pool and simplify distant agents; use LOD animation and simulation budgets.

## Validation checklist
- [ ] No foot sliding or visible ground penetration in common locomotion.
- [ ] Hands contact props and weapons correctly.
- [ ] Transitions do not pop or snap.
- [ ] Facial animation matches dialogue timing when used.
- [ ] Cloth/hair simulation remains stable and has fallback behavior.
- [ ] NPCs navigate obstacles and recover from stuck states.
- [ ] Combat effects preserve gameplay readability.
- [ ] Animation cost is profiled with expected crowd density.
