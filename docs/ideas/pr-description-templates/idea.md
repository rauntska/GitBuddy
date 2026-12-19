# PR Description Templates & Author Readiness

## Problem

GitBuddy has its own PR creation flow (`create-pr-modal` / `useCreatePR`, opened from branches without a PR), but the description starts as an empty "Add a description..." box:

- Repos that define `.github/pull_request_template.md` (or several templates under `.github/PULL_REQUEST_TEMPLATE/`) lose it when the PR is created through GitBuddy instead of the GitHub UI. So GitBuddy produces *worse* descriptions than GitHub does.
- Template checklists ("- [ ] tests added", "- [ ] migration reviewed") get left unticked, and nothing points that out before the PR is marked ready.
- Reviewers then ask the author for context, which costs a round trip on every under-described PR.

`pr-automation-rules` can react after a PR is opened (e.g. comment "please fill in the template"), but by then the review is already waiting. This idea moves the fix to the moment the PR is written.

## Rough Approach

### Load templates

- When a target repo is picked in the create-PR modal, fetch (and cache by repo + default branch SHA) `.github/pull_request_template.md`, `PULL_REQUEST_TEMPLATE.md`, `docs/pull_request_template.md`, and the `.github/PULL_REQUEST_TEMPLATE/*.md` directory, which are the locations GitHub supports.
- One template: prefill the body. Several: a template picker. No template: fall back to an org-level template from GitBuddy settings (optional).
- Prefill smartly where cheap: put commit messages from the branch comparison (`CompareBranchesAsync` already returns commits) into a "Changes" section if the template has one.

### Readiness lint (author-side)

- Before **Create** (and before converting a draft to ready), check:
  - unticked template checkboxes,
  - template sections left at their placeholder text or HTML comments only,
  - an empty description on a PR above a size threshold (reuse the `PRSizeBadge` buckets).
- Show it as a soft warning list: "3 checklist items unchecked · 'Testing' section is empty". The author can always proceed anyway.

### Reviewer-side signal

- **PRRow / PRDetail:** a subtle "template incomplete" marker computed from the synced `Description`. It feeds `PriorityService` only if we decide under-described PRs should rank lower, which needs a deliberate decision.

## Open Questions

- **Editor compatibility:** templates are markdown with HTML comments and task lists. Does the Tiptap editor (`TiptapEditor` / `RichTextEditor`) round-trip them losslessly, especially `<!-- -->` comments? The `tiptap-editor` spec may need an extension.
- **Template query params:** GitHub supports `?template=foo.md` URLs. Should GitBuddy honour a per-branch-prefix default (e.g. `hotfix/*` → hotfix template)?
- **Existing PRs:** offer "apply template" on PRs created elsewhere with empty descriptions, or leave that to automation rules?
- **Lint strictness:** a warning only, never a blocker. Is that enough to change behaviour?
