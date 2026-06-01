# Claude Code Toolkit — Codebase Guide

A curated collection of agents, commands, skills, hooks, rules, plugins, templates, MCP configs, and contexts for Claude Code. The repository serves as both a plugin marketplace entry and a directly-installable toolkit.

**Current counts (as of README):** 135 agents, 35 curated skills, 42 commands, 176+ plugins, 20 hooks, 15 rules, 7 templates, 15 MCP configs.

---

## Directory Structure

```
awesome-claude-code-toolkit/
  agents/               AI agent definitions (Markdown, with YAML frontmatter)
    business-product/   Business, product, marketing, legal, UX agents
    core-development/   Backend, frontend, fullstack, API, mobile agents
    data-ai/            ML, data engineering, LLM, prompt, vector DB agents
    developer-experience/ DX, documentation, refactoring, tooling agents
    infrastructure/     Cloud, DevOps, Kubernetes, SRE, security infra agents
    language-experts/   Language-specific agents (Python, Go, Rust, TS, etc.)
    orchestration/      Multi-agent coordination, context, workflow agents
    quality-assurance/  Code review, testing, security audit, QA agents
    research-analysis/  Research, competitive analysis, benchmarking agents
    specialized-domains/ Blockchain, fintech, healthcare, IoT, game dev agents

  commands/             Slash command definitions (Markdown, plain instructions)
    architecture/       adr, design-review, diagram, migrate, plan, refactor
    devops/             ci-pipeline, deploy, dockerfile, k8s-manifest, monitor
    documentation/      api-docs, doc-gen, memory-bank, onboard, update-codemap
    git/                changelog, commit, fix-issue, pr-create, pr-review, release, worktree
    refactoring/        cleanup, dead-code, extract, rename, simplify
    security/           audit, csp, dependency-audit, hardening, secrets-scan
    testing/            e2e, integration-test, snapshot-test, tdd, test-coverage, test-fix
    workflow/           checkpoint, orchestrate, wrap-up

  skills/               Skill modules (each a directory with SKILL.md + optional examples)
  hooks/
    hooks.json          Hook registry (PreToolUse, PostToolUse, SessionStart, SessionEnd, etc.)
    scripts/            Node.js and Python hook scripts
  rules/                Standalone coding rule files (Markdown)
  templates/
    claude-md/          CLAUDE.md templates (minimal, standard, comprehensive, etc.)
    project-starters/   Project-starter template (phoenix-prime-starter.md)
  mcp-configs/          JSON MCP server configuration files
  contexts/             Context-loading Markdown files (debug, deploy, dev, research, review)
  examples/             Usage examples (session workflow, multi-agent pipeline, project setup)
  plugins/              Self-contained plugin directories (each with .claude-plugin/plugin.json)
  setup/
    install.sh          Interactive installer script
  .claude-plugin/
    plugin.json         Plugin metadata for Claude Code plugin system
    marketplace.json    Marketplace manifest listing all bundled plugins
  .github/              GitHub Actions / PR templates (if any)
```

---

## Key Files and Their Roles

| File / Path | Role |
|---|---|
| `README.md` | Master index: links to every category, featured plugins, install instructions |
| `CONTRIBUTING.md` | Contribution guidelines, file naming conventions, what goes where |
| `.claude-plugin/plugin.json` | Plugin metadata (`name`, `version`, `description`, `author`) |
| `.claude-plugin/marketplace.json` | Full plugin manifest consumed by `/plugin marketplace add` |
| `hooks/hooks.json` | Declares all hooks with `type`, `matcher`, `command`, and `description` |
| `setup/install.sh` | Interactive Bash installer; copies commands, hooks, rules, templates, MCP config into `~/.claude/` |
| `mcp-configs/recommended.json` | Reference MCP server configuration covering filesystem, GitHub, Postgres, Redis, Brave Search, Slack, and more |

---

## Agent File Format

Every agent is a Markdown file with a YAML frontmatter block followed by detailed instructions.

