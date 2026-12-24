# Changelog

All notable changes to the OffCode Security Audit Playbook for AI Coding Agents are recorded here. Newest first.

## 2026-12-24

### Added

- **Quick route** for small projects: `reference/quick-route.md` and prompts `quick-1.md` … `quick-4.md` (4 conversations instead of 12). Each underlying session still writes its own `phase-NN-*.md`. The human confirms the ASVS level and NOT APPLICABLE stages after quick-1.
- **Tool runs:** `reference/tool-runs.md`. In an audit session the default is not to run scanners; the agent proposes the exact command and the user approves each one. Read-only only; no installs or code sent out; raw output is not a finding.
- **Audit hygiene:** `reference/audit-hygiene.md` and optional `prompts/challenge.md`.
  - Clean clone of the shipped commit; session 01 records `git status`, SHA, and untracked `.env*`.
  - CRITICAL/HIGH need a shown trigger before any code change (`Trigger:` field, or `NONE` = suspicion).
  - Git history is separate from the working tree (gitleaks Git mode, not `--no-git`).
  - New conversation, and if possible a different model from the one that wrote the code.
  - Secret scanning and lockfile SCA belong in **CI as required checks that block merge**; a one-off local run is not a substitute. Missing CI is a finding; workflows are added in remediation.
  - Coding agents use a repo-scoped token (fine-grained PAT or GitHub App), not the user's PAT. This is not the workflow `GITHUB_TOKEN`.
- Appendix A: CI secret scan + lockfile audit blocking merge; coding-agent Git credentials scoped to one repo.
- `pip-audit` named with `npm audit` in stage 12b and tool-runs.
- `AUDIT_PROGRESS.md` template: route, tool-run approvals, commit SHA, dirty/clean tree, models, Git history scan.

### Changed

- Stage 12b vs read-only: scanners run only with per-command approval (`AGENTS.md`, session 10, Rule 6).
- Sessions 06, 08, 09, 10, 11, 12 and related prompts: required CI checks, agent-added dependencies, scoped Git credentials, history vs working tree, reproduce-before-fix, no APPROVED on a working-tree-only secret scan.
- How to use, `README_MODULAR.md`, `prompts/README.md`, and the single-file copies updated for the above.

### Fixed

- `OffCode Security Audit for ai agents.md` and `docs/security-audit/SECURITY_AUDIT_FULL.md` are byte-identical again (they had differed by one blank line).

## Earlier

- First public release: modular edition with 12 sessions, prompts, `AGENTS.md`, `CLAUDE.md`, Cursor rule, templates, and the single-file playbook.
