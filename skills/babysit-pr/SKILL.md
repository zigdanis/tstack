---
name: babysit-pr
description: Watch a pull request or merge request until it can land. Use it on your own, without being asked, whenever you push a PR or MR and are told to follow, watch, track, "следи", or wait for CI, review, or a merge; and whenever the user says monitor, watch, or babysit a PR.
---

# Babysit PR

Watch one PR or MR until it is ready, handle what arrives, then stop.

## Watch

Never write your own polling loop or `sleep`. Use one watcher per PR.

- **T3 Code:** handle the current checks and comments first, then call
  `watch_pull_request` and end your turn. It wakes you on a failed check,
  green checks, a comment, a review, or a conflict. Only the thread that owns
  the PR watches it; delegated children never do. Call `unwatch_pull_request`
  before you hand off or ask the user something.
- **Elsewhere:** run `scripts/pr-wait <pr> [--repo owner/name] [--until ready|green|any-change]`
  from this skill's directory (`ready` is the default). In Claude Code run it
  with Monitor (`timeout_ms: 3600000`). Start it again after each push.

When an event needs no action, say nothing. Never post "still waiting".

## Handle events

- Act only on checks and comments newer than the latest push.
- Check each bot finding against the source. Fix real bugs and CI failures.
  Reply with a written reason when you decline a finding, using
  `leaving-pr-comments`.
- Keep the PR the size the goal needs. Decline small extras and list them as
  follow-ups.
- Rebase when the base moves and touches this PR's files, or the PR goes
  BEHIND or DIRTY.

## Stop

Stop when the merge gate passes on the latest head. Merge only if the user
asked for it; otherwise say the PR is ready. Before a merge, fetch and check
again, and never merge a BEHIND or DIRTY PR.

If GitHub's GraphQL rate limit is used up (`gh api rate_limit`), read PRs with
`gh api repos/<owner>/<repo>/pulls/<n>` and wait for the reset with one
background command.
