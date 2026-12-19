# Path-Based Review Checklists

## Problem

Some changes need specific things checked, and reviewers forget them under time pressure:

- A diff touching `GitBuddy.Domain/Migrations/**` should prompt for "backward compatible with the running version? safe on a large table? down migration?"
- Changes to `.github/workflows/**`, auth code, or `appsettings*.json` deserve a security glance.
- Public API changes (`Controllers/**`, DTOs) should prompt for "is the frontend `types/` updated? is this a breaking change?"

Today this knowledge lives in a few senior heads or in a PR template nobody reads. The existing pieces don't cover it:

- `pr-quality-gates` reflects GitHub branch protection (approvals, required checks). Those are machine-checkable gates, not human judgment.
- `pr-automation-rules` can *label* a PR when paths match (the catalog already has a `migration` label template), but a label isn't a prompt at the moment of review.
- `ai-review-assistant` is optional and probabilistic. Checklists are deterministic team policy.

## Rough Approach

### Definition

- Admin-managed per repo (Settings → Repositories), or loaded from `.gitbuddy/checklists.yml` in the repo so it is versioned with the code:
  ```yaml
  - name: Database migration
    paths: ["**/Migrations/**"]
    items:
      - Migration is backward compatible with the currently deployed version
      - No long-running locks on large tables
      - Down migration exists or is consciously skipped
  ```
- Matching runs against `FileDiff.Path` / `OldPath` when the PR syncs.

### Review UX

- **PRDetail:** a "Checklists" panel (or a section in `pr-detail-navigation`) shows matched checklists and links each to the triggering files.
- Each reviewer ticks items. Ticks are per reviewer and per head SHA, and new commits on matched files reset them (same idea as `UserFileViewedState`).
- Submitting **Approve** with unticked items shows a soft warning: "2 checklist items unchecked: approve anyway?"

### Visibility

- **PRRow:** a small "☑ 2/3" indicator for PRs with an active checklist.
- Optional: post a summary to GitHub as a check run ("Review checklist: 3/3 confirmed by @alice") so it can become a *required* check. That bridges into `pr-quality-gates`.
- Optional automation action: `AttachChecklist` in the rule engine, so checklists can also trigger on labels, authors, or size, not only paths.

## Open Questions

- **Repo file vs. GitBuddy settings:** the repo file is versioned and reviewable, but needs a fetch per PR (cache by base SHA). Settings are easier for admins. Support both, with the repo file winning?
- **Per reviewer or per PR:** does each approver need to tick, or does one complete checklist suffice?
- **Enforcement level:** warning only, or block Approve? Start with a warning; blocking invites box-ticking.
- **Check run write access:** posting a check run needs a GitHub App installation token, not a user OAuth token. Is the GitHub App setup (`GitHubAppPanel`) available everywhere?
