# Reference: Running security tools in an audit

> OffCode Security Audit Playbook, modular edition. Applies to [stage 12b](../sessions/session-10-testing.md#15b-stage-12b-automated-security-testing) and to any session that wants to run a scanner. It resolves the apparent conflict between the read-only rule (Rule 6, `AGENTS.md`) and automated testing: **a tool may run only with the user's approval of the exact command.**

## Rules

1. **Default: do not run anything.** The agent proposes commands and marks the results **NOT VERIFIED**. For each proposal list: tool and version, the exact command, what it reads and writes, whether it needs the network, and why it is safe.
2. **Run only what the user approved, one command at a time.** Approval of a tool is not approval of another command. Record the approval in `AUDIT_PROGRESS.md` ("Tool runs approved").
3. **Read-only scanners only.** Examples: `gitleaks detect --no-banner --redact` (Git mode, history), `semgrep --metrics=off --config <local or pinned rules>`, `osv-scanner` against lockfiles, `npm audit --package-lock-only`, `pip-audit`. The scan must not modify the repository, except for report files written under `docs/security/`. `gitleaks detect --no-git` is the working tree only and does **not** cover Git history; record history as NOT VERIFIED unless a Git-mode scan (or equivalent) was approved and run. See [audit-hygiene.md](audit-hygiene.md). These local runs do not replace required CI checks (hygiene item 5).
4. **No installs or builds without separate permission.** Installing a scanner is a supply-chain action: pin the version, check the source, prefer an isolated environment (container or VM). No `npm install`, build hooks, repository scripts, or test suites you do not understand (Rule 7).
5. **No code leaves the machine.** Do not use cloud scanning, uploads, or telemetry (for example Semgrep `--metrics=off`; no hosted SAST). Never print secrets; a scanner's output is redacted or referred to by location.
6. **No active attacks.** DAST, fuzzing, load, and exploitation tests need explicit permission for a named non-production environment (Rule 6). Never run them against production or third parties.
7. **Record the run.** In the phase file: exact command, tool version, environment, date, result, and errors. A tool that was not run is **NOT VERIFIED**.
8. **Raw output is not a finding.** Assess every tool result by hand, with `file:line` evidence, before recording it in `FINDINGS.md`.

## Proposal template

```text
Tool / version:
Command:
Reads / writes:
Network needed (yes/no, where):
Why it is safe:
Approved by user (yes/no):
```

[Back to master](../SECURITY_AUDIT.md#modules)
