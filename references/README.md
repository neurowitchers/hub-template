# References

The shared, agent-accessible Markdown library: standards, articles, prior art and other material that several workspaces draw on. Agents read it; they do not edit it.

This directory is intentionally empty in the template. Typical options:

- **Git submodule** (recommended when the library is shared across hubs):

  ```bash
  git submodule add <REFERENCES_REPO_URL> references
  ```

  Replace this README by the submodule (remove the directory first, then add the submodule).
- **Plain files**, when the material belongs to this hub alone. Keep an `index.md` listing each item with its source and licence.

Rules:

- Do not commit material you do not have the right to redistribute, especially in a public repository.
- Record the origin of each item (URL, version, date retrieved).
- Convert to Markdown so that agents can search and quote it.
