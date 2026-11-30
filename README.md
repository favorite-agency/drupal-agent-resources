# Drupal Agent Resources

Reusable agent resources for Drupal 11.4+ site development with DDEV or Docker. This is the Favorite Agency fork of [Mads Nørgaard’s Drupal Agent Resources](https://github.com/madsnorgaard/drupal-agent-resources).

Built on the [agent-resources](https://github.com/kasperjunge/agent-resources) package manager by Kasper Junge.

## Vision

Drupal is one of the most mature and well-structured open-source CMS platforms, with over two decades of established APIs, coding standards, and architectural patterns. This maturity makes it exceptionally well-suited for AI-assisted development - the conventions are well-documented, the APIs are consistent, and best practices are clearly defined.

This project aims to set a high standard for how AI coding agents interact with Drupal, by encoding deep Drupal expertise into reusable resources that guide agents toward correct, secure, and maintainable code from the start. See the [ROADMAP.md](ROADMAP.md) for planned resources covering Drupal 11 upgrades, PHP 8.4 compatibility, testing, and more.

## Installation

Install skills with `agr` from your project directory. These commands were verified with `agr` 0.8.4.

```bash
uv tool install agr

agr add favorite-agency/drupal-agent-resources/drupal-expert
agr add favorite-agency/drupal-agent-resources/drupal-security
agr add favorite-agency/drupal-agent-resources/drupal-migration
agr add favorite-agency/drupal-agent-resources/drupal-commerce-9-to-10
agr add favorite-agency/drupal-agent-resources/ddev-expert
agr add favorite-agency/drupal-agent-resources/docker-local

agr list
agr upgrade drupal-expert
```

For Claude Code agents and slash commands, copy the files you want into the corresponding project directories. Run these commands from your project root and choose a clone directory outside the project.

```bash
git clone https://github.com/favorite-agency/drupal-agent-resources.git ../drupal-agent-resources
mkdir -p .claude/agents .claude/commands
cp -i ../drupal-agent-resources/.claude/agents/drupal-reviewer.md .claude/agents/
cp -i ../drupal-agent-resources/.claude/commands/module-scaffold.md .claude/commands/
```

Use the same copy step for the other commands listed below. See the [agr documentation](https://computerlovetech.github.io/agr/docs/) for skill installation and tool configuration.

## Linux/WSL Installation

If you're on Linux or WSL and don't have pip installed, follow these steps first:

### Prerequisites

For Ubuntu/Debian-based systems (including WSL):

```bash
# Update package list
sudo apt update

# Install Python 3 and pip
sudo apt install -y python3 python3-pip python3-venv

# Verify installation
python3 --version
pip3 --version
```

For other distributions:
- **Fedora/RHEL**: `sudo dnf install python3 python3-pip`
- **Arch**: `sudo pacman -S python python-pip`

### Install uv (Universal Package Manager)

```bash
# Option 1: Using pip (recommended for WSL/Linux)
pip3 install --user uv

# Option 2: Using curl
curl -LsSf https://astral.sh/uv/install.sh | sh

# Verify installation
uv --version
```

If `uv` command is not found, add to PATH:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Install agr

```bash
# Install the agr CLI tool
uv tool install agr

# Verify installation
agr --version

# If agr command not found, ensure .local/bin is in PATH:
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### WSL-Specific Notes

- **Path translation**: File paths in WSL use `/mnt/c/` for Windows drives
- **Line endings**: Ensure git is configured for Unix line endings:
  ```bash
  git config --global core.autocrlf input
  ```
- **Performance**: For best performance, work within the WSL filesystem (`~/projects/`) rather than `/mnt/c/`

### Troubleshooting

**"Command not found: agr"**
- Ensure `~/.local/bin` is in your PATH
- Check installation: `uv tool list`
- Reinstall: `uv tool uninstall agr && uv tool install agr`

**"Permission denied" errors**
- Don't use sudo with pip/uv user installs
- Check file permissions: `ls -la ~/.local/bin/agr`

**Resources not loading in Claude Code**
- Verify installation: `agr list`
- Check resource location: `ls -la ~/.claude/`
- Restart Claude Code after installing new resources

## Philosophy

**Research before building.** These resources emphasize checking drupal.org for existing contrib modules before writing custom code. Maintainable Drupal sites minimize custom code.

## Available Resources

### Skills

| Skill | Description |
|-------|-------------|
| `drupal-expert` | Drupal 11.4+ development with version-aware guidance for older projects |
| `drupal-security` | Security expertise - auto-warns about XSS, SQL injection, access bypass while coding |
| `drupal-migration` | Migration expertise - D7-to-D10, CSV imports, custom source/process plugins |
| `drupal-commerce-9-to-10` | Commerce D9→D10 upgrades - runbook, Commerce/Stripe blocker recipes, schema recovery |
| `ddev-expert` | DDEV local development - commands, Xdebug, custom services, performance tuning |
| `docker-local` | Custom Docker Compose patterns for non-DDEV projects |

### Agents

| Agent | Description |
|-------|-------------|
| `drupal-reviewer` | Code review for Drupal - security, standards, performance, DI compliance |

### Commands

| Command | Usage | Description |
|---------|-------|-------------|
| `/drush-check` | `/drush-check` | Run health checks on a Drupal site |
| `/module-scaffold` | `/module-scaffold [name]` | Generate a new module with best-practice structure |
| `/config-export` | `/config-export` | Export Drupal configuration with review workflow |
| `/security-audit` | `/security-audit [path]` | Audit site for security vulnerabilities |
| `/performance-check` | `/performance-check [path]` | Analyze caching, queries, and optimization opportunities |

## Usage Examples

The `drupal-expert` skill covers controller attributes, PSR-4 class discovery, dependency injection, hooks, configuration, cacheability, and testing.

After installing the `drupal-reviewer` agent, Claude uses it to review your code for security issues, coding standards violations, and performance problems.

Commands are invoked with a slash:
```
/module-scaffold my_custom_module
/security-audit modules/custom/
```

## Target environment

New site work defaults to Drupal 11.4+, with PHP 8.3 as the 11.4 minimum and PHP 8.4 recommended. The resources use the project's Composer constraints, lockfile, and PHP platform to choose compatible patterns. For example, a controller can use Symfony’s `#[Route]` on 11.4+ and a YAML route when the module must also run on older core. Config form routes continue to use YAML. [PHP requirements](https://www.drupal.org/docs/getting-started/system-requirements/php-requirements) · [Controller routing change record](https://www.drupal.org/node/3324758)

Examples follow Drupal coding standards, use case-exact PSR-4 namespaces and discovery paths, and favor constructor injection, supported attributes, and typed configuration.

## Contributing

Add new resources by creating files in:

- `.claude/skills/<skill-name>/SKILL.md` - For skills
- `.claude/agents/<agent-name>.md` - For agents
- `.claude/commands/<command-name>.md` - For slash commands

Once changes land on the default branch, skills are available via `agr add` and Claude Code agents and commands are available to copy.

## Versioning & Releases

This project follows [Semantic Versioning](https://semver.org/). See [VERSIONING.md](VERSIONING.md) for the full versioning strategy, release process, and quality standards. See [CHANGELOG.md](CHANGELOG.md) for a history of all changes.

## License

MIT

## Author

Mads Nørgaard, senior developer and DevOps engineer (Drupal, Nuxt). [madsnorgaard.net](https://madsnorgaard.net)
