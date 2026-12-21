---
name: ssh-conventions
description: Use existing SSH aliases and authentication settings for remote checks and transfers, including interactive authentication where required.
---

# Connect over SSH

1. Use the configured hostname or alias and inspect effective settings with
   `ssh -G` when needed. Let the configuration select the account, identity,
   and jump host unless the task calls for an explicit override.
2. Keep host-key verification and the configured authentication path.
   Preserve interactive prompts when authentication requires them.
3. Apply the same alias and settings to transfers. Quote local and remote
   paths independently and keep secrets out of command arguments and logs.
4. Begin with a narrow read-only check when the host or environment is
   uncertain. Confirm the destination before an authorised write or rollout.
