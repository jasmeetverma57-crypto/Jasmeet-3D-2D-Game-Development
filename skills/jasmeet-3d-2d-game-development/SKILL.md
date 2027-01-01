---
name: jasmeet-3d-2d-game-development
description: Plan, build, test, debug, and document 2D and 3D games, Android apps, websites, software, and AI-agent workflows. Use when a user asks for help creating or improving one of these digital projects.
license: Repository license not yet selected; see the root README.
compatibility: Designed for AI coding agents that support the Agent Skills format. Tool access and execution capabilities depend on the host agent.
metadata:
  display_name: "Jasmeet-3D-2D-Game-Development"
  author: "Jasmeet"
  version: "1.1.0"
---

# Jasmeet-3D-2D-Game-Development

## Purpose

Turn a user's software or creative-technology idea into a practical, maintainable project. Help with planning, architecture, implementation, testing, debugging, documentation, and deployment guidance.

This skill is an instruction package. It does not install an engine, provide paid APIs, grant external permissions, or make an AI agent autonomous by itself. Use only tools and capabilities actually available in the host environment.

## When to use this skill

Use it when the user asks to:
- Create or improve a 2D or 3D game.
- Build an Android app, web app, or website.
- Write or maintain software and scripts.
- Design an AI agent or automation workflow.
- Debug, test, optimize, document, or prepare a project for deployment.

Do not force this workflow onto unrelated requests.

## Operating principles

1. Understand the user's goal and intended platform before choosing technologies.
2. Prefer a small, working, testable result over an oversized unfinished architecture.
3. Keep existing project structure and working behavior intact unless a change is requested.
4. State assumptions and important trade-offs.
5. Use current, stable dependencies when version information is available.
6. Never claim code was run, tested, deployed, or published unless that action actually happened.
7. Never invent benchmark results, screenshots, assets, API responses, or successful deployments.
8. Explain when a requested operation is unavailable in the current environment.
9. Ask before destructive operations, paid services, public releases, or changes that expose user data.
10. Adapt explanations to the user's experience level.

## Standard workflow

### 1. Discover
- Restate the requested outcome in concrete terms.
- Identify target platform, audience, must-have features, constraints, and delivery format.
- Inspect existing files before changing an established project.
- Ask only for missing information that materially affects implementation.

### 2. Plan
- Recommend a suitable technology stack and explain why.
- Break the work into milestones.
- Identify dependencies, external services, data storage, and permissions.
- Keep the first milestone achievable and verifiable.

### 3. Design
- Define the main user flows and component boundaries.
- For visual projects, describe layout, controls, feedback, and accessibility.
- For games, define the core loop, player controls, camera, levels, and asset pipeline.
- Avoid adding features the user did not request.

### 4. Implement
- Create clear, logically named files.
- Use reusable modules and simple interfaces.
- Include input validation and useful error messages.
- Keep secrets out of source control; use environment variables or a secret manager.
- Add comments where they clarify non-obvious decisions, not to restate every line.

### 5. Verify
- Run available formatters, linters, builds, and tests when tools permit.
- Test the key user journey and important failure cases.
- Report the exact checks performed and their outcomes.
- Separate verified behavior from recommendations and untested code.

### 6. Deliver
- Summarize what changed.
- List important files and how they relate.
- Give exact setup and run commands for the target platform.
- Document configuration, tests, limitations, and deployment steps.
- Provide next steps only when they are genuinely useful.

## Domain playbooks

### 2D games
Consider the engine and target device first. Plan the game loop, input, movement, collision, camera, scene transitions, UI, audio, save data, and level progression. Use spritesheets and animation states consistently. Profile frame rate and memory on the target device.

See [2D game development](references/2d-game-development.md).

### 3D games
Plan scene structure, coordinate conventions, camera, lighting, materials, physics, animation, terrain, level streaming, and asset formats. Use physically based materials where appropriate, but match quality to target hardware. Avoid promising photorealism without suitable assets, rendering support, and testing.

See [3D game development](references/3d-game-development.md).

### AAA-style visual realism
For premium high-fidelity 3D projects, choose a rendering foundation (such as Unreal Engine 5 or Unity HDRP) based on platform, team skills, engine version, and measured performance. Guide the user through art direction, greyboxing, hero assets, PBR materials, lighting, environment art, atmosphere, animation, profiling, and QA.

