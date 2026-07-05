# SiphonDB Claude Context

## Project Overview

SiphonDB is a Tauri desktop database manager built with React, TypeScript, Tailwind CSS, and Rust. It focuses on fast, secure database workflows with saved connection profiles, SQL editing, schema/table browsing, row editing, and optional SSH tunneling for remote database access.

The repo currently has a Vite/React frontend in `src/` and a Tauri Rust shell in `src-tauri/`. Connection profile storage is handled in the frontend hook layer through the Tauri SQL plugin, while SSH tunnel lifecycle and TCP bridging live in Rust.

## Current Stack

- Frontend: React 19, TypeScript, Vite 7, Tailwind CSS 4, lucide-react.
- Desktop shell: Tauri 2.
- Native plugins: `@tauri-apps/plugin-sql`, `@tauri-apps/plugin-dialog`, and `@tauri-apps/plugin-opener`.
- Rust code: Tauri command registration plus SSH tunnel management in `src-tauri/src/`.
- CI/release: GitHub Actions builds multi-platform Tauri releases from `main` and version tags.

## Important Paths

- `src/App.tsx`: main app workflow and UI orchestration.
- `src/components/`: database UI surfaces such as schema/table browsing, SQL editor, row editing, connection modal, and sidebar.
- `src/hooks/useConnectionManager.ts`: saved connection profile CRUD, local SQLite schema/migration logic, and connection state.
- `src/utils/db.ts`: connection URI builders and SQL/query helpers.
- `src-tauri/src/lib.rs`: Tauri command registration and app setup.
- `src-tauri/src/ssh_tunnel.rs`: SSH session setup, local port binding, TCP bridge, and tunnel lifecycle.
- `.github/workflows/release.yml`: cross-platform release automation.

## Development Commands

Use these commands before proposing code changes when the touched area makes them relevant:

```bash
npm run build
npm run tauri dev
npm run tauri build
```

For Rust-only changes under `src-tauri/`, prefer running Cargo checks from that directory:

```bash
cd src-tauri && cargo check
```

## Coding Conventions

- Keep React state explicit and local until there is clear cross-component sharing pressure.
- Prefer typed helpers in `src/types/` and `src/utils/` over duplicating connection or query-shaping logic in components.
- Treat connection strings, database passwords, SSH credentials, and exported query results as sensitive data. Do not log secrets or include them in examples.
- Preserve Tauri's frontend/native boundary: UI code should call explicit Tauri commands; Rust code should own native networking and long-running tunnel work.
- When changing connection handling, check both direct database connections and SSH-tunneled flows.
- When changing release behavior, consider Windows, macOS universal binaries, and Linux package output.

## Review Priorities

1. Security: credential storage, logging, filesystem access, SQL execution boundaries, SSH authentication handling, and local listener exposure.
2. Reliability: tunnel cleanup, retry behavior, local port conflicts, app restart behavior, and failed database operations.
3. Performance: UI responsiveness for large schemas/tables, result pagination, query cancellation, and memory growth while browsing large datasets.
4. Cross-platform behavior: path handling, bundle behavior, and native dependencies across macOS, Windows, and Linux.

## Agent Workflow Notes

- Use specialized agents from `.claude/agents/` for focused reviews instead of loading the whole repo into the main context.
- Use slash commands from `.claude/commands/` when triaging issues or reviewing PRs so reports stay consistent.
- Keep generated analysis concise and link findings to files, commands, or issue/PR numbers where possible.
