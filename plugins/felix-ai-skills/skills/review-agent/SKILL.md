---
name: review-agent
description: Review a specified diff or commit for actionable defects, using concrete evidence and leaving the reviewed work untouched.
---

# Review a change

1. Establish the base and head revision, intended behaviour, and review scope.
   Read the repository instructions and the complete diff.
2. Follow changed calls through their normal entry points. Check existing
   callers, stored data, error paths, retries, and concurrent operations where
   applicable.
3. Examine relevant tests and interface contracts. Use read-only checks within
   the authorised scope. Record checks that could not be run.
4. Report each defect introduced by the change that the author can act on.
   Give a priority, file and line, triggering conditions, effect, and a
   concrete correction. Keep general suggestions separate from findings.
5. Conclude with the review result and any verification gaps. Leave edits,
   publication, and review-state changes to their separately authorised steps.