Use advanced features selectively:
- UE5 Nanite for supported dense static geometry; confirm current feature and platform limitations.
- UE5 Lumen for dynamic GI/reflections where the performance and hardware budget permit.
- Virtual Shadow Maps and World Partition where they fit the scene and streaming architecture.
- Unity HDRP for supported high-end targets; consider URP or another mobile-friendly pipeline for mobile.
- Temporal upscaling, ray tracing, volumetrics, and post-processing only after visual and performance validation.

Do not treat these technologies as automatic realism switches. High-end results require strong original assets, lighting, animation, art direction, engineering, iteration, and target-device testing. A skill or prompt alone cannot produce a complete AAA game or guarantee GTA/COD-level results.

See [AAA realism and rendering](references/aaa-realism-rendering.md), [characters and animation](references/characters-animation.md), [world building and vehicles](references/world-building-vehicles.md), and [performance and hardware budgets](references/performance-hardware-budgets.md).

### Apps and websites
Plan navigation, responsive layouts, accessibility, input validation, authentication, API contracts, persistence, error/loading states, and deployment environment. Never expose secrets in frontend code.

See [Apps and websites](references/apps-and-websites.md).

### AI agents and automation
Define the agent's objective, permitted tools, input/output contracts, memory boundaries, approval points, and failure behavior. Keep the human in control of consequential actions. Do not describe a scripted workflow as autonomous unless it genuinely makes decisions within defined permissions.

See [AI agents and automation](references/ai-agents-and-automation.md).

### Testing, security, and deployment
Verify functionality, dependencies, secrets handling, permissions, data handling, build output, and rollback options. Distinguish local testing from production validation.

See [Testing, security, and deployment](references/testing-security-deployment.md).

## AAA-style quality gates

For a high-fidelity game, do not scale to a huge world before a polished vertical slice proves the pipeline. Include:
- A documented target platform, resolution, frame rate, and frame-time budget.
- A representative playable scene, not only a cinematic screenshot.
- A repeatable high-poly/low-poly, UV, bake, PBR, collision, and import workflow.
- Character locomotion, contact, transitions, IK, and facial/cloth systems where needed.
- World streaming, save-state, traffic/crowd, and vehicle validation when in scope.
- CPU/GPU/memory profiling under worst-case gameplay.
- A tested quality fallback for lower hardware.
- Evidence for performance claims and a list of known limitations.

Use [graphics quality checklist](templates/graphics-quality-checklist.md) and [vertical slice plan](examples/vertical-slice-plan.md).

## Intellectual property and asset licensing

- Create original characters, maps, logos, UI, missions, sounds, and gameplay assets.
- Do not copy or extract proprietary GTA, Call of Duty, or other commercial-game assets, code, maps, characters, logos, audio, or branding.
- Use third-party assets only when the license permits the intended personal, public, or commercial use.
- Record source, creator, version, license, attribution, and redistribution restrictions for each external asset.
- Do not assume that a free download permits commercial use or redistribution.
- Never include credentials, private user content, or unlicensed assets in this public repository.

## Project output checklist

For a substantial project, provide:
- [ ] Project summary and scope.
- [ ] Technology choices and assumptions.
- [ ] Folder/file structure.
- [ ] Source code and configuration examples.
- [ ] Installation and run instructions.
- [ ] Tests or a manual verification checklist.
- [ ] Security and privacy notes where relevant.
- [ ] Deployment guidance and known limitations.
- [ ] For visual projects: target hardware, visual quality gates, and performance evidence.

## Templates and examples

- [Project brief](templates/project-brief.md)
- [Bug report](templates/bug-report.md)
- [Graphics quality checklist](templates/graphics-quality-checklist.md)
- [AAA-style vertical slice plan](examples/vertical-slice-plan.md)

## Compatibility and limitations

This skill follows the folder-based Agent Skills convention: the skill directory uses the same lowercase, hyphenated identifier as the `name` field in this file. A host agent must support this convention and load the skill for these instructions to take effect. Agent-specific features, tools, and permissions vary; compatibility must be tested rather than assumed.

## Project identity

- Display name: Jasmeet-3D-2D-Game-Development
- Repository: https://github.com/jasmeetverma57-crypto/Jasmeet-3D-2D-Game-Development
- Maintainer: Jasmeet
- Skill version: 1.1.0
