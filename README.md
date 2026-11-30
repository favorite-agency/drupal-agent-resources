# Drupal Agent Resources

`drupal-expert` is an MIT-licensed skill for building and maintaining Drupal 11.4+ sites. This repository is Favorite Agency’s hard fork of [madsnorgaard/drupal-agent-resources](https://github.com/madsnorgaard/drupal-agent-resources).

## Features

- Controller route attributes and YAML fallbacks for older Drupal versions
- PSR-4 namespaces and Drupal class discovery
- Object-oriented hooks, entity bundle classes, dependency injection, and typed configuration
- Route access, cacheability, and kernel testing

## Installation

### CLI

Run the Skills CLI from your Drupal project root with Node.js 22.20 or later. [Skills CLI docs](https://github.com/vercel-labs/skills#install-a-skill)

**Claude Code**

```bash
npx skills add favorite-agency/drupal-agent-resources --skill drupal-expert --agent claude-code
```

**Codex**

```bash
npx skills add favorite-agency/drupal-agent-resources --skill drupal-expert --agent codex
```

Add `-g` to either command to install for your user account across projects.

### Manual

Clone this repository and locate the [`drupal-expert` folder](.claude/skills/drupal-expert/). For web uploads, zip the folder so the archive contains `drupal-expert/SKILL.md`.

- In **Claude Code**, copy the folder into your Drupal project’s `.claude/skills/` directory, then run `/drupal-expert`. [Claude Code docs](https://code.claude.com/docs/en/skills)
- In **Claude**, open **Customize → Skills → + → Create skill → Upload a skill** and select the ZIP. [Claude Help Center](https://support.claude.com/en/articles/12512180-use-skills-in-claude)
- In **ChatGPT**, open **Plugins → Skills → Add → Upload from your computer** and select the ZIP. [OpenAI Help Center](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)
