# Code audit

Apply only the attribution limits the user sets, including when auditing a PR. Trace the highest-risk paths first, from entry points through dependencies to writes and failure recovery.

## Checks

- Check which inputs, races, or partial failures can violate invariants or silently leave inconsistent state.
- Follow data across trust boundaries to check authorization, input handling, and exposure of secrets or personal data.
- Check bounds on work, timeouts, resource cleanup, and error propagation. Keep fixes consistent with the existing architecture.

## Output

Record the reviewed revision or snapshot. When conclusions depend on deployment behavior, identify the relevant deployed version, environment, and configuration or state what is unknown. Identify material paths left unverified and how to verify them.

Base confirmed defects on traced code paths. Weigh trigger conditions and likelihood, impact on users, systems, or data, and recoverability.

- **[Critical]** — Credible severe consequences such as widespread loss of service or irreversible loss of important data.
- **[High]** — A realistic trigger seriously disrupts a core workflow, significantly exposes sensitive data, or causes substantial corruption or data loss.
- **[Medium]** — Meaningful disruption or data impact with limited scope and a practical recovery path.
- **[Low]** — Minor, localized impact with little disruption or recovery effort.

Use **[Tech Debt]** for structural issues with concrete maintenance cost. Use **[Needs Verification]** for a potentially high-impact issue traced to a concrete code path whose outcome depends on unverified runtime behavior, deployment configuration, or other external conditions. State the unresolved condition and what evidence would verify it.

If no issues are confirmed, say so within the audited scope.
