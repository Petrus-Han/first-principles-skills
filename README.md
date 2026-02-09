# First Principles — Product Management Plugin

Agent-native product management toolkit for Claude Code. Orchestrates parallel subagents to analyze requirements, scope MVPs, and plan execution using first-principles thinking.

## How It Works

```
/first-principles:product-workflow "your product idea or requirements"

        Orchestrator
        │
        ├─ Phase 1: Parallel Analysis
        │  ├── challenge-requirements  (subagent)
        │  └── assess-constraints      (subagent)
        │
        ├─ Phase 2: Synthesize
        │  └── scope-mvp  (orchestrator applies directly)
        │       ↓
        │  [User confirms MVP scope]
        │
        ├─ Phase 3: Parallel Specification
        │  ├── write-prd        (subagent)
        │  └── plan-execution   (subagent)
        │
        └─ Output: PRD + Execution Plan
```

## Skills

| Skill | Role | Description |
|-------|------|-------------|
| `product-workflow` | Orchestrator | Single entry point — coordinates all workers |
| `challenge-requirements` | Worker | Questions every requirement: keep, modify, or delete |
| `assess-constraints` | Worker | Analyzes technical, resource, and timeline constraints |
| `scope-mvp` | Synthesizer | Merges analysis into MVP scope decisions |
| `write-prd` | Worker | Generates minimal, structured PRD |
| `plan-execution` | Worker | Task breakdown with dependency graph and parallel groups |

## Design Principles

- **Parallel by default** — Independent workers run simultaneously via Task tool
- **Structured I/O** — Every worker outputs YAML, not prose. Outputs are machine-parseable.
- **Self-contained workers** — Each worker carries enough context to execute independently in a subagent
- **Orchestrator pattern** — One coordinator dispatches work, synthesizes results, drives the workflow

## Installation

### From GitHub

```bash
# Add marketplace
/plugin marketplace add <owner>/first-principles-skills

# Install plugin
/plugin install first-principles@first-principles-marketplace
```

### Local Development

```bash
claude --plugin-dir /path/to/first-principles-skills
```

## Usage

### Full workflow (recommended)

```
/first-principles:product-workflow

Build a webhook integration that syncs Mercury Bank transactions to QuickBooks
```

### Individual skills (standalone)

```
/first-principles:challenge-requirements

Requirements:
1. Support both API key and OAuth authentication
2. Real-time transaction sync via webhooks
3. Historical transaction backfill
4. Multi-currency support
5. Comprehensive error dashboard
```

## License

MIT
