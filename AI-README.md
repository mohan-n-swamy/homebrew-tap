---
repo: "mohan-n-swamy/homebrew-tap"
title: "Homebrew Tap — AI Engineering Rig & CLI Formulas"
license: "MIT"
keywords: [homebrew, homebrew-tap, claude-code, developer-tools, cli, macos, linux, ai-agents]
capabilities:
  - "Official Homebrew tap (`brew tap mohan-n-swamy/tap`) distributing `rigor`, `mcp-brain-router`, `turiya-skills`, `coding-control-tower`, and `tmux-llm-dashboard`."
  - "Complete human and machine documentation pack (`AI-README.md`, `llms.txt`, `AGENTS.md`, `PRD`, `PR-FAQ`, `HLD`, `LLD`, `RESEARCH-2026`)."
when_to_use:
  - "Official Homebrew tap (`brew tap mohan-n-swamy/tap`) distributing `rigor`, `mcp-brain-router`, `turiya-skills`, `coding-control-tower`, and `tmux-llm-dashboard`."
  - "Installing multi-script CLI tools across macOS and Linux machines manually causes PATH and version drift. `homebrew-tap` provides one-command `brew install` formulas with pinned release tarballs and SHA-256 checksums."
inputs_required:
  - "LOG_LEVEL: Optional diagnostic verbosity control"
quickstart:
  - "brew tap mohan-n-swamy/tap"
  - "brew install mohan-n-swamy/tap/rigor"
---

# Homebrew Tap — AI Engineering Rig & CLI Formulas — Machine-Readable Agent Guide

Official Homebrew tap (`brew tap mohan-n-swamy/tap`) distributing `rigor`, `mcp-brain-router`, `turiya-skills`, `coding-control-tower`, and `tmux-llm-dashboard`.

<problem_patterns>
Installing multi-script CLI tools across macOS and Linux machines manually causes PATH and version drift. `homebrew-tap` provides one-command `brew install` formulas with pinned release tarballs and SHA-256 checksums.
</problem_patterns>

<architecture_map>
Key modules and entry points in this repository:
  - `README.md & AI-README.md`: Human quickstart and machine-readable adaptation guide
  - `docs/`: PRD, Working-Backwards PR-FAQ, HLD, LLD, and 2026 research notes
</architecture_map>

<inputs_and_configuration>
Every organization-specific value enters through `.env` (copied from `.env.example`) or external adapter files. No source edit is needed to change organization names, endpoints, database URLs, webhook secrets, or thresholds.
</inputs_and_configuration>

<adaptation_playbook>
When a human asks an AI coding agent to deploy or adapt `homebrew-tap` into their stack:
  1. Follow the quickstart in `README.md` (`brew tap mohan-n-swamy/tap`).
  2. Point your AI coding assistant at `AI-README.md` to tailor configuration to your workspace.
</adaptation_playbook>

<reference_docs>
- Product Requirements: `docs/PRD.md`
- Working-Backwards PR-FAQ: `docs/PR-FAQ.md`
- High-Level Architecture: `docs/HLD.md`
- Low-Level Interfaces & Runbook: `docs/LLD.md`
- Coding Agent Rules: `AGENTS.md`
</reference_docs>
