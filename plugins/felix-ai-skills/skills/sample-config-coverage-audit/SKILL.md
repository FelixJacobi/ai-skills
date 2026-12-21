---
name: sample-config-coverage-audit
description: Audit example configuration against supported settings and their real consumers, including defaults and version differences.
---

# Audit configuration examples

1. Identify the configuration schema, parser, defaults, and version being
   documented. Trace each relevant setting to its consumer.
2. Inventory example keys, accepted types, and values. Compare them with
   supported settings and note scoped, deprecated, or conditionally available
   options.
3. Report missing, stale, and invalid examples with evidence. Distinguish
   common cases that examples should teach from advanced cases that belong
   in reference documentation.
4. Validate examples with the supported parser or an available dry run.
   Preserve safe example values and avoid copying live credentials or hosts.
