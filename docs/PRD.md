# Product Requirements Document — Homebrew Tap — AI Engineering Rig & CLI Formulas

Official Homebrew tap (`brew tap mohan-n-swamy/tap`) distributing `rigor`, `mcp-brain-router`, `turiya-skills`, `coding-control-tower`, and `tmux-llm-dashboard`.

## 1. Problem

Installing multi-script CLI tools across macOS and Linux machines manually causes PATH and version drift. `homebrew-tap` provides one-command `brew install` formulas with pinned release tarballs and SHA-256 checksums.

## 2. Users and Jobs-to-be-Done

| Persona | Job-to-be-Done |
|---|---|
| AI-Assisted Software Engineer | Adopt `homebrew-tap` in under five minutes using standard CLI workflows. |
| Coding Agent (Claude / Codex / Cursor) | Read `AI-README.md` and `llms.txt` to integrate or extend the tool autonomously. |

## 3. Core Capabilities

- Official Homebrew tap (`brew tap mohan-n-swamy/tap`) distributing `rigor`, `mcp-brain-router`, `turiya-skills`, `coding-control-tower`, and `tmux-llm-dashboard`.
- Complete human and machine documentation pack (`AI-README.md`, `llms.txt`, `AGENTS.md`, `PRD`, `PR-FAQ`, `HLD`, `LLD`, `RESEARCH-2026`).

## 4. Configurable Inputs

Adopters configure the system for their own organization without editing core application logic:

| Variable | Default / Example | Purpose |
|---|---|---|
| `LOG_LEVEL` | `info` | Optional diagnostic verbosity control |

## 5. Phasing and Stability Exit Criteria

1. **Phase 1 (Local Synthetic Run):** Clone the repository, copy `.env.example` to `.env`, and run the quickstart commands against synthetic seed data. Exit criterion: smoke checks pass with zero external credentials.
2. **Phase 2 (Read-Only Shadow Wiring):** Connect read-only credentials or webhook listeners in shadow/dry-run mode. Exit criterion: 100 consecutive events or queries reconcile cleanly against source records.
3. **Phase 3 (Production Cutover):** Enable live writes, alerts, or routing behind bounded retry and idempotency guards.

## 6. Non-Goals

- Shipping organization-specific business rules hardcoded in application source.
- Storing credentials, personal customer records, or tenant URLs inside version control.
- Replacing deterministic validation or arithmetic with unconstrained model prompts.
