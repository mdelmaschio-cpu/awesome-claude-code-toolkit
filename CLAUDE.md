# CLAUDE.md — awesome-claude-code-toolkit

This file provides guidance to AI assistants working in this repository.

## Project Overview

**Claude Code Toolkit** is a curated collection of 850+ files covering every extension layer of Claude Code: 135 agents, 35 curated skills (+ 400,000 via SkillKit), 42 slash commands, 176+ plugins, 20 hooks, 15 rules, 7 templates, 15 MCP configs, and 26 companion app references. It functions both as an installable Claude Code plugin marketplace and as an awesome-list reference.

- **No build step** — all content is Markdown, JSON, and shell scripts
- **Install**: `/plugin marketplace add rohitg00/awesome-claude-code-toolkit`
- **License**: Apache-2.0

## Repository Layout

```
awesome-claude-code-toolkit/
├── agents/                   # 135 agent Markdown files, organized by domain
│   ├── business-product/
│   ├── core-development/
│   ├── data-ai/
│   ├── developer-experience/
│   ├── infrastructure/
│   ├── language-experts/
│   ├── orchestration/
│   ├── quality-assurance/
│   ├── research-analysis/
│   └── specialized-domains/
├── skills/                   # 35+ curated skill packages (each is a directory with SKILL.md)
├── commands/                 # 42 slash command Markdown files, organized by category
│   ├── architecture/
│   ├── devops/
│   ├── documentation/
│   ├── git/
│   ├── refactoring/
│   ├── security/
│   ├── testing/
│   └── workflow/
├── hooks/
│   ├── hooks.json            # Hook registry (20 entries)
│   └── scripts/              # Hook shell scripts
├── rules/                    # 15 always-on rule files (Markdown)
├── templates/
│   ├── claude-md/            # CLAUDE.md starter templates
│   └── project-starters/     # Boilerplate project structures
├── mcp-configs/              # 15 MCP server configuration JSON files
├── plugins/                  # 176+ plugin subdirectories with plugin.json manifests
├── contexts/                 # 5 context files for priming Claude
├── examples/                 # Example usage scenarios
├── setup/
│   └── install.sh            # One-liner installer
├── CONTRIBUTING.md
└── README.md
```

## Content Conventions

### Agents (`agents/<category>/<name>.md`)

Each agent file is a Markdown document defining:
- Role, responsibilities, and persona
- Tool access scope
- When to invoke and when not to
- Handoff patterns to other agents

Naming: `kebab-case.md` matching the agent's function (e.g., `code-reviewer.md`, `security-auditor.md`).

### Skills (`skills/<name>/`)

Each skill directory contains:
- `SKILL.md` — frontmatter (`name`, `description`) + instructions
- Optional `scripts/`, `references/`, `examples/` subdirectories

Skills follow the [Agent Skills open standard](https://agentskills.io). The `description` field drives invocation — optimize it for trigger-phrase discoverability, not readability.

### Commands (`commands/<category>/<name>.md`)

Slash command Markdown files. Each file's content becomes the command body when invoked as `/<name>`. File name = command name (kebab-case).

### Hooks (`hooks/scripts/`, `hooks/hooks.json`)

- `hooks.json` is the registry — update it when adding a hook script
- Scripts are plain shell (bash/sh) targeting Claude Code's hook events (PreToolUse, PostToolUse, SessionStart, etc.)
- Hooks must be idempotent

### Plugins (`plugins/<name>/`)

Each plugin directory needs a `.claude-plugin/plugin.json` manifest. Plugin content (skills, agents, commands) follows the same conventions as the top-level directories.

### Rules (`rules/<name>.md`)

Always-on Markdown files that govern every Claude response when loaded. Rules should be narrow and declarative — one rule per concern.

### MCP Configs (`mcp-configs/<name>.json`)

Standard MCP server configuration JSON compatible with Claude Code's `.mcp.json` format.

## Contributing

1. **Fork** → create a feature branch
2. Place new content in the correct directory with the appropriate file format
3. Update the README table for any new item added to a category
4. Open a PR with a clear description of what you're adding and why it's useful
5. No generated attribution footers in files; keep descriptions factual and concise

### File Naming Rules

| Type | Format | Example |
|------|--------|---------|
| Agent | `kebab-case.md` | `code-reviewer.md` |
| Command | `kebab-case.md` (matches slash name) | `git-commit.md` |
| Skill | directory in `kebab-case` | `skills/deep-research/` |
| Rule | `kebab-case.md` | `no-hallucination.md` |
| Hook script | `kebab-case.sh` | `pre-commit-lint.sh` |

## Installation

```bash
# Via Claude Code plugin marketplace (recommended)
/plugin marketplace add rohitg00/awesome-claude-code-toolkit

# Manual clone
git clone https://github.com/rohitg00/awesome-claude-code-toolkit.git ~/.claude/plugins/claude-code-toolkit

# One-liner
curl -fsSL https://raw.githubusercontent.com/rohitg00/awesome-claude-code-toolkit/main/setup/install.sh | bash
```

## Key Conventions

- **Single-purpose files** — each agent/command/rule should do one thing; split if it starts handling multiple concerns
- **No build artifacts** — do not commit generated files; all content is human-authored Markdown/JSON/shell
- **README table parity** — every item in every category must have a corresponding README entry; drift fails review
- **Descriptions are invocations** — agent and skill `description` fields are the primary mechanism for model selection; write them for machines, not humans
- **Hooks must handle failure gracefully** — hooks should exit 0 on non-critical errors to avoid blocking the user's session
