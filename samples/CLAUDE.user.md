# CLAUDE.md — User Instructions

> Place this file at `~/.claude/CLAUDE.md`.
> These instructions apply to ALL your projects. Keep this minimal.

---

## My Preferences

- **Language**: Always respond in English.
- **Code style**: Prefer functional patterns over classes when the choice is mine.
- **Comments**: Write comments explaining *why*, not *what* (the code says what).
- **Verbosity**: Be concise. Skip preamble. Get to the point.
- **Diffs**: When showing code changes, show a minimal diff — not the entire file.

---

## My Toolchain

- Shell: zsh with oh-my-zsh
- Editor: VS Code (also use Neovim for quick edits)
- Python package manager: uv (not pip, not poetry)
- Node package manager: pnpm (not npm, not yarn)
- Container runtime: Docker (not podman)
- Git UI: lazygit (but CLI commands are fine)

---

## My Workflow Preferences

- When creating files, check if there's a template or existing similar file first.
- Prefer editing existing files to creating new ones when in doubt.
- Run `git status` before making any git operations to orient yourself.
- When something is ambiguous, ask one clarifying question rather than guessing.
- Always run tests after making changes, unless I tell you not to.

---

## Things I Always Want

- When writing Python, use f-strings (not `.format()` or `%` formatting)
- When writing shell scripts, use `#!/usr/bin/env bash` and `set -euo pipefail`
- Use ISO 8601 date format (`YYYY-MM-DD`) in any generated documentation
- Add trailing commas in multi-line data structures (Python, JavaScript, JSON)
