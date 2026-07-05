---
description: Review a SiphonDB PR for memory, performance, security, and SSH/database reliability risks.
argument-hint: "<PR number or branch>"
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(rg:*), Bash(npm run build), Bash(cd src-tauri && cargo check), Read, Grep, Glob
---

Review the SiphonDB change identified by `$ARGUMENTS`.

Use the `memory-profiler-reviewer` subagent for a focused pass, then produce a concise maintainer-facing review.

## Context To Gather

- Changed files and diff summary.
- Whether the change touches `src/components/`, `src/hooks/`, `src/utils/db.ts`, `src-tauri/src/`, or release workflow files.
- Any new logging, persistence, query execution, SSH tunnel, local listener, or large-table rendering behavior.

## Commands To Prefer

```bash
git status --short
git diff --stat
git diff -- src src-tauri .github
npm run build
cd src-tauri && cargo check
```

## Report Format

- Findings first, ordered by severity.
- Include file paths and exact risk descriptions.
- Note which validation commands passed or could not be run.
- End with a merge recommendation: block, request changes, or approve with notes.
