# Review Presence & "I'm On It" Claims

## Problem

Review attention is wasted on two fronts, and nothing in the dashboard tells reviewers about the other:

- **Duplicate first reviews.** Two reviewers on the same team pick up the same `AwaitingReview` PR within minutes of each other. Both read the full diff; one of them could have taken the next PR in the queue instead. Team review requests (`ReviewerManager` supports user *and* team reviewers) make this worse, since "the team" was asked and everyone on it sees the request.
- **Invisible in-progress reviews.** A review that's half-done lives only in the reviewer's browser (and maybe a `PendingReview`). To the author and everyone else the PR still looks untouched, so they nudge, re-request, or ping in Teams for nothing.

The plumbing is mostly there: `PRHub` already has per-PR rooms (`JoinPRRoom` / `LeavePRRoom`, group name `pr-{id}`) that `PRDetail` joins to get live updates. Those rooms already know who is looking at a PR. GitBuddy just doesn't show it.

`reviewer-availability` deals with *days* (OOO, limited capacity). This idea deals with *minutes*: who is reviewing this PR right now.

## Rough Approach

### Live presence (passive)

- Track `ConnectionId → (UserId, PrId)` when a client joins or leaves a PR room (in memory, or a Redis/backplane-friendly store if we ever scale out SignalR).
- Broadcast a `PresenceChanged(prId, viewers[])` event to the room and to the dashboard. Debounce it so tab switching doesn't flap.
- **PRDetail header:** avatar stack "👀 Alice, Bob viewing".
- **PRRow:** a small eye indicator with a tooltip when anyone other than me has the PR open.

### Explicit claim (active)

- A **"I'm reviewing this"** action in `PRDetail` and in the quick-actions `ContextMenu`. It sets a soft claim with an expiry (default 2 h, cleared automatically when that user submits a review).
- Claimed PRs show "🔒 Alice is reviewing (35 min)" on the row. Others can still open and review it: the claim is advisory, never a lock.
- Optional: drop claimed PRs to the bottom of *my* priority sort if someone else holds the claim (interacts with `PriorityService`).

### Storage

- Presence is ephemeral and lives in memory only.
- Claims are a tiny table `ReviewClaim(PrId, UserId, ClaimedAt, ExpiresAt)`, or columns on `PullRequest` if one claim per PR is enough.

## Open Questions

- **Privacy:** is "Bob is looking at this PR right now" fine for everyone, or should presence be opt-out in user settings? (Claims are deliberate, so they're fine. Passive presence is more sensitive.)
- **Multiple claimants:** one claim per PR, or allow several ("Alice + Bob reviewing") for PRs that need two approvals (`RequiredApprovingReviews`)?
- **Idle detection:** a tab left open overnight shouldn't count as presence. Use the Page Visibility API plus an idle timeout?
- **Teams integration:** should a claim post into the PR's Teams thread, or is that noise?
- **Analytics:** claim → review-submitted time is a real "review effort" metric. Is it worth recording?
