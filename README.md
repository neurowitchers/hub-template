# Hub Template

A template for a **hub repository**: a git repo used by humans and AI agents together for systems engineering and project management. A hub holds the project definition, source material, tasks, analyses, critiques and consolidated documents as plain Markdown, so that everything is diffable, reviewable and traceable.

Use it through GitHub's **Use this template** button, or copy it by hand. Everything sits at the repository root; there is no wrapper directory.

## What is in the box

| Path | Purpose |
|---|---|
| `AGENTS.md` | Agent-facing entry point: project context, scope, workspace boundaries, rules. **Customise first.** |
| `project-definition.md` | One-page project overview that `AGENTS.md` links to. |
| `agents/<role>/persona.md` | Role definitions (`sys-eng`, `sys-val`, `pdm`), written domain-neutral. |
| `.kiro/agents/*.json` | Kiro agent definitions pointing at the personas. |
| `.kiro/settings/mcp.json` | MCP server configuration (empty by default). |
| `.context/` | Git-friendly session records (`SESSIONS.md` index plus one file per session). |
| `.agents/skills/`, `skills-lock.json` | Place for repository-vendored skills and their lock file (empty by default). |
| `example-workspace/` | A skeleton **document workspace**. Copy it once per deliverable or feature. |
| `references/` | Shared reference library (Markdown). Typically a git submodule. |
| `archive/` | Retained, possibly outdated material. Not used unless explicitly requested. |
| `tools/` | Reusable tools, one directory per tool with a companion Markdown doc. |
| `recordings/`, `transcriber.config.yaml`, `pyproject.toml` | **Optional** meeting-recording pipeline (see below). |
| `.obsidian/` | Minimal shared Obsidian vault configuration. |

## Prerequisites

- `git`
- [`uv`](https://docs.astral.sh/uv/) and Python 3.13 (only for the optional transcriber module and tools)
- An agent runtime that reads `AGENTS.md` (the repository is set up for Kiro CLI)
- These globally installed skills, which `AGENTS.md` and the personas refer to:
  - `scartill-syseng-lite`: document workspaces, task scaffolding, feedback ingestion
  - `scartill-session`: session tracking in `.context/`
  - `scartill-sdd-lite`: specification-driven development (optional)

## Customising the template

Placeholders are written as `<LIKE_THIS>`. Find them all with:

```bash
grep -rn "<[A-Z][A-Z_]*>" --exclude-dir=.git .
```

Checklist:

1. Replace this `README.md` with a project README.
2. Fill in `project-definition.md`.
3. Fill in `AGENTS.md`: project name, scope, deliverables and boundaries, Pin workspace (or delete the Pin block).
4. Replace `<DOMAIN>` in the three personas under `agents/` and the matching `prompt` in `.kiro/agents/*.json`. Remove roles you do not need, together with their `.kiro/agents/` file.
5. Rename `example-workspace/` after your first deliverable or feature, and replace its placeholders. Copy it for further ones.
6. Attach the shared library, if any: see `references/README.md`.
7. Optional transcriber module: edit `transcriber.config.yaml` and run `uv sync` (see below). If you do not need it, delete `recordings/`, `transcriber.config.yaml`, `pyproject.toml`, `.python-version`, and the transcriber lines in `.gitignore`.
8. Add your project-specific tools under `tools/`.
9. Delete this section.

## Working model

- **One directory per deliverable or feature**, each a document workspace with the layout in `example-workspace/README.md`. Content stays in its owning workspace.
- **Tasks are files.** A task is a Markdown file in a workspace's `tasks/`, with its output in `task-results/`. Lifecycle state lives in frontmatter.
- **The agent proposes; the human decides.** Work stops at every adjudication gate.
- **Imports are read-only.** Copies of external documents live in `inputs/` and are never edited; changes go back to the source owner as amendment instructions.
- **Sessions are recorded** in `.context/` so that work resumes where it stopped.
- **Secrets never enter the repository.** Configuration refers to environment-variable names only.

## Optional: meeting-recording pipeline

The [`transcriber`](https://github.com/neurowitchers/transcriber) engine is consumed as a git-ref dependency declared in `pyproject.toml`. The repository supplies only the host config, secrets (as environment variables) and the `recordings/` directory.

```bash
uv sync                          # install the engine
export TRANSCRIBER_OPENROUTER_KEY=...   # names are defined in transcriber.config.yaml
uv run transcriber check         # verify binaries, env vars and resolved config
uv run transcriber --dry-run     # preview without side effects
uv run transcriber               # process new recordings in ./recordings
```

`ffmpeg` must be on `PATH`. Update the engine with `uv lock --upgrade-package transcriber && uv sync`. Commit `uv.lock` after the first `uv sync`.

Note the data egress: audio goes to the configured speech-to-text provider, and transcripts go to the summary model and any enabled publishing targets. Enable only what your project is allowed to send out.

## Licence

Add a licence that suits your project.
