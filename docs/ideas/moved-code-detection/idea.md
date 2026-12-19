# Moved-Code Detection in Diffs

## Problem

Refactoring PRs are among the hardest to review and the most common to rubber-stamp:

- Extracting a class, splitting a file, or reordering methods shows up as a large red block in one place and a large green block in another. The reviewer has to diff them mentally to find the three lines that *actually* changed during the move.
- A file split across files (e.g. `GitHubService.cs` → several feature handlers, as the `Features/` folder suggests is already happening) is the worst case: deletions and additions are in different `FileDiff`s.
- Git's rename detection only works at whole-file level (`FileDiff.OldPath`). Block moves are invisible.

`diff-file-triage` sorts files into code, prose and noise, and `large-diff-performance` deals with rendering cost. Neither tells the reviewer "these 120 deleted lines are these 120 added lines, with 2 edits".

## Rough Approach

### Detection (client-side, from existing patches)

- Parse every `FileDiff.Patch` in the PR into contiguous removed blocks and added blocks (the diff parser in `diffHelpers` already identifies hunks and line types).
- Normalize each line (trim whitespace, collapse indentation, since a move between nesting levels changes indent) and hash it.
- Match removed blocks to added blocks across *all* files by hashed-line overlap: anchor on runs of ≥ N identical lines (N≈3, excluding trivial lines like `}` or blank), then extend. Score each pair by similarity, and treat ≥ 80% matching lines as a move.
- Run it once per PR load in a Web Worker so big refactors don't block the UI. This matters for the same reasons as `large-diff-performance`.

### Presentation

- A removed block that was moved shows as a collapsed, muted row: "⇄ Moved to `Features/Foo/Handler.cs:42` (2 lines changed)", with a jump link.
- On the added side: "⇄ Moved from `Services/GitHubService.cs:880`". Expanding it shows an **inner diff** of old vs. new block, so only the real edits are highlighted.
- PR-level summary in the file tree header: "~640 of 900 changed lines are moves". This tells the reviewer how big the PR really is.
- Toggle in the diff toolbar: "Detect moved code" (on by default), stored in `UserPreferences` next to `DiffViewMode`.

### Interaction with comments

- Comments still anchor to real GitHub lines (the added side). The move annotation is display-only and never changes what gets posted.

## Open Questions

- **Thresholds:** what minimum block size avoids false positives (e.g. repeated boilerplate such as `using` lists or DI registrations)? Ignore import/using blocks entirely?
- **Truncated patches:** GitHub truncates or omits patches for very large files, so detection is partial there. Fetch full content on demand through the existing `GetFileContent` endpoint?
- **Split view:** in split mode, draw a connector or link between the two sides, or keep it to annotations?
- **Move plus language change:** a C# → TS port isn't a move. Restrict matching to the same `Language`?
