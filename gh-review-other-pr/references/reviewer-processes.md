# Reviewer processes

Before launching, read the [shared Codex adapter](../../review-common/codex.md)
for its command, sandbox and GitHub access. Before checking Claude
authentication or launching, read the [shared Claude adapter](../../review-common/claude.md)
for its command, authentication, model and fallback, permissions, and result
handling. Launch both concurrently, each from the per-run directory with its
prompt on stdin.

Both reviewers read the repository and GitHub and write to neither. Claude gets
the adapter's read set. Codex's sandbox keeps the repository read-only, and its
prompt says that no GitHub write is permitted. A reviewer that could not read
the PR on GitHub did not complete its review. Do not add approval or sandbox
bypass flags.
