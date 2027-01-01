# Open Worlds, Vehicles, and Shooter-Level Environments

## World design
- Start with a world brief: geography, districts/biomes, traversal modes, mission types, player scale, and visual references.
- Block out routes, landmarks, cover, verticality, combat arenas, interiors, and safe spaces before detailed art.
- Use modular kits with consistent dimensions, pivots, snapping, collision, and material rules.
- Create a clear landmark hierarchy so players can orient themselves without constant UI markers.
- Use World Partition or the engine's equivalent streaming system for large worlds; plan cells, data layers, HLODs, persistent state, and streaming sources.
- Hand-author important missions and landmarks; use procedural generation for supporting variation, not for every authored moment.

## Vehicles
- Define handling goals before tuning: arcade, simulation, or hybrid.
- Build separate systems for suspension, tire contact, drivetrain, steering, braking, damage, camera, audio, and VFX.
- Use simplified collision and physics proxies where detailed meshes are too expensive.
- Test handling on slopes, curbs, wet surfaces, collisions, and at different frame rates.
- Use LODs, interior visibility rules, wheel animation, reflection strategy, and texture streaming.
- Do not claim realistic vehicle physics without testing against measurable handling criteria.

## Environment simulation
- Weather should be a stateful system: transitions, wind direction, precipitation, wetness, puddles, visibility, audio, and gameplay impacts.
- Traffic/crowds need spawn/despawn rules, collision safety, navigation, pooling, and density controls.
- Water, smoke, fire, debris, and destruction should have quality tiers and gameplay-safe fallbacks.
- Make environmental effects support story and navigation rather than just consume GPU time.

## Shooter encounter spaces
- Define engagement distances, cover types, flanking routes, spawn safety, sightlines, and readable silhouettes.
- Check visibility at each quality preset and on different display sizes.
- Ensure cover collision matches visible geometry.
- Avoid spawning enemies in direct view or inside collision; test encounter pacing and difficulty.
- Multiplayer spaces require fairness checks for line-of-sight, spawn points, network latency, and exploit paths.

## Streaming and save-state checks
- [ ] No critical asset pop-in during normal traversal.
- [ ] Player cannot fall through unloaded or missing collision.
- [ ] Mission-critical actors persist or respawn correctly after streaming.
- [ ] Save/load restores player, mission, vehicle, and world state safely.
- [ ] Fast travel and high-speed movement do not expose streaming gaps.
- [ ] Memory remains within the target platform budget.
