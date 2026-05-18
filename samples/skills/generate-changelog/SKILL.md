---
description: >
  Generates a CHANGELOG entry for the changes on the current branch since the last
  release tag. Use when the user asks for a changelog, release notes, or "what changed
  since the last release".
---

# Generate Changelog Entry

## Release Context

**Last release tag:** !`git describe --tags --abbrev=0`
**Commits since last release:** !`git log $(git describe --tags --abbrev=0)..HEAD --oneline`
**Files changed:** !`git diff $(git describe --tags --abbrev=0)..HEAD --name-only`

---

## Instructions

Generate a changelog entry in **Keep a Changelog** format (https://keepachangelog.com).

Use today's date for the version header. Infer the version bump from the changes:
- `feat:` commits → minor bump
- `fix:` commits only → patch bump
- Any `BREAKING CHANGE` in commit body → major bump

Group changes under these headings (omit empty sections):

```markdown
## [X.Y.Z] - YYYY-MM-DD

### Added
- New features

### Changed
- Changes to existing functionality

### Deprecated
- Soon-to-be removed features

### Removed
- Removed features

### Fixed
- Bug fixes

### Security
- Security fixes
```

Rules:
- Each entry should be one line, plain English, written for end users (not developers)
- Reference issue/PR numbers where identifiable from commit messages
- Do NOT include internal refactors, test-only changes, or chore commits
- Keep entries concise — one sentence each
