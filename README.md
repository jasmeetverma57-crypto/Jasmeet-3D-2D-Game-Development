# Jasmeet 3D / 2D Game Development

AI-assisted toolkit and skill framework for creating 2D and 3D games.

> **Status:** Early-stage project. The features below are planned capabilities, not claims that every feature is already implemented.

## Vision

Provide reusable workflows and instructions for developers and AI coding agents to plan, build, test, and optimize games—from 2D prototypes to detailed 3D worlds.

## Planned features

- **2D games:** sprites, tilemaps, UI, camera systems, animation, and gameplay logic.
- **3D games:** meshes, scenes, materials, lighting, cameras, and level design.
- **Realistic visuals:** PBR materials, texture workflows, environment lighting, and rendering guidance.
- **Characters:** rigging, animation, facial animation, and lip-sync workflows.
- **World effects:** terrain, water, sky, weather, particles, fire, and smoke.
- **Gameplay:** physics, controls, inventory, AI NPCs, audio, and multiplayer architecture.
- **Asset pipeline:** workflows for GLB/glTF, FBX, OBJ, and USDZ where supported by the chosen tools.
- **Quality:** debugging, profiling, optimization, accessibility, and testing.

## AI-agent automation

See [AI Agent Automation](docs/AI-AGENT-AUTOMATION.md) for the planned agent workflow, build/test automation, integrations, and safety checkpoints.

## AI-agent compatibility

The goal is to support reusable instructions that can be adapted for GitHub Copilot, Cursor, Claude Code, and other agents that read repository files. Each agent may require its own adapter and compatibility testing; support is not automatic.

## Included AI skill

The repository includes the **Jasmeet-3D-2D-Game-Development** Agent Skill.

- Main skill instructions: [SKILL.md](skills/jasmeet-3d-2d-game-development/SKILL.md)
- Skill package guide: [Skill README](skills/jasmeet-3d-2d-game-development/README.md)
- Supporting playbooks: 2D games, 3D games, apps and websites, AI agents, testing, security, and deployment.
- Reusable templates: project brief and bug report.

The skill is designed for compatible AI coding agents that support the Agent Skills folder convention. It does not automatically install into every AI product; follow the host agent's installation and permissions requirements.

## Getting started

1. Clone this repository.
2. Choose your game engine and AI agent.
3. Read the relevant workflow documentation.
4. Start with a small task and test the result in your development environment.

Engine-specific setup instructions and working examples will be added as the project develops.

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

## Security

- Never commit API keys, access tokens, passwords, or private credentials.
- Do not upload private photos or personal documents to this public repository.
- Keep secrets in local environment variables or a secure secret manager.
- Review third-party code, plugins, and assets before using them.

## Contributing

Contributions are welcome. Document engine versions, dependencies, setup steps, and licenses for contributed assets.

## License

No license has been selected yet. Until a license is added, do not assume the contents are licensed for reuse or redistribution.

---

Maintainer: Jasmeet  
Repository: https://github.com/jasmeetverma57-crypto/Jasmeet-3D-2D-Game-Development
