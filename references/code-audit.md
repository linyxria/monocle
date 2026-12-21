# Code audit

Apply only the attribution limits the user sets, including when auditing a PR. Trace the highest-risk paths first, from entry points through dependencies to writes and failure recovery.

## Checks

- For stateful paths identify what must hold, when it must hold, and which writers can violate it. Try short sequences involving retries, reordered completions or partial failure. Distinguish allowed intermediate states from externally visible violations.
- Group past defects in scope by violated rule. For stateful property-based tests, consider comparing each observable transition with a simple reference model.
- For critical interactions that examples miss, model the relevant transitions and search for a short counterexample. Map it back to reachable code. State proof assumptions and model bounds. Passing samples or finding no counterexample does not prove a universal claim.
- Follow data across trust boundaries to check authorization, input handling, and exposure of secrets or personal data.
- Check bounds on work, timeouts, resource cleanup, and error propagation. If the architecture itself permits the failure, explain which ownership or boundary change would prevent recurrence.

## Output

Record the reviewed revision or snapshot. When conclusions depend on deployment behavior, identify the relevant deployed version, environment, and configuration or state what is unknown. Identify material paths left unverified and how to verify them.

Base confirmed defects on traced code paths. Weigh trigger conditions and likelihood, impact on users, systems, or data, and recoverability.

- **[Critical]** — Credible severe consequences such as widespread loss of service or irreversible loss of important data.
- **[High]** — A realistic trigger seriously disrupts a core workflow, significantly exposes sensitive data, or causes substantial corruption or data loss.
- **[Medium]** — Meaningful disruption or data impact with limited scope and a practical recovery path.
- **[Low]** — Minor, localized impact with little disruption or recovery effort.

Use **[Tech Debt]** for structural issues with concrete maintenance cost. Use **[Needs Verification]** for a potentially high-impact issue traced to a concrete code path whose outcome depends on unverified runtime behavior, deployment configuration, or other external conditions. State the unresolved condition and what evidence would verify it.

If no issues are confirmed, say so within the audited scope.
