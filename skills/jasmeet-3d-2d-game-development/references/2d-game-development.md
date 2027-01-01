# 2D Game Development Playbook

## Start with the game loop

Write down:
- Player goal and win/lose conditions.
- Main actions available to the player.
- Obstacles, enemies, and rewards.
- How a level starts, progresses, and ends.
- What makes the game fun or distinct.

Build one playable loop before adding menus, many levels, or optional systems.

## Technical planning

Choose an engine based on the target platform, team experience, licensing, export needs, and performance. Do not select an engine only because it is popular.

Plan the following systems:
- Input mapping for keyboard, controller, and touch as needed.
- Player movement and state transitions.
- Collision layers and physics behavior.
- Camera bounds, smoothing, and screen scaling.
- Scene/level loading and transitions.
- UI, pause, settings, and accessibility.
- Audio buses, sound effects, and music controls.
- Save data and progression.

## Art and animation

- Choose a consistent pixel, vector, or raster art direction.
- Define sprite sizes, pivots, frame rates, and animation names.
- Use clear states such as idle, run, jump, attack, hurt, and defeat.
- Keep hitboxes aligned with gameplay rather than visual decoration.
- Track source and license for every external asset.

## Mobile considerations

- Use touch controls with comfortable hit areas.
- Support different aspect ratios and safe areas.
- Avoid tiny text and essential controls near screen edges.
- Test on the actual target device when possible.
- Profile memory, loading, battery use, and frame rate.

## Verification checklist

- [ ] Player movement feels predictable.
- [ ] Collisions behave consistently.
- [ ] Camera does not reveal unintended areas.
- [ ] Scene transitions do not lose important state.
- [ ] Pause and restart work.
- [ ] Audio can be controlled.
- [ ] Save/load behavior is tested if included.
- [ ] Performance is checked on target hardware.

## Delivery

Provide engine/version, project structure, required assets, setup steps, run/export steps, controls, tests, and known limitations.
