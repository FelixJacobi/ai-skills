---
name: mr-comment-thread-context
description: Interpret merge request review comments in their full discussion and revision context before proposing or verifying a fix.
---

# Read review threads in context

1. Read the merge request goal and current branch revision.
2. For each unresolved discussion, read the complete thread, including line
   references, later replies, and decisions. Locate the corresponding code on
   the current branch when the original line has moved.
3. Write down what the reviewer expects and which evidence would satisfy it.
   Reconcile contradictory or superseded comments with the later decisions.
4. Compare the current implementation and tests with that expectation. Keep
   partial, ambiguous, and still-open work visible.
5. Report the result by discussion. A commit, test run, or reasoned conclusion
   can serve as evidence. Change discussion state only when that action is
   within the authorised scope.
