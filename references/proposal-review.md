# Proposal review

Assess technical designs, RFCs, and implementation, refactoring, or migration plans as presented, including drafts shared before code exists. Match depth to scope and risk.

- Check the problem, goals, constraints, and acceptance criteria. Explain material trade-offs.
- Check ownership, contracts, compatibility, dependencies, and failure and recovery paths where relevant.
- Assess security, privacy, data integrity, performance, and resource use for the design and expected workload.
- Assess the validation plan and any required migration, rollout, or rollback. For a critical guarantee, walk through a failure scenario and identify the observable pass condition. Keep proposed checks distinct from evidence already obtained.

Combine observations with the same cause and fix. Use **[Must Fix]** for material issues to resolve before implementation, **[Should Fix]** for worthwhile changes that can wait until implementation or later, and **[Nice to Have]** for optional improvements with a concrete benefit. Keep this order and omit empty groups.

State whether the proposal is ready to implement. Identify material assumptions still needing verification and the evidence that would resolve them.
