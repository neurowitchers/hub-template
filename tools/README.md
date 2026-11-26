# Tools

Reusable tools live here, one directory per tool with a companion Markdown doc:

```
tools/
  <tool-name>/
    <TOOL>.md        # purpose, usage, prerequisites, examples
    <entry point>
```

Run Python tools from the repository root with `uv run`, so that the project environment supplies their dependencies:

```bash
uv run python tools/<tool-name>/<script>.py
```

List each tool in the **Tools** section of `AGENTS.md` (name, one-line purpose, command, link to its doc). Keep tool-specific tests next to the tool.
