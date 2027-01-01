# Jasmeet 3D / 2D Game Development

AI-assisted toolkit and skill framework for creating 2D and 3D games.

> **Status:** Early-stage project. The repository contains reusable guidance and templates; it does not claim to be a finished game engine or a one-click AAA game generator.

## Vision

Provide reusable workflows for developers and AI coding agents to plan, build, test, and optimize games—from 2D prototypes to detailed 3D worlds and high-fidelity playable slices.

## Project areas

- **2D games:** sprites, tilemaps, UI, camera systems, animation, and gameplay logic.
- **3D games:** meshes, scenes, materials, lighting, cameras, physics, and level design.
- **AAA-style visuals:** PBR materials, high-detail geometry, lighting, reflections, shadows, atmosphere, and rendering workflows.
- **Characters:** rigging, locomotion, facial animation, cloth/hair, and animation polish.
- **Worlds and vehicles:** modular environments, streaming, terrain, weather, vehicles, traffic, and encounter spaces.
- **Gameplay:** controls, inventory, NPC AI, audio, combat feedback, and multiplayer architecture.
- **Quality:** debugging, profiling, optimization, accessibility, and testing.

## AI-agent automation

See [AI Agent Automation](docs/AI-AGENT-AUTOMATION.md) for the planned agent workflow, build/test automation, integrations, and safety checkpoints.

## AI-agent compatibility

The goal is to support reusable instructions that can be adapted for GitHub Copilot, Cursor, Claude Code, and other agents that read repository files. Each agent may require its own adapter and compatibility testing; support is not automatic.

## Included AI skill

The repository includes the **Jasmeet-3D-2D-Game-Development** Agent Skill, version **1.1.0**.

- [Main skill instructions](skills/jasmeet-3d-2d-game-development/SKILL.md)
- [Skill package guide](skills/jasmeet-3d-2d-game-development/README.md)
- [AAA realism and rendering](skills/jasmeet-3d-2d-game-development/references/aaa-realism-rendering.md)
- [Characters and animation](skills/jasmeet-3d-2d-game-development/references/characters-animation.md)
- [World building and vehicles](skills/jasmeet-3d-2d-game-development/references/world-building-vehicles.md)
- [Performance and hardware budgets](skills/jasmeet-3d-2d-game-development/references/performance-hardware-budgets.md)
- [Graphics quality checklist](skills/jasmeet-3d-2d-game-development/templates/graphics-quality-checklist.md)
- [AAA-style vertical slice plan](skills/jasmeet-3d-2d-game-development/examples/vertical-slice-plan.md)

The skill is designed for compatible AI coding agents that support the Agent Skills folder convention. It does not automatically install into every AI product; follow the host agent's installation and permissions requirements.

## Getting started

1. Clone this repository.
2. Choose your game engine and AI agent.
3. Read the relevant workflow documentation.
4. Start with a small task and test the result in your development environment.

## AAA-style quality approach

For high-fidelity projects, begin with a polished vertical slice instead of a huge open world. Choose Unreal Engine 5, Unity HDRP, or a more suitable pipeline based on target hardware and team needs. Validate art direction, original assets, PBR materials, lighting, animation, streaming, performance, and gameplay readability on actual target devices.

Nanite, Lumen, Virtual Shadow Maps, World Partition, ray tracing, and volumetrics are tools—not automatic quality switches. A prompt or skill cannot guarantee GTA 6 / Call of Duty-level output; comparable ambition requires skilled production, original assets, iteration, and substantial testing.

## Planned repository structure

```text
docs/       Guides for 2D, 3D, rendering, and integrations
skills/     Reusable AI-agent workflows
templates/  Starter project and prompt templates
tools/      Helper scripts and utilities
examples/   Demonstrations and sample projects
```

## Large models and assets

Large models and assets should be downloaded separately when needed, not added as filler just to increase repository size. Record each asset's source, version, license, and usage restrictions. Check licenses before using assets in public or commercial projects.

## Security and intellectual property

- Never commit API keys, access tokens, passwords, or private credentials.
- Do not upload private photos or personal documents to this public repository.
- Keep secrets in local environment variables or a secure secret manager.
- Create original characters, maps, logos, UI, missions, sounds, and assets.
- Do not copy proprietary GTA, Call of Duty, or other commercial-game assets, code, maps, characters, audio, or branding.
- Review third-party code, plugins, and asset licenses before use.

## Contributing

Contributions are welcome. Document engine versions, dependencies, setup steps, and licenses for contributed assets.

## License

No license has been selected yet. Until a license is added, do not assume the contents are licensed for reuse or redistribution.

---

Maintainer: Jasmeet  
Repository: https://github.com/jasmeetverma57-crypto/Jasmeet-3D-2D-Game-Development
