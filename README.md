# Architecture Templates

Miro frame templates and Notion database schemas for production-grade AI agent creation.

## What is this?

A complete set of templates for designing AI agents through a standardized four-layer architecture. These templates ensure every agent is properly designed, documented, verified, and implemented — before any code is written.

Built and maintained by [ORBIRESEARCH](https://orbiresearch.com).

## The Four Layers

### Layer 1 — Miro (Visual Architecture)

10 standardized frames, 156 questions:

| Frame | Questions | Has Workflow |
|-------|-----------|-------------|
| 01 Agent Brief | 12 | No |
| 02 Trigger & Input Map | 12 | Yes |
| 03 Core Workflow | 15 | Yes |
| 04 Tools & Contracts Overview | 16 | No |
| 05 Data, Memory & Permissions | 17 | No |
| 06 Retrieval & Evidence Flow | 18 | Yes |
| 07 Failure, Retry & Fallback | 17 | Yes |
| 08 Human Approval & Risk Gates | 17 | Yes |
| 09 Metrics, Logs & Testability | 18 | No |
| 10 Hermes File Mapping | 14 | No |

### Layer 2 — Notion (Operational Contracts)

4 databases:

- **Agent Registry** (13 columns) — Command table of all agents
- **Agent Spec Database** (18 columns) + Master Template (10 sections) — Full specification
- **Tool Contract Library** (15 columns) — Standardized tool rules
- **Test & Incident Database** (11 columns) — Quality history

### Layer 3 — Mermaid (Technical Verification)

3 mandatory diagrams per agent:

- **Workflow** — What the agent does step by step
- **Sequence** — Who communicates with whom
- **State** — Run lifecycle (queued → running → completed / failed / partial_success)

### Layer 4 — Hermes (Implementation)

Files derived from Layers 1-3:
```
agent/
├── SOUL.md           # Identity, tone, boundaries
├── AGENTS.md         # Project context, roles, handoff
├── USER.md           # User preferences, output style
├── MEMORY.md         # Memory rules
├── skills/           # Procedural skill modules
├── prompts/          # Task-layer prompt files
├── .env              # API keys, secrets
└── config.yaml       # Model, provider, runtime
```

## Agent Discovery Brief

Before any architecture work begins, every agent is defined through a 20-question Discovery Brief covering 7 sections: Identity, Activation, Workflow, Tools, Data, Risk, and Success.

[Download the Discovery Brief](https://orbiresearch.com)

## Non-Negotiable Rules

1. Every tool in "Tools Used" must have a Tool Contract before build-ready
2. Every agent must have 7 minimum test scenarios before first run
3. Miro → Notion → Mermaid → Hermes, in that order, no skipping
4. Architecture standard takes precedence over implementation framework defaults

## License

MIT

## Links

- [ORBIRESEARCH](https://orbiresearch.com)
- [Architecture Deep-Dive](https://orbiresearch.com/architecture)
- [Weekly Signal](https://orbiresearch.com/signal)
