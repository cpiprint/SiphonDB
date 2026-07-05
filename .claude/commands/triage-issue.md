---
description: Triage a SiphonDB issue into priority, affected files, reproduction steps, and a maintainer response.
argument-hint: "<issue number or pasted report>"
allowed-tools: Bash(rg:*), Bash(git status:*), Read, Grep, Glob
---

Triage the SiphonDB issue or report in `$ARGUMENTS`.

Use the `issue-triage-maintainer` subagent when the report involves database connections, SSH tunneling, security, release failures, or unclear reproduction details.

## Triage Steps

1. Classify the report as bug, feature, docs, release, security, performance, or support.
2. Map it to likely repo areas:
   - UI/state: `src/App.tsx`, `src/components/`
   - saved profiles: `src/hooks/useConnectionManager.ts`
   - DB helpers: `src/utils/db.ts`
   - native shell/commands: `src-tauri/src/lib.rs`
   - SSH tunnel: `src-tauri/src/ssh_tunnel.rs`
   - release automation: `.github/workflows/release.yml`
3. Identify the smallest reproduction or verification path.
4. Suggest labels, priority, and next action.
5. Draft a concise public response.

## Output Format

- Summary
- Priority and labels
- Likely affected files
- Reproduction/verification plan
- Suggested maintainer response
- Implementation checklist
