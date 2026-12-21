# Development

- Start with a concrete success case and a case that must still fail or stay unchanged. Find the real caller, the source of truth and the closest working example. Check why unusual constraints exist before carrying them forward.
- When the shape is uncertain, compare the straightforward extension with a design that makes an entire class of failures impossible. If the choice turns on behavior, try the distinguishing part in isolation. Let the result settle it.
- Model valid states directly. Validate external data where it enters, keep domain decisions independently testable and derive views from authoritative state. Before adding coordination, see if the writers can own separate state.
- Build a working path through the real consumer early. For large changes, verify each usable slice before propagating it. For bulk edits, use a repeatable transformation and check the resulting inventory for omissions and unexpected matches.
- Test observable behavior. Prove the check detects the wrong answer with a known failure or negative control. For recurring errors, prefer a type, constraint, test or targeted lint that prevents recurrence. Keep the mechanism proportional to the failure.
- Run the changed path and inspect its output and side effects. Remove scaffolding, redundant branches and temporary workarounds introduced during the task. Preserve unrelated edits and existing external contracts unless the user requested a change.
