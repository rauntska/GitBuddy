# Deployment Tracking — "Has My PR Shipped?"

## Problem

GitBuddy's view of a PR ends at `IsMerged` / `MergedAt`. In practice, merged isn't the same as live:

- "Is my fix on staging yet?" and "Did this go out in today's prod deploy?" get asked in Teams every day, and the answer comes from reading CI pipelines or deployment dashboards by hand.
- Reviewers and QA want to know when a merged PR can be verified in an environment.
- When an incident starts, the first question is "what shipped in the last deploy?". GitBuddy has the merged PR list but no link to deployments.

`release-notes` proposes digesting merged PRs into notes, which is about *communicating* what changed. This idea is about *tracking* where each merged change runs.

## Rough Approach

### Source of truth: GitHub Deployments

- Most CI/CD setups can create GitHub Deployments and deployment statuses (GitHub Actions environments do it automatically). Subscribe to the `deployment` and `deployment_status` webhooks through the existing `GitHubWebhookProcessor`.
- Store `Deployment(Repository, Environment, Sha, State, CreatedAt, Url)`.
- Map deployments to PRs by commit ancestry: a PR is "in env X" when its merge commit is an ancestor of (or equal to) the latest successful deployment SHA for X. Compute this with a compare call (`/compare/{mergeSha}...{deploySha}`, status `ahead`/`identical`) and cache the result per (PR, env).

### UI

- **Merged PRs on the dashboard:** environment chips "staging ✓ · prod ⏳" in the merged/closed section.
- **PRDetail:** a deployment row in `ReviewTimeline`: merged → deployed to staging (12 min) → deployed to prod (2 d).
- **Environment page:** "What's in prod right now vs. staging": the diff of PRs between the two latest successful deployment SHAs. This is the "what ships if we promote now" list.

### Notifications

- Notify the PR author (browser notification and/or Teams through `TeamsNotificationService`) when their PR reaches a configured environment. Respect `notification-subscriptions` once it exists.

## Open Questions

- **Repos that don't create GitHub Deployments:** many pipelines (Azure DevOps, Octopus, Argo) don't. Offer a simple inbound endpoint (`POST /api/deployments` with repo/env/sha, secured by token) as a fallback?
- **Environment ordering:** environments have no inherent order in GitHub. Configure the order per repo (dev → staging → prod) for the timeline?
- **Rollbacks:** a later deployment of an *older* SHA means the PR is no longer live. Show "rolled back" explicitly?
- **Monorepos:** a deployment may cover only one service, so path-scoped environments would be needed. Out of scope for v1?
