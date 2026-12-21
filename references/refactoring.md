# Refactoring and performance

Choose the relevant track. Preserve the public contract, including ordering, errors, side effects and supported versions. Capture representative cases before editing and replay them after. Keep diagnosis and benchmark-only requests read-only.

## What would make this 100× faster?

For substantial optimization, use **100×** as a design question. What work would have to disappear to improve the user-visible metric that much? Measure the baseline and bound the gain if the hottest function became free. If the bound rules out 100×, use it to focus on feasible gains within scope. The user's target determines acceptance.

- Look for a way to remove a whole pass, round trip, synchronization point or repeated computation. Try a different algorithm, representation or ownership boundary. Measure representative sizes first. If the growth rate changes, test a range of sizes and report stress-case gains separately from typical results.
- Compare the strongest credible structural option with the baseline. When alternatives are close, prototype the deciding difference. Keep testing while a material gain remains plausible within scope. Stop when the goal is met, gains disappear into noise, or further progress requires changing a constraint. Name the remaining bottleneck.
- Keep inputs, outputs, environment, cache state and timing boundaries comparable. Verify completed work and errors. Separate profiling from timing. Alternate runs and report counts, medians and ranges. Treat differences within noise as inconclusive. Check whether work moved into startup, memory, storage or another service. Label microbenchmarks and estimates separately from end-to-end results.

## What could we remove without breaking anything?

For substantial simplification, sketch how to remove **50%** of the implementation in scope while preserving existing behavior. Start with the behavior that must remain. Try eliminating a representation, duplicate policy, obsolete adapter or entire layer. Compare the resulting call paths and number of independently mutable states.

- Trace callers including dynamic and external ones. Migrate owned callers together. Retire obsolete paths when compatibility permits. Preserve protections, tests and useful diagnostics.
- Count the same scope before and after, including code moved elsewhere. Line compression, lost coverage and shifted complexity earn no credit. Report what disappeared, what still needs to exist and how equivalence was checked.

These figures guide exploration. A smaller verified improvement is worthwhile. Never widen the task or weaken acceptance to hit a number.
