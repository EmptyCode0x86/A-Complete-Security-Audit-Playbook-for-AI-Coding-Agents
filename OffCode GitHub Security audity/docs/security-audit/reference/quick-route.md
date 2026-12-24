# Reference: Quick route for small projects

> OffCode Security Audit Playbook, modular edition. A shorter route: 4 conversations instead of 12. Same rules, same evidence requirements, same output files.

## When to use it

Use the quick route only if **all** of these hold. Otherwise use the full route ([session plan](../SECURITY_AUDIT.md#session-plan)).

- One application or library, one or a few developers, no multi-service architecture.
- No payments, health data, special-category personal data, or other critical data (ASVS L1, at most a light L2).
- No large AI-agent system with broad tool permissions or a multi-tenant backend.

**The human decides.** The agent only proposes the ASVS level and the NOT APPLICABLE stages; you confirm them before the next quick session. Record the choice in `AUDIT_PROGRESS.md` (`Route: quick`).

## Session grouping

| Quick | Sessions covered | Modules to read (only these) | Prompt |
| --- | --- | --- | --- |
| Q1 | 01 Kickoff, 02 Architecture | [session-01](../sessions/session-01-kickoff.md), [session-02](../sessions/session-02-architecture.md), [appendix A](appendix-a-checklist.md) | [quick-1](../prompts/quick-1.md) |
| Q2 | 03 Interfaces, 04 Identity, 05 Data and privacy | [session-03](../sessions/session-03-interfaces.md), [session-04](../sessions/session-04-identity.md), [session-05](../sessions/session-05-data-privacy.md) | [quick-2](../prompts/quick-2.md) |
| Q3 | 06 Client/desktop/AI, 07 Network and crypto, 08 Infra and CI/CD, 09 Supply chain | [session-06](../sessions/session-06-client-desktop-ai.md), [session-07](../sessions/session-07-network-crypto.md), [session-08](../sessions/session-08-infra-cicd.md), [session-09](../sessions/session-09-supply-chain.md) | [quick-3](../prompts/quick-3.md) |
| Q4 | 10 Testing, 11 Operations, 12 Final report | [session-10](../sessions/session-10-testing.md), [session-11](../sessions/session-11-operations.md), [session-12](../sessions/session-12-final-report.md), [honesty](honesty-and-evidence.md), [tool-runs](tool-runs.md) | [quick-4](../prompts/quick-4.md) |

## Rules

1. **Every underlying session keeps its own output.** A quick session writes one `phase-NN-<name>.md` per session it covers (for example `phase-03-interfaces.md`, `phase-04-identity.md`, `phase-05-data-privacy.md`), updates `FINDINGS.md`, and marks each underlying session in `AUDIT_PROGRESS.md`. Session 12 reads the same files as in the full route.
2. **NOT APPLICABLE needs a reason.** A stage with no matching component is marked NOT APPLICABLE with a one-line reason (checked by the human), not silently skipped.
3. **Quick does not mean shallow.** Evidence rules (`file:line`, NOT VERIFIED) are unchanged. If a quick session covers more than the context allows, finish the stages in order, write what is done to the phase files, mark the session IN PROGRESS, and continue with [`prompts/continue.md`](../prompts/continue.md).
4. **Tools:** only under [tool-runs.md](tool-runs.md). Without approved commands, scanner results are NOT VERIFIED.
5. **Q4 limits the final report.** Session 12 may not choose APPROVED if essential controls are NOT VERIFIED (see [honesty](honesty-and-evidence.md)). With the quick route and unrun tools, the expected decision is APPROVED WITH CONDITIONS or NOT READY FOR PRODUCTION unless evidence says otherwise. A working-tree-only secret scan is not Git history ([audit-hygiene.md](audit-hygiene.md)). Challenge of findings is optional and not required on the quick route.
6. **Escalate to the full route** if a quick session finds a CRITICAL or HIGH finding in architecture, identity, or data handling that suggests the project is bigger or riskier than assumed.

[Back to master](../SECURITY_AUDIT.md#modules)
