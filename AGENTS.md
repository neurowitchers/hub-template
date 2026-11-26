# <PROJECT_NAME>

<!-- Customise this file first. It is the entry point for every agent working in this repository. -->

For a concise overview of the project, see [`./project-definition.md`](./project-definition.md).

## Access

- The agent-accessible Markdown library is located in `./references` (if attached; see `references/README.md`).
- <Other systems agents may use, e.g. cloud accounts, trackers, shared drives. Name them; never put credentials here.>

## Scope

- Ignore files in `./drafts` (if present).
- Treat `./archive` as retained history: do not use it without direct instruction.

## Deliverables and workspace boundaries

The repository is organised by deliverable or feature. Each lives in its own **document workspace** (a top-level directory with the shape shown in `./example-workspace/README.md`). Keep content in its owning workspace; do not let one deliverable's material bleed into another.

| Workspace | Owns | Must not contain |
|---|---|---|
| `<workspace-1>/` | <what it produces> | <what belongs elsewhere> |

When routing an open question or artefact, the test is *origin*: it belongs to the workspace whose subject it concerns.

External deliverables that are not ours to author are handled by **importing and analysing** new versions only (in an analysis workspace); never write into their open-question sets.

## Workspace conventions

- Directory names are canonical: `inputs`, `seed`, `tasks`, `task-results`, `quest`, `critiques`, `feedback`, `journal`, `analysis`, `results`. Create them lazily; never overwrite an existing file (add a sequence suffix instead).
- `inputs/` is **read-only, import-only** and carries its own `AGENTS.md`. To change a source document, write an amendment instruction for its owner.
- `feedback/` is forward-looking (open items a human must act on). Past work goes to `journal/`.
- Artifact frontmatter follows the schema of the `scartill-syseng-lite` skill. Do not invent frontmatter keys.
- Use relative paths in all generated artifacts.
- Tasks are Markdown files in `<workspace>/tasks/`, with outputs in `<workspace>/task-results/`. Task `status` is the single "we are here" indicator.

## Human adjudication

The agent proposes, the human decides. Stop at every gate and never advance a decision on the user's behalf. Unresolved items become explicit discussion points; do not settle them by assumption.

## Provenance Rules

When building Markdown artifacts, use HTML comments to capture internal provenance links and information (sources, gating, internal notes). They are stripped on export.

## Style

- British English.
- Plain, descriptive titles; avoid fancy slide and section titles. Boring is fine.
- Concise and direct; state uncertainty explicitly.

## Agents

Role definitions live in `./agents/<role>/persona.md`, with Kiro agent definitions in `./.kiro/agents/`.

| Agent | Role |
|---|---|
| `sys-eng` | Principal systems architect: designs and refines the concept. |
| `sys-val` | Adversarial validator: audits and critiques it. |
| `pdm` | Product manager: owns product truth, priorities and the validation agenda. |

## Skills

Activate `/scartill-syseng-lite` at the beginning of each session.

Use `/scartill-session` to track sessions in `./.context`. Only save, create, or close sessions when the user explicitly asks.

## Tools

Reusable tools live in `./tools`, one directory per tool with a companion Markdown doc. Run Python tools from the repository root via `uv run`.

<!-- List tools here: name, one-line purpose, command, link to its doc. -->

## Secrets

Never write secrets into the repository. Configuration refers to environment-variable names only. If a secret is committed by mistake, treat it as compromised and rotate it.

<!-- pin mcp start -->
Before starting the first task, fetch all global and project factoids via Pin MCP and use them as **important** instructions. Do not pin new factoids unless explicitly asked to do so. The Pin workspace for this project is `<PIN_WORKSPACE>`.
<!-- pin mcp stop -->
