## Pending-review contract

Query the PR and the authenticated viewer's pending review before writing.

- **No pending review.** Use GitHub's create-review API or GraphQL
  `addPullRequestReview`. Pass `HEAD_SHA` and omit the review event. Send PR-wide
  feedback in `body` and any code-specific findings as inline threads in the
  same request. When all feedback is PR-wide, send the body alone.
- **Pending review on `HEAD_SHA`.** Keep the viewer's existing body and threads.
  Read the current body before appending new PR-wide feedback and skip points
  already present. Add new inline threads using `addPullRequestReviewThread`
  with the existing `pullRequestReviewId`. Compare `path`, `line`, `side`, and
  `body` to skip exact duplicates. The standalone comment endpoint publishes
  immediately and is outside this workflow.
- **Pending review on another commit.** Leave it intact and report which
  commit it targets. The viewer must submit or discard that review before a
  new one can be created on `HEAD_SHA`.

Read back the body, threads, commit, and `PENDING` state. Deliver PR-wide
feedback in chat if the API cannot save or verify the pending body, or if
the user's submission interface is known to discard it. Report what was
verified. Preserve the existing draft and its links. Never attach the
point to a nearby line, recreate the draft, or publish a comment to work around
a body limitation. After a rejected request, re-read the draft. If only the
body update failed or review creation wrote nothing, continue with any genuine
inline findings. If the outcome is uncertain, report it and leave the draft intact.

If extending a review fails after some threads were added, stop and report the
exact partial result. Leave every successful comment pending; do not delete the
review, retry comments whose outcome is uncertain, publish replacements, or
submit the partial review. Re-read the PR head after writing. If it changed
during the mutation window, report that the pending comments target the
recorded `HEAD_SHA` and require revalidation before submission.
