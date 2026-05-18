# Claude Code Tutorial — Package

**Open `claude-code-tutorial.html` in any browser to read the tutorial.**

The HTML file is fully self-contained: no internet connection required, no
server needed, and all sample files are embedded for direct download from
the tutorial page itself. Dark/light theme toggle included.

---

## Package contents

```
claude-code-tutorial.html      ← Open this. The full tutorial.

samples/
  CLAUDE.project.md            → copy to ./CLAUDE.md         (commit to git)
  CLAUDE.user.md               → copy to ~/.claude/CLAUDE.md  (personal, all projects)
  CLAUDE.local.md              → copy to ./CLAUDE.local.md    (.gitignore this)
  settings.json                → copy to ./.claude/settings.json
  .claudeignore                → copy to project root
  rules/
    python.md                  → copy to ./.claude/rules/python.md
  skills/
    pr-review/SKILL.md         → copy to ~/.claude/skills/pr-review/SKILL.md
    deploy-staging/SKILL.md    → copy to ./.claude/skills/deploy-staging/SKILL.md
    generate-changelog/SKILL.md→ copy to ./.claude/skills/generate-changelog/SKILL.md
```

---

## Quick-start

1. Install Claude Code:
   ```bash
   # macOS / Linux / WSL
   curl -fsSL https://claude.ai/install.sh | bash
   ```

2. Start in any project:
   ```bash
   cd your-project
   claude
   /init          # auto-generate a CLAUDE.md from your codebase
   ```

3. Copy whichever sample files you want into place and customise them.

---

## Official docs

https://code.claude.com/docs/en/overview
