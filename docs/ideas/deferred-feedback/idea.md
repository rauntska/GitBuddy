# Deferred Feedback — Review Threads → Follow-up Issues

## Problem

Many review comments end in "good point, but not in this PR". The thread gets resolved (so the PR can merge) and the feedback is effectively lost:

- The promise lives only in a resolved thread that nobody reopens. GitBuddy's review threads (`ReviewThread`, `use-thread-actions`) make resolving one click and offer nothing for "defer".
- Reviewers learn that "follow-up" means "never", so they start blocking PRs over things that could have been follow-ups, which slows everything down.
- Leads have no view of accumulated deferred work per repo or per author.

`linked-issues` covers linking a PR to issues that *already exist* (closing keywords, Jira keys). Nothing turns review feedback *into* a tracked item.

## Rough Approach

### Defer action on a thread

- New thread action next to Resolve: **Defer to issue…**
- It opens a small form prefilled with:
  - title: first line of the root comment (editable)
  - body: the comment text, the file/line permalink at the PR head SHA, a link back to the thread, and the PR number
  - assignee: the PR author by default; labels: `follow-up` (configurable per repo)
- On submit: create the GitHub issue with the user's token, reply in the thread "Deferred to #123", then resolve the thread. All three happen as one action, so the trail is never half-done.

### Tracking

- Store `DeferredFeedback(ReviewThreadId, PrId, IssueNumber, Repository, CreatedBy, CreatedAt)`.
- Keep the issue state current through `issues` webhooks (open/closed). The webhook pipeline already exists; this adds one event type.
- **PRDetail:** a "Deferred (3)" chip that lists the follow-ups, including after merge.
- **Dashboard / analytics:** open deferred items per repo and per author. Age of the oldest open one is a decent tech-debt signal for `pr-analytics`.

### Jira variant

- If `linked-issues` ever gets Jira credentials, the same action could target Jira instead. Keep the target pluggable, but ship GitHub Issues first.

## Open Questions

- **Repos without Issues enabled:** some orgs track work only in Jira. Hide the action, or fall back to a GitBuddy-local "deferred item" list with no external issue?
- **Batching:** a review with 5 deferrable nits should probably produce one issue with a checklist rather than 5 issues. Offer both?
- **Who can defer:** only the PR author (who is accepting the debt), or the reviewer too?
- **Merge gating:** should a PR with deferred items need anything extra, or is deferral exactly the release valve that lets it merge?
