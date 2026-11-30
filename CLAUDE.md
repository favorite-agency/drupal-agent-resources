# Drupal Agent Resources - Development Guidelines

This repository contains reusable Claude Code resources for Drupal development. When working in this repo, follow these guidelines.

## Repository Structure

```
.claude/
├── skills/<name>/SKILL.md    # Expertise areas (auto-activated)
├── commands/<name>.md         # Slash commands (/command-name)
└── agents/<name>.md           # Specialized subagents
```

## Creating Resources

### Skills
- File: `.claude/skills/<skill-name>/SKILL.md`
- Purpose: Domain expertise that activates automatically based on context
- Frontmatter: `name`, `description`

### Commands
- File: `.claude/commands/<command-name>.md`
- Purpose: User-invoked workflows via `/command-name`
- Frontmatter: `name`, `description`, optional `arguments`

### Agents
- File: `.claude/agents/<agent-name>.md`
- Purpose: Specialized subagents for delegation
- Frontmatter: `name`, `description`, `tools`, optional `model`

## Code examples

- Default new site guidance to Drupal 11.4+ and PHP 8.3 syntax. Record the minimum Drupal version when an example uses a version-specific API.
- Match the case-sensitive PSR-4 path and extension namespace. Verify discovery via Drupal's router, plugin manager, hook system, or container as appropriate.
- Use controller route attributes for 11.4+ examples and YAML for config form routes and older-core fallbacks. Use plugin attributes where supported.
- Prefer constructor injection, typed configuration schema, and cacheable output and access results.

Check existing project code, core features, and contributed extensions before proposing new custom code.

## Testing changes

1. Run the validation workflow checks for YAML frontmatter and Markdown.
2. Lint changed code examples. Verify behavior in Drupal for examples that depend on discovery, access, or configuration.
3. Install the changed skill in a disposable project. For agents and commands, verify the documented Claude Code file locations.

## Naming Conventions

- Skill names: `domain-expert` pattern (e.g., `drupal-expert`)
- Command names: `action-noun` pattern (e.g., `module-scaffold`)
- Agent names: `domain-reviewer` pattern (e.g., `drupal-reviewer`)

## Installation

Install the expert skill with `agr add favorite-agency/drupal-agent-resources/drupal-expert` or follow the [README installation steps](README.md#installation). To install a Claude Code agent or slash command, copy its Markdown file from `.claude/agents/` or `.claude/commands/` into the matching directory in your project.
