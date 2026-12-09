# Claude review process

Before launch, read [authentication](../../agent-guidance/claude-auth.md) and
[model/fallback policy](../../agent-guidance/claude-model.md).
Resolve these links from this file's canonical directory.

Use a trusted directory and configuration: `--print` skips workspace trust.
Apply the caller's tool, permission, and mutation limits. Report blocked access
without approval or sandbox bypass flags.

```bash
env -u CLAUDE_CODE_OAUTH_TOKEN -u ANTHROPIC_API_KEY -u ANTHROPIC_AUTH_TOKEN \
  claude --print --model fable --fallback-model opus,sonnet --effort xhigh \
  --no-session-persistence --output-format json
```

## Permissions

`--print` denies every tool that is not allowed, and nobody answers a prompt.
Launch from the per-run directory with `--add-dir "$REPO_ROOT"` and pass the
set that the calling workflow permits through `--allowedTools`:

- **Read set:** `Read,Grep,Glob,Bash(git -C:*),Bash(gh pr view:*),Bash(gh pr diff:*),Bash(gh issue view:*)`.
  It reads the repository and GitHub and grants no edit and no GitHub write.
- **Comment set:** the read set plus `Bash(gh api:*)`, only where the workflow
  lets the leaf write to GitHub. The allowlist cannot narrow `gh api` to one
  endpoint, so the prompt's write limit is the only limit: state the permitted
  writes exactly.

Claude loads no project instruction file from an added directory: name the
repository's instruction file in the prompt. Give the leaf the repository's
absolute path and have it inspect with `git -C` and file reads. Have it start
with one GitHub read of the PR and report a failure instead of reviewing
without it. After the run, read `permission_denials` in the JSON result: a
denied call means missing access, so report what the leaf could not read or
write.

## Result

Use top-level `result` as review text. Report the configured candidate from
`modelUsage`, excluding auxiliary models. Update aliases with canonical
`claude-model.md`.
