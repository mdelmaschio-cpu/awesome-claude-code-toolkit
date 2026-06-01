# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

**awesome-claude-code-toolkit** is a curated toolkit for Claude Code: 135 agents, 35 curated skills (+400k via SkillKit), 42 commands, 176+ plugins, 20 hooks, 15 rules, 7 templates, 14 MCP configs, and more. It is primarily a **curated reference and installer** — most content is Markdown files and links to external repositories, not original application code.

There is no build system. Content is edited as Markdown and YAML files.

## Repository Layout

```
awesome-claude-code-toolkit/
├── .claude-plugin/
│   ├── marketplace.json          # Plugin marketplace manifest
│   └── plugin.json               # Plugin manifest for this repo itself
├── agents/                       # 135 agent definitions in YAML/Markdown
│   ├── business-product/         # Business analysts, PMs, marketers, etc.
│   ├── core-development/         # Fullstack, backend, frontend, API agents
│   ├── data-ai/                  # Data engineers, ML/AI engineers
│   ├── developer-experience/     # DevX, DX, tooling agents
│   ├── infrastructure/           # DevOps, cloud, platform agents
│   ├── language-experts/         # Language-specific agents (Python, Go, etc.)
│   ├── orchestration/            # Multi-agent orchestration patterns
│   ├── quality-assurance/        # QA, testing, security agents
│   ├── research-analysis/        # Research, analysis agents
│   └── specialized-domains/      # Domain-specific agents
├── commands/                     # 42 slash command definitions
├── contexts/                     # 5 context files (project types, etc.)
├── examples/                     # 3 worked examples
├── hooks/                        # 20 hook scripts
├── mcp-configs/                  # 14 MCP server configuration files
├── plugins/                      # 176+ curated plugin entries + local plugins
├── rules/                        # 15 rule files
├── setup/
│   └── install.sh                # One-liner installer
├── skills/                       # 35 curated + 28 community skills
├── templates/                    # 7 project templates
├── CONTRIBUTING.md
├── LICENSE                       # Apache-2.0
└── README.md
```

## Installation

```bash
# Plugin marketplace (recommended)
/plugin marketplace add rohitg00/awesome-claude-code-toolkit

# Manual clone
git clone https://github.com/rohitg00/awesome-claude-code-toolkit.git \
  ~/.claude/plugins/claude-code-toolkit

# One-liner
curl -fsSL https://raw.githubusercontent.com/rohitg00/awesome-claude-code-toolkit/main/setup/install.sh | bash
```

## Agent Categories

| Category | Count | Examples |
|----------|-------|---------|
| `business-product/` | 12 | business-analyst, product-manager, ux-researcher, legal-advisor |
| `core-development/` | 13 | fullstack-engineer, backend-developer, frontend-architect, api-designer |
| `data-ai/` | 5 | data-engineer, data-scientist, ai-engineer |
| `infrastructure/` | ~15 | devops, cloud-architect, platform-engineer |
| `quality-assurance/` | ~10 | qa-engineer, security-auditor, performance-tester |
| `orchestration/` | ~5 | multi-agent patterns |

## Key Conventions for Editing

### Adding a Plugin Entry

Plugin entries in `plugins/` are Markdown files or entries in `README.md`. Format:

```markdown
| [plugin-name](URL) | Short description (one line). |
```

Rules:
- Description must be concise (one line)
- Link must point to a public repository with documentation
- Include install instructions if the plugin has a non-standard install

### Adding an Agent

Agent files in `agents/<category>/` follow YAML or Markdown format with:
- `name` — agent identifier (kebab-case)
- `description` — what the agent does
- Role-specific instructions in the body

### Adding a Hook

Hook scripts in `hooks/` are Bash or Node.js scripts. They must:
- Be executable (`chmod +x`)
- Exit 0 on success, non-zero on error
- Be documented with a comment block at the top explaining what they do and when they fire

### Adding a Rule

Rule files in `rules/` are Markdown. Keep them focused — one rule per file. The rule body should be concise enough to load into context without token pressure.

### Adding an MCP Config

MCP configs in `mcp-configs/` are JSON files. Each must include `name`, `command`/`url`, and example configuration.

## Plugin Manifest

`.claude-plugin/marketplace.json` lists all curated plugins. When adding a new first-party plugin entry, keep it alpha-sorted by name and include `name`, `description`, `source` (path or URL).

## Key Principles

- **Curation over creation**: this repo aggregates the best external resources; prefer linking to high-quality external repos over copying content in
- **No build system**: all content is static Markdown and JSON — do not introduce compilation, bundling, or CI pipelines
- **README is the primary interface**: the README is what users actually read; keep it structured and scannable
- **Apache-2.0 license**: only link to or include content compatible with Apache-2.0 or permissive licenses
