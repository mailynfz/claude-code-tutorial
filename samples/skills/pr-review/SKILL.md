---
description: >
  Reviews the current branch's changes against main for bugs, security issues,
  code quality, and missing tests. Use when the user asks to review their changes,
  check their PR, or wants feedback before committing.
---

# PR Review

## Context: Changes to Review

**Branch:** !`git branch --show-current`

**Commits on this branch:**
!`git log --oneline main..HEAD`

**Files changed:**
!`git diff --name-status main..HEAD`

**Full diff:**
!`git diff main..HEAD`

---

## Review Instructions

Perform a thorough code review of the changes above. Structure your review as follows:

### 1. Summary
Briefly describe what these changes do in 2-3 sentences.

### 2. Bugs & Logic Errors
List any bugs, off-by-one errors, null pointer risks, race conditions, or incorrect
logic. For each, explain the problem and suggest a fix.

### 3. Security Issues
Flag any: SQL injection risk, XSS vectors, insecure deserialization, hardcoded
credentials, overly broad permissions, missing input validation, or other security
concerns.

### 4. Test Coverage
- Are there tests for the new/changed behavior?
- Are edge cases covered?
- List specific cases that should be tested but aren't.

### 5. Code Quality
- Is the code readable and maintainable?
- Any obvious performance issues?
- Duplication that should be extracted?
- Missing or misleading comments?

### 6. Checklist
Rate each area: ✅ Good | ⚠️ Minor issues | ❌ Needs work

- [ ] Correctness
- [ ] Security
- [ ] Test coverage
- [ ] Readability
- [ ] Performance
- [ ] Follows project conventions (per CLAUDE.md)

### 7. Verdict
One of: **LGTM** / **Needs minor changes** / **Needs major changes**

If changes are needed, list the top 3 most important ones to address before merging.
