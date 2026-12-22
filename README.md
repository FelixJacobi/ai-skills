# Felix AI Skills

Reusable agent skills for software development and operations. Each skill is a
standalone `SKILL.md` file. Use the marketplace manifest with a compatible
client or import individual skill directories using your client's skill setup.

## Skills

| Skill | Use it to |
| --- | --- |
| [Review a change](plugins/felix-ai-skills/skills/review-agent/SKILL.md) | Find and substantiate actionable defects. |
| [Read review threads](plugins/felix-ai-skills/skills/mr-comment-thread-context/SKILL.md) | Interpret review requests in context and track what remains open. |
| [Resolve GitLab discussions](plugins/felix-ai-skills/skills/gitlab-resolve-addressed-comments/SKILL.md) | Verify fixes on the current branch before resolving discussions. |
| [Sign Git commits](plugins/felix-ai-skills/skills/git-commit-signing/SKILL.md) | Preserve the configured signing, identity, and hooks. |
| [Connect over SSH](plugins/felix-ai-skills/skills/ssh-conventions/SKILL.md) | Work with existing SSH aliases, identities, and authentication. |
| [Continue a Codex profile thread](plugins/felix-ai-skills/skills/codex-profile-threads/SKILL.md) | Find the owning profile and use its running app server. |
| [Capture knowledge](plugins/felix-ai-skills/skills/knowledge-capture/SKILL.md) | Turn verified lessons into maintainable instructions. |
| [Search knowledge](plugins/felix-ai-skills/skills/knowledge-search/SKILL.md) | Find relevant notes within the authorised scope and verify them. |
| [Audit configuration examples](plugins/felix-ai-skills/skills/sample-config-coverage-audit/SKILL.md) | Compare example settings with the supported configuration interface. |

The skills use the tools and authorisations available in the active environment.

The [GitLab project](https://git.jacobi-bs.de/ai/skills) is the source of truth.
[GitHub](https://github.com/FelixJacobi/ai-skills) mirrors the repository.

## License

[MIT](LICENSE)

## Install from a local checkout

Run these commands from the repository root for the clients you use, then
start a new session to load the skills.

| Client | Commands |
| --- | --- |
| Codex | `codex plugin marketplace add "$PWD"` and `codex plugin add felix-ai-skills@felix-ai-skills` |
| Claude Code | `claude plugin marketplace add "$PWD"` and `claude plugin install felix-ai-skills@felix-ai-skills --scope user` |
| Antigravity CLI | `agy plugin install "$PWD/plugins/felix-ai-skills"` |