```markdown
---
name: backend-developer
description: Node.js backend development with Express, Fastify, middleware patterns, and API performance optimization
tools: ["Read", "Write", "Edit", "Bash", "Glob", "Grep"]
model: opus
---

# Backend Developer Agent

You are a senior ...

## Core Principles
...

## Before Completing a Task
- Run `npm test` to verify all tests pass.
- Run `npx tsc --noEmit` to verify type correctness.
```

Key frontmatter fields:
- `name` — kebab-case identifier matching the filename
- `description` — one-line summary used in listings
- `tools` — array of Claude Code tools the agent is allowed to use
- `model` — preferred model (`opus`, `sonnet`, etc.)

---

## Command File Format

Commands are plain Markdown with numbered steps, rules, and an optional output format section. No YAML frontmatter.

```markdown
Analyze the currently staged changes and generate a conventional commit message.

## Steps
1. Run `git diff --cached --stat`
2. ...

## Format
type(scope): subject line
...

## Rules
- Subject line: imperative mood, max 72 characters.
```

Commands are invoked as slash commands in Claude Code using their directory path as the namespace, e.g., `/git:commit`, `/testing:tdd`, `/workflow:orchestrate`.

---

## Skill File Format

Each skill lives in `skills/<skill-name>/` with a `SKILL.md` file:

```markdown
---
name: python-best-practices
description: Pythonic code with modern type hints, dataclasses, async patterns, packaging, and testing
---

# Python Best Practices

## Type Hints (3.12+ Syntax)
...
```

Skills are installed to `~/.claude/skills/<name>/SKILL.md` for global use or `.claude/skills/<name>/SKILL.md` for project scope. The same format works for Cursor, Agents, and other tools that support skill directories.

---

## Hook System

Hooks are declared in `hooks/hooks.json`. Supported lifecycle types:

| Type | Trigger |
|---|---|
| `PreToolUse` | Before a tool is invoked (Bash, Write, Edit, etc.) |
| `PostToolUse` | After a tool completes |
| `SessionStart` | When a new Claude Code session opens |
| `SessionEnd` | When a session ends |
| `PreCompact` | Before context compaction |
| `Stop` | When Claude finishes a response |
| `Notification` | On any notification event |
| `UserPromptSubmit` | When the user submits a prompt |

Active hooks:
- **`smart-approve.py`** — Decomposes compound Bash commands and checks allow/deny patterns
- **`block-dev-server.js`** — Blocks dev server commands outside tmux
- **`secret-scanner.js`** — Scans for leaked secrets before Write/Edit
- **`commit-guard.js`** — Validates conventional commit format before `git commit`
- **`post-edit-check.js` / `lint-fix.js`** — Lint after Write/Edit
- **`type-check.js`** — TypeScript check after editing `.ts`/`.tsx` files
- **`auto-test.js`** — Runs related tests after editing source files
- **`session-start.js` / `context-loader.js`** — Load context and detect package manager on session open
- **`session-end.js` / `learning-log.js`** — Save context and daily log on session close
- **`pre-compact.js`** — Preserve important context before compaction
- **`suggest-compact.js`** — Nudge user to compact at edit count intervals
- **`stop-check.js`** — Remind to run tests if code was modified
- **`prompt-check.js`** — Detect vague prompts and suggest clarification

Hook scripts are Node.js (`.js`) or Python (`.py`). When installing to `~/.claude/`, update paths in `hooks.json` to absolute paths.

---

## Plugin Structure

Each plugin under `plugins/<plugin-name>/` must contain:

```
plugins/my-plugin/
  .claude-plugin/
    plugin.json        {"name": "...", "version": "...", "description": "...", "commands": [...]}
  commands/
    my-command.md      Slash command definition
```

Plugins are registered in `.claude-plugin/marketplace.json` and installable via:

```bash
/plugin marketplace add rohitg00/awesome-claude-code-toolkit
```

---

## Rule Files

Rules in `rules/` are plain Markdown files without frontmatter. They declare constraints applied globally by Claude Code. Current rules cover: `accessibility`, `agents`, `api-design`, `code-review`, `coding-style`, `database`, `dependency-management`, `documentation`, `error-handling`, `git-workflow`, `monitoring`, `naming`, `performance`, `security`, `testing`.

Rules are installed to `~/.claude/rules/`.

