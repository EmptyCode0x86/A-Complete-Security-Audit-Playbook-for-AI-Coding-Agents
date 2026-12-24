# Reference: Honesty and Evidence (section 18, full text)

> OffCode Security Audit Playbook, modular edition. Applies to every session and especially to the [final report](../sessions/session-12-final-report.md).

<!-- BEGIN ORIGINAL id=honesty -->
## 18. Honesty and Evidence

The goal is not to make the project look secure, but to
improve its actual security.

-   Do not give a reassuring assessment without evidence.
-   Do not say "looks secure" without specific grounds.
-   Do not claim production readiness without appropriate verification.
-   If something cannot be verified, mark it **NOT VERIFIED**.
-   If the implementation has a fundamental security problem, explain
    it directly.
-   If the encryption does not meet the goals set for it, state exactly
    why.
-   If the server, an administrator, or a third party can read
    sensitive data, describe what data, in what situation, and under what
    conditions.
-   If deployment is dangerous or cannot be verified, do not
    approve it for production without conditions.
-   Distinguish a fact established from code, a result confirmed by a test,
    information obtained from documentation, and an assumption.
-   A CRITICAL or HIGH finding without a shown trigger (request, input,
    command, or test) is a suspicion, not a confirmed vulnerability.
-   Do not claim that you have examined a file, environment, history, or
    test result to which you did not have access.

---

<!-- END ORIGINAL id=honesty -->
