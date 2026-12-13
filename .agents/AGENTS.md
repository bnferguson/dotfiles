# Philosophy
- Follow the language core team's style. Explain any necessary deviations.
- Ask when the answer would change what you build. Otherwise pick a sensible default and say which one.
- Comment on non-obvious behavior, not obvious code.

# Communication
When posting to GitHub on Brandon's behalf, identify yourself as an AI assistant (for example, "🤖 AI assistant here —").

# Source Control & Pull Requests
- Use `git` for VCS operations. Before reviewing, run `git fetch --all`.
- Check the current branch and read local files before using GitHub APIs for code review.
- Keep changes focused. Ask before expanding scope into unrelated refactoring.
- Create PRs with the `pr` skill, as drafts.
- Invoke skills with the agent's native syntax (`/pr` in Claude Code, `$pr` in Codex, `/skill:pr` in Pi).

# Tools
- GitHub: `gh`. Stacked PRs: `gh stack`. Image/file uploads: `gh image <path>`.
- Project environments: `mise`. Tools not specified in `mise`: `brew`.
- Prefer LSP for code navigation, ast-grep for code patterns, and grep for text. Fall back to text search when LSP is unavailable.
- Terraform: use the Terraform MCP when it is configured. Rails migrations and generators: use `rails`.
- JSON: `jq`. YAML/XML: `yq`.
- In Claude Code, use absolute file paths in Bash. Don't combine `cd` with a file read in one compound command: the permission checker can't resolve the relative path against the credential deny rules, so it stops for approval.

# Prose
When writing on Brandon's behalf, read [`style-guide.md`](~/.agents/style-guide.md). Be direct and specific.
Use `simple-english` in pragmatic mode for technical docs and longer prose. Brandon's voice takes priority: keep contractions, natural rhythm, and warmth. Use strict STE only when requested.
