# Private Review Notes

## Problem

Reviewing a large PR produces thoughts that aren't comments yet:

- "Check whether this is also called from the importer", "come back to this after reading `Service.cs`", "probably fine, verify the null case".
- Today these go to a text editor, paper, or memory, or get written as pending review comments and then deleted. Pending comments (`PendingReview` / `PendingComment`) are drafts meant to be *published*. Deleting them at the end of a review is error-prone, and they're tied to one review submission.
- Multi-day reviews of big PRs lose this working memory between sessions.

None of the existing ideas covers a private working layer: `code-suggestions` and `multi-line-diff-comments` both deal with comments that get published, and `review-delta-view` tracks what changed, not what I was thinking.

## Rough Approach

### Model

- `ReviewNote(UserId, PrId, Path?, Line?, Side?, CommitSha, Body, CreatedAt, UpdatedAt, Resolved)`. Notes can be PR-level (no path), file-level, or line-level.
- Strictly private to the author: never synced to GitHub, never broadcast over SignalR, excluded from analytics.

### UX

- **Diff gutter:** a second affordance next to "comment", e.g. a 📝 icon or Alt+click on the line number, that adds a note. Notes render as muted, dashed boxes so they can't be mistaken for comments.
- **File tree:** a note-count badge per file, next to the viewed-state markers that `FileTree` already shows.
- **Notes panel:** a list of all notes on the PR with jump-to links and a checkbox. It works as the reviewer's to-do list.
- **Promote to comment:** one click turns a note into a pending review comment with the text prefilled.
- **Outdated anchoring:** when the line changes in a later commit, keep the note and mark it "outdated", the way GitHub handles outdated threads. Reuse the anchoring logic from `orphaned-comments.vue`.

### Persistence

- Autosave through the same pattern as `useDraftAutosave`, server-side so notes follow the user across machines.

## Open Questions

- **Share with a co-reviewer:** private only, or an optional "share with @bob" for pair reviews? Private only for v1.
- **Retention:** keep notes after merge (useful for "why did I approve this?") or purge after N days?
- **Interaction with review-queue-sessions:** should unresolved notes keep a PR "in progress" in my queue?
- **Keyboard:** add a shortcut once `keyboard-shortcuts` defines a focus model (e.g. `n` on the focused line).