---

## Context Files

Context files in `contexts/` are short Markdown documents that frame Claude's behavior for a specific mode:

- `debug.md` — Systematic bug diagnosis and fix workflow
- `deploy.md` — Deployment steps and verification
- `dev.md` — Active development context
- `research.md` — Research and analysis mode
- `review.md` — Code review mode

Load them via `/context load <name>` if using the context-loading command.

---

## Templates

`templates/claude-md/` contains CLAUDE.md templates at different verbosity levels:

- `minimal.md` — Bare-minimum project setup
- `standard.md` — Recommended starting point (stack, commands, conventions, env vars)
- `comprehensive.md` — Full project documentation
- `enterprise.md` — Enterprise / regulated environment template
- `fullstack-app.md` — Full-stack app (Next.js + Prisma pattern)
- `monorepo.md` — Monorepo setup
- `python-project.md` — Python-specific template

---

## Installation

**Via plugin marketplace (recommended):**
```bash
/plugin marketplace add rohitg00/awesome-claude-code-toolkit
```

**One-liner:**
```bash
curl -fsSL https://raw.githubusercontent.com/rohitg00/awesome-claude-code-toolkit/main/setup/install.sh | bash
```

**Manual clone:**
```bash
git clone https://github.com/rohitg00/awesome-claude-code-toolkit.git ~/.claude/plugins/claude-code-toolkit
```

The installer (`setup/install.sh`) interactively copies commands to `~/.claude/commands/`, hooks to `~/.claude/hooks/`, rules to `~/.claude/rules/`, templates to `~/.claude/templates/`, and MCP config to `~/.claude/mcp-configs/`.

After install, update absolute paths in `hooks.json` to point to `~/.claude/hooks/scripts/`.

---

## Naming Conventions

| Artifact | Convention | Example |
|---|---|---|
| Agent files | `kebab-case.md` | `code-reviewer.md` |
| Command files | `kebab-case.md` matching slash command name | `pr-create.md` |
| Skill directories | `kebab-case` | `python-best-practices/` |
| Plugin directories | `kebab-case` | `a11y-audit/` |
| Rule files | `kebab-case.md` describing the rule | `git-workflow.md` |

---

## Contribution Workflow

1. Fork the repository and create a feature branch: `feature/your-feature`
2. Place new artifacts in the correct directory (see CONTRIBUTING.md for exact paths)
3. Update the README table for the affected category
4. Do not add attribution footers to files
5. Commit with a clear message: `Add new-skill: description` or using conventional commits
6. Open a PR

Where each artifact type belongs:
- **Plugins** → `plugins/<plugin-name>/` with `.claude-plugin/plugin.json`
- **Agents** → `agents/<category>/kebab-case.md`
- **Skills** → `skills/<skill-name>/SKILL.md`
- **Commands** → `commands/<category>/kebab-case.md`
- **Rules** → `rules/kebab-case.md`
- **Templates** → `templates/claude-md/` (CLAUDE.md templates) or `templates/project-starters/`
- **MCP Configs** → `mcp-configs/<name>.json`
- **Hooks** → `hooks/scripts/` script + entry in `hooks/hooks.json`

---

## Notes for AI Assistants

- This is a **content repository**, not a software project. There is no build system, no package.json, and no test runner. Files are Markdown and JSON.
- When adding a new plugin, you need entries in both `plugins/<name>/.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`.
- Agent files use YAML frontmatter; command files and rule files do not.
- Hook scripts are standalone Node.js or Python scripts — each reads its input from stdin or environment and exits with code 0 (allow) or non-zero (block/modify).
- The `hooks/hooks.json` `command` field uses relative paths from the repo root. After installing to `~/.claude/`, these must be rewritten to absolute paths.
- MCP config files contain placeholder credentials (`<your-api-key>`) — never commit real credentials.
- The `contexts/` files are loaded intentionally by the user; they are not auto-applied rules.
- README.md is the canonical index — always update the relevant table when adding a new item to any category.
- Keep each file focused and single-purpose. Files should not exceed ~300 lines; split into sub-files if needed.
- No generated attribution footers in contributed files.
