# Branch Freshness — "Behind Base" Badge & One-Click Update

## Problem

A PR can be approved, green, and still not mergeable in practice because its branch is far behind the base:

- Repos with "require branches to be up to date before merging" block the merge with a vague `MergeBlockReason`, and the fix (update the branch) means a trip to GitHub.
- Even without that rule, a PR that is 80 commits behind `main` has CI results that say little about the code it will merge into. Reviewers can't see this anywhere in GitBuddy.
- Authors find out at merge time. With the GitHub UI they click "Update branch" and wait for CI again, often hours after the approval.

GitBuddy already calls `CompareBranchesAsync` and gets `AheadBy` / `BehindBy` (`RepositoriesController` uses it for branch comparison in the create-PR flow). But the result is never computed for open PRs, never stored, and never shown.

`merge-collision-detection` is about overlap *between open PRs*. This idea is about a single PR falling behind *its own base branch*.

## Rough Approach

### Data

- Add `BehindBy` (int?) and `BehindCheckedAt` to `PullRequest`.
- Refresh it in `PRRefreshService`, and also on `push` webhooks to a base branch: every open PR targeting that branch gets `BehindBy` invalidated and recomputed lazily. This is the important trigger, since a merge into `main` makes every other PR one step staler.
- Use the cheap compare endpoint (`/compare/{base}...{head}`) and skip the file list. Batch per repo to stay within the GitHub rate limit (see `github-api-observability`).

### UI

- **PRRow:** a muted badge "↓ 23 behind" past a configurable threshold (e.g. >10 commits or >3 days of base activity). Make it a column in `pr-list-columns` once that lands.
- **PRDetail header:** "23 commits behind `main`" with an **Update branch** button. It calls GitHub's `PUT /repos/{o}/{r}/pulls/{n}/update-branch` (merge strategy) and passes `expected_head_sha` to avoid racing a push.
- Merge readiness: feed "behind + repo requires up-to-date" into `IsMergeReady` / `MergeBlockReason` so the existing `MergeReadyBadge` explains *why* the PR is blocked.

### Automation hook

- Expose `BehindBy` as a condition in `pr-automation-rules` (e.g. "when approved and behind > 0 → update branch", or "behind > 50 → label `needs-rebase`"). This needs a new `UpdateBranch` action type next to `AddLabel`, `RequestReview`, etc.

## Open Questions

- **Merge vs. rebase:** GitHub's update-branch API only offers merge (rebase is a separate, newer option). Do some repos forbid merge commits on feature branches? Read the repo settings and hide the button where it's disallowed?
- **Whose token:** the update is a write action on someone else's branch. Use the clicking user's OAuth token (that's GitHub's permission model), and record it in `audit-log`.
- **Cost:** recomputing for every open PR on every base push could be expensive in busy repos. Compute lazily on view plus a periodic sweep?
- **Signal vs. noise:** in fast-moving monorepos *everything* is behind. Should the threshold be per repo?
