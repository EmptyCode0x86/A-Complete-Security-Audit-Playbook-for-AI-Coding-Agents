# Reference: Audit hygiene

> OffCode Security Audit Playbook, modular edition. Human setup and agent gates so the audit matches the published tree, treats unrepeatable HIGH/CRITICAL items as guesses, scans Git history rather than only the working tree, and does not use the same session or model that wrote the code. Linked from [How to use](../SECURITY_AUDIT.md#how-to-use), [session 01](../sessions/session-01-kickoff.md), [session 08](../sessions/session-08-infra-cicd.md), and [remediation](../sessions/remediation.md).

These are not extra core rules for every session. Items 1, 4, and 5 are mainly the human's job. Items 2 and 3 are agent gates.

## 1. Audit a clean clone (human)

Half the findings can vanish or appear only because the agent sees uncommitted experiments. Before session 01:

- Clone or check out the **commit you intend to ship** into a clean worktree (`git clone` or `git worktree add`). Do not audit the feature branch's dirty working tree.
- Install the playbook in that clone, then start a **new** conversation there.
- Record the commit SHA in `AUDIT_PROGRESS.md`.

**Agent (session 01):** report `git status`, branch, HEAD SHA, and whether the working tree is dirty. List untracked files, especially `.env*`. If the tree is dirty, write in the phase file that findings may not match the published tree, and do not treat uncommitted files as production code unless the user said to include them.

## 2. Reproduce CRITICAL and HIGH before any fix (agent)

A `file:line` citation is not a trigger. Before changing code for a **CRITICAL** or **HIGH** finding:

- Show the request, input, command, or test that produces the issue, in an environment the user has authorized (Rule 6).
- If you cannot show a trigger, the finding is a **justified suspicion**, not a confirmed vulnerability. Leave it OPEN or NOT VERIFIED, record why, and **do not change code**.
- MEDIUM, LOW, and INFORMATIONAL: a call chain with `file:line` is enough when a live trigger would be destructive, need production, or need extra permission.

This is **not** re-verification. Re-verification asks whether the fix holds. This gate asks whether the bug existed.

Every finding records **Trigger:** the request/input/command, or `NONE` (then it is a suspicion).

## 3. Git history and old env files (session 08, tools)

A scanner of the current tree does not see a key that was committed three revisions ago and deleted. Session 08 must treat history as a separate check.

- Search the current tree **and** Git history when Git is available. Without a history pass, mark **Git history: NOT VERIFIED**. A working-tree-only scan (`gitleaks detect --no-git`, grep of HEAD files) is not a history scan.
- Look for deleted or renamed `.env`, `.env.*`, `.env.bak`, `.env.local`, `*.pem`, `id_rsa`, `credentials.json`, and similar paths; commit messages; CI logs in the repo. Reflog only if the user permits it.
- Propose history commands under [tool-runs.md](tool-runs.md), for example `gitleaks detect --no-banner --redact` in Git mode (not `--no-git`). Do not print secrets; give path and commit, and recommend rotation.
- Session 12: a clean working tree is not proof that secrets were never in Git. If history is NOT VERIFIED, do not mark the secrets checklist item PASS, and do not choose APPROVED on that basis.

## 4. Independent auditor (human)

Do not let the session that wrote the feature also grade it. The model that implemented the code is often blind to its own mistakes.

- Start the audit in a **new conversation**, not the implementation thread.
- Prefer a **different model** from the one that wrote the feature. Record both in `AUDIT_PROGRESS.md` (`Implementation model`, `Audit model`).
- On the full route, before remediation of CRITICAL or HIGH findings, optionally run [`prompts/challenge.md`](../prompts/challenge.md) (try to refute each finding). Not required on the quick route.

## 5. Put scanners in CI so nobody has to remember (human)

An audit session that runs gitleaks once is not a control. The next agent commit will skip it. Secret scanning and dependency auditing belong in CI, as **required status checks** that block merge to the default branch. Details: [session 08 stage 10c](../sessions/session-08-infra-cicd.md#13c-stage-10c-cicd-pipeline-protection) and [session 10 stage 12b](../sessions/session-10-testing.md#15b-stage-12b-automated-security-testing).

- **Secrets:** gitleaks or trufflehog in Git mode (history, not `--no-git`). Fail the job on a finding. Missing CI is a finding, not NOT VERIFIED of "we grepped HEAD".
- **Dependencies:** lockfile scan on every change (`npm audit --package-lock-only`, `pip-audit`, cargo audit, OSV-Scanner). Agents add packages nobody has heard of; review new *direct* dependencies in the PR. Prefer blocking merge on new HIGH/CRITICAL issues or unknown packages, not on emptying the entire CVE backlog in one step.
- **Do not rely on the audit agent to run these.** In an audit session, scanners still follow [tool-runs.md](tool-runs.md) (per-command approval). The durable control is CI.
- **Coding-agent credentials:** do not give the agent your user PAT. Use a fine-grained token or GitHub App for **one repository**, least privilege, short expiry ([session 06](../sessions/session-06-client-desktop-ai.md#9c-stage-6c-artificial-intelligence-llms-and-agents)). This is not the same as the workflow `GITHUB_TOKEN`.

Audit sessions stay read-only: if CI or a scoped token is missing, record a finding. Adding workflows happens in remediation, when the user asked for that finding.

[Back to master](../SECURITY_AUDIT.md#modules)
