---
name: gitlab-resolve-addressed-comments
description: Verify review fixes on the current GitLab merge request head before resolving the corresponding discussions.
---

# Resolve addressed GitLab discussions

1. Confirm the merge request, current source commit, and permission to resolve
   discussions. Read each unresolved discussion in full using the available
   GitLab client.
2. Match each review request to the current source, a relevant test, or a
   documented reviewer decision. Check that fixes have reached the merge
   request branch.
3. Resolve discussions with sufficient evidence. Leave ambiguous requests,
   partial fixes, and failed verification open.
4. Confirm the resulting discussion state and report which requests remain
   open. Follow repository conventions for any external comments.
