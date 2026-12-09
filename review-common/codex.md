# Codex review process

Launch from the per-run directory and keep the repository outside the working
root:

```bash
printf '%s\n' "$CODEX_REVIEW_PROMPT" |
  codex exec --ephemeral --json --skip-git-repo-check \
    --sandbox workspace-write \
    -c 'sandbox_workspace_write.network_access=true' \
    -C "$RUN_DIR" -
```

The `read-only` sandbox has no network, so `gh` and every GitHub read fail in
it, and `codex exec` rejects each approval request because nobody answers it.
`workspace-write` with network access reaches GitHub. Its writable area is the
working root and the temporary directories, so with the run directory as the
root a write to the repository fails in the sandbox. Do not use
`--approve-for-me`, `danger-full-access` or a bypass flag: each lets a command
leave that boundary.

- Give the leaf the repository's absolute path and have it inspect with
  `git -C` and file reads. Codex loads no project instruction file from another
  working root: name the repository's instruction file in the prompt.
- The sandbox does not limit what `gh` writes on GitHub. The prompt's write
  limit is the only limit there, so state the permitted GitHub writes exactly,
  or that there are none.
- Confirm that the startup banner's `sandbox:` line reports network access. If
  the installed version rejects the override, stop this reviewer and report it.
- Have the leaf start with one GitHub read of the PR and report a failure
  instead of reviewing without it. `approval request failed` in the output means
  that a command was blocked: report what the leaf could not read or write.
