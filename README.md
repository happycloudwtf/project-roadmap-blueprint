# Project Roadmap Blueprint

An independent, portable [Agent Skill](https://agentskills.io/specification) for creating and maintaining a living project roadmap during AI-assisted software work.

## What it does

- creates a roadmap or adopts the project's existing planning source of truth;
- organizes work into sections, categories, subcategories, milestones, tasks, and subtasks;
- places requests intelligently when the user says “добавь в план” or “add this to the roadmap”;
- opens, prioritizes, blocks, defers, reopens, and closes tasks with explicit evidence;
- keeps the roadmap synchronized with implementation, documentation, decisions, and repository state;
- identifies what should happen first and leaves one concrete next action for handoff or context recovery;
- coordinates specialized Blueprint Skills without requiring a specific tracker, language, framework, or runtime.

## Installation

From the project where you want to use the skill:

```bash
npx skills add happycloudwtf/project-roadmap-blueprint
```

Or copy [SKILL.md](SKILL.md) into the agent's documented skill directory. The skill is the planning and coordination layer; companion skills remain independently installable.

## Suggested project document

When a project has no equivalent planning source, the skill recommends a root `ROADMAP.md`. It does not create one automatically in every repository: first inspect existing plans, issues, task trackers, `PROJECT.md`, and instruction files. Keep detailed contracts in their authoritative documents and link them from roadmap items.

## Companion skills

Use the smallest relevant set. [Codebase](https://github.com/happycloudwtf/codebase-blueprint/blob/main/SKILL.md) handles structure and boundaries, [Feature](https://github.com/happycloudwtf/feature-blueprint/blob/main/SKILL.md) handles implementation slices, and [Documentation](https://github.com/happycloudwtf/documentation-blueprint/blob/main/SKILL.md) keeps context recoverable. For domain-specific work, consult [API Contract](https://github.com/happycloudwtf/api-contract-blueprint/blob/main/SKILL.md), [Data Model](https://github.com/happycloudwtf/data-model-blueprint/blob/main/SKILL.md), [Security](https://github.com/happycloudwtf/security-blueprint/blob/main/SKILL.md), [Configuration](https://github.com/happycloudwtf/configuration-blueprint/blob/main/SKILL.md), [Integration](https://github.com/happycloudwtf/integration-blueprint/blob/main/SKILL.md), [Workflow](https://github.com/happycloudwtf/workflow-blueprint/blob/main/SKILL.md), [Event Architecture](https://github.com/happycloudwtf/event-architecture-blueprint/blob/main/SKILL.md), [Observability](https://github.com/happycloudwtf/observability-blueprint/blob/main/SKILL.md), [UI Consistency](https://github.com/happycloudwtf/ui-consistency-blueprint/blob/main/SKILL.md), or [Product Structure](https://github.com/happycloudwtf/product-structure-blueprint/blob/main/SKILL.md). Links are navigation, not automatic loading or dependencies.

## License

MIT. See [LICENSE](LICENSE).
