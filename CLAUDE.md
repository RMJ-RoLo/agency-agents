# CLAUDE.md — Agency Agents

This file provides Claude Code with essential context about the **Agency Agents** project: what it is, how it's structured, and how to work with it effectively.

---

## What This Project Is

**Agency Agents** is a curated collection of 80+ specialized AI agent personalities, each designed to be dropped into agentic coding tools (Claude Code, Cursor, GitHub Copilot, Aider, Windsurf, Gemini CLI, OpenCode, etc.). Rather than generic prompts, every agent is a fully developed character with:

- A distinct identity and personality
- Domain-specific expertise and workflows
- Concrete deliverables and code examples
- Measurable success metrics

Think of it as assembling a dream team of AI specialists that you can call upon by role.

---

## Repository Structure

```
agency-agents/
├── CLAUDE.md                        # This file
├── README.md                        # Full project documentation
├── CONTRIBUTING.md                  # Contribution guidelines
├── LICENSE                          # MIT
├── scripts/
│   ├── convert.sh                   # Convert agents to tool-specific formats
│   ├── install.sh                   # Interactive installer (auto-detects tools)
│   └── lint-agents.sh               # Validate agent files
├── strategy/
│   ├── nexus-strategy.md            # NEXUS multi-agent orchestration framework
│   ├── QUICKSTART.md
│   ├── playbooks/                   # Phase-based project playbooks
│   ├── runbooks/                    # Scenario-specific runbooks
│   └── coordination/                # Agent activation prompts & templates
├── examples/                        # Complete multi-agent workflow examples
├── integrations/                    # Pre-built integration files per tool
│   ├── claude-code/
│   ├── cursor/
│   ├── github-copilot/
│   ├── aider/
│   ├── windsurf/
│   ├── gemini-cli/
│   ├── opencode/
│   └── mcp-memory/
└── [Agent directories]
    ├── engineering/                 # 16 agents
    ├── design/                      # 8 agents
    ├── marketing/                   # 17 agents
    ├── product/                     # 4 agents
    ├── project-management/          # 6 agents
    ├── testing/                     # 8 agents
    ├── support/                     # 6 agents
    ├── spatial-computing/           # 6 agents
    ├── specialized/                 # 15 agents
    └── game-development/            # 5+ engine-specific agents
```

---

## Agent File Format

Every agent is a markdown file with YAML frontmatter:

```markdown
---
name: Agent Name
description: One-line specialty
color: "#hexcode" or colorname
---

# Agent Name

## 🧠 Your Identity & Memory
## 🎯 Your Core Mission
## 🚨 Critical Rules You Must Follow
## 📋 Your Technical Deliverables
## 🔄 Your Workflow Process
## 💭 Your Communication Style
## 🔄 Learning & Memory
## 🎯 Your Success Metrics
## 🚀 Advanced Capabilities
```

When adding or editing agents, preserve this structure exactly.

---

## Key Workflows

### Install agents into Claude Code
```bash
cp -r agency-agents/* ~/.claude/agents/
```

### Generate integration files for other tools
```bash
./scripts/convert.sh
```

### Install interactively (auto-detects tools)
```bash
./scripts/install.sh
```

### Install for a specific tool
```bash
./scripts/install.sh --tool cursor
./scripts/install.sh --tool copilot
./scripts/install.sh --tool aider
./scripts/install.sh --tool windsurf
```

### Validate agent files
```bash
./scripts/lint-agents.sh
```

---

## NEXUS Orchestration Framework

The `strategy/` directory contains **NEXUS**, a meta-framework for coordinating multiple agents across a project lifecycle. Three scales:

| Mode | Duration | Agents | Use Case |
|------|----------|--------|----------|
| NEXUS-Full | 12–24 weeks | All divisions | Full product development |
| NEXUS-Sprint | 2–6 weeks | 15–25 agents | Feature or MVP |
| NEXUS-Micro | 1–5 days | 5–10 agents | Specific tasks |

---

## Multi-Tool Support Matrix

| Tool | Integration Type | Install Path |
|------|-----------------|--------------|
| Claude Code | Native `.md` agents | `~/.claude/agents/` |
| GitHub Copilot | Native `.md` agents | `~/.github/agents/` |
| Cursor | `.mdc` rule files | `.cursor/rules/` |
| Aider | `CONVENTIONS.md` | `./CONVENTIONS.md` |
| Windsurf | `.windsurfrules` | `./.windsurfrules` |
| Gemini CLI | Extension + skills | `~/.gemini/extensions/` |
| OpenCode | `.md` agent files | `.opencode/agent/` |

---

## Development Guidelines

- **No external dependencies** — pure markdown + bash scripts, no npm/pip required.
- **Preserve agent structure** — all sections must be present when creating or editing agents.
- **Run `lint-agents.sh`** before committing new or modified agents.
- **Naming convention**: `<division>-<role-slug>.md` (e.g., `engineering-frontend-developer.md`).
- **License**: MIT — contributions are welcome and commercially usable.
- See `CONTRIBUTING.md` for the full PR process.

---

## Common Tasks for Claude

| Task | Approach |
|------|----------|
| Add a new agent | Create `<division>/<division>-<name>.md` following the agent format above, then run `lint-agents.sh` |
| Update an existing agent | Edit the relevant `.md` file, preserve all section headers |
| Add a new tool integration | Update `scripts/convert.sh` and add output to `integrations/<tool>/` |
| Test installation scripts | Run `./scripts/install.sh --tool <name>` in a test environment |
| Translate agents | Follow existing pattern in Chinese localization files |
