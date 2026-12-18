# Code review

Report defects introduced or worsened by the change. Mention unrelated pre-existing risks only as context when they materially affect approval.

## Checks

- Check compatibility with existing APIs, data, and documentation. For non-trivial changes, verify that tests would catch regressions, including edge cases.
- Trace changes to permissions, external inputs, sensitive data, and migrations for security or integrity regressions.
- Check hot paths, I/O, and work that scales with input size for material performance or resource regressions.

## Output

Combine observations with the same cause and fix. Use these groups in order, omitting empty ones.

- **[Must Fix]** — Block the change. Explain the material risk, such as a behavior regression, a security or data integrity issue, a compatibility break without a migration plan, or inadequate regression coverage for high-risk behavior.
- **[Should Fix]** — Explain why a safely deferrable issue merits follow-up, such as a low-risk defect, costly duplication, or meaningful test gap.
- **[Nice to Have]** — Include only optional improvements with a concrete benefit. Identify the misunderstanding, misuse, or maintenance cost behind readability suggestions. Omit preferences and speculation.

Recommend approval directly when there are no blocking findings and the evidence supports it. State any outstanding material checks that affect the recommendation.
