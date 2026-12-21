---
name: git-commit-signing
description: Preserve configured Git commit signing, identity, and hooks when creating, amending, or retrying commits.
---

# Sign Git commits

1. Inspect the intended staged files and the repository's effective signing
   settings. Preserve the configured identity and hooks.
2. Sign when requested or configured. If signing needs access to a local
   agent, hardware token, or pinentry, use the execution environment and
   approval mechanism provided by the client.
3. On failure, identify whether the issue is the agent, key, pinentry, or
   hardware token. Retry once when the cause is recoverable. Ask for user
   interaction when a PIN or physical action is required.
4. Confirm the commit was created and use Git's signature status to report
   what you verified. Preserve the signing requirement on retries.
