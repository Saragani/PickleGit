---
issue: adhoc-multiselect-files-quadratic
title: Fix quadratic Files-changed aggregation on multi-commit selection
type: bug
component: ViewModels/RepositoryViewModel (multi-select detail)
phase: SHIP
step: done
next: done
run_mode: manual
updated: 2026-11-29 11:52
---

# Plan: adhoc-multiselect-files-quadratic — Fix quadratic Files-changed aggregation on multi-commit selection

## Spec
### Problem Statement
Selecting many commits (Shift-range / Ctrl+A) makes the multi-select "Files changed" panel take very
long to appear — cost grows roughly O(n²) with the number of selected commits.

Root cause: `_selectedNodes` is a plain `ObservableCollection<GraphNode>`, so
`ListViewMultiSelectBehavior.Suspend()` is a no-op for it. A range of N commits raises N
`CollectionChanged` events → N `OnSelectedNodesChanged` → N `ComputeAggregatedFiles` calls. Each queues
an executor job that tree-diffs every commit selected so far, and the stale-version check only runs
after the job finishes — so N(N+1)/2 `GetCommitChangedFiles` calls all run to completion.

### Requirements
- FR1: One selection gesture (Shift-range, Ctrl+A) triggers a single `OnSelectedNodesChanged` / `ComputeAggregatedFiles`, not one per added commit.
- FR2: An aggregation job superseded by a newer selection stops diffing as soon as it notices, instead of finishing all its SHAs.

### Acceptance Criteria
- AC1: Given a repo with hundreds of commits, When the user Shift-selects a large range, Then the aggregated "Files changed" list appears in roughly linear time (one diff per selected commit). [derived]
- AC2: Given a multi-selection, When the user changes the selection again mid-aggregation, Then the panel shows the files for the latest selection only. [derived]
- AC3: Single-commit selection, Ctrl+click add/remove, deselect-to-empty, and tab switching keep working as before. [derived]

## Constraints
- .NET Framework 4.7.2 / C# 7.3.
- All LibGit2Sharp calls stay on `GitService.Executor`; the version check inside the executor lambda reads an `int` field written on the UI thread — a stale read only delays the bail-out by one SHA, never corrupts results (final apply is still gated on the UI thread).
- `SelectedNodes` public type stays `ObservableCollection<GraphNode>` (Bulk is a subclass) so the XAML binding is unaffected.

## Tests
### Manual / Black-Box
- [ ] Shift-select ~200+ commits → "Files changed" populates quickly (seconds at most, not minutes)  <!-- AC1 -->
- [ ] Shift-select a big range, then immediately click a different range → panel shows the second range's files  <!-- AC2 -->
- [ ] Click one commit, Ctrl+click to add/remove, click empty space, switch tabs and back → detail panel behaves as before  <!-- AC3 -->

## Steps
> BUILD: one step per turn, driven by `.claude/scripts/checkpoint.sh` (see `.claude/rules/workflow.md`). **Before starting each step**: read `## Deviation Register` and apply any unresolved entries (not marked ✓) targeting this step — the entry's `→ Step M:` clause says exactly what to do differently. **At checkpoint**: (1) if any deviation occurred — state what deviated and why, ask for user approval, and wait for it before continuing; (2) verify all stubs — first review implementation against each stub description and fix any logic errors; then for `(unit)` run the relevant test project (once one exists); for `(manual)` use the `run` skill to drive the app and observe — all stubs must be GREEN before outputting the checkpoint; (3) run `checkpoint.sh adhoc-multiselect-files-quadratic N --deviations "<text>"` — it writes the **Deviations** field, ticks stubs, marks Step N ✓ / Step N+1 ← current, and syncs frontmatter atomically; (4) in `manual` run mode, wait for `approved: step N` before proceeding.

### Step 1: Coalesce commit-selection notifications with BulkObservableCollection ✓
**Why**: `ListViewMultiSelectBehavior` already suspends `ISuspendableNotifications` collections around a selection burst — the file-selection collections use this; the commit-selection one was simply never switched over. Reusing it fixes the root cause with no new mechanism.
**What**: Change `_selectedNodes` field initializer/type to `BulkObservableCollection<GraphNode>`; keep the public `SelectedNodes` property typed `ObservableCollection<GraphNode>`.
**Touches**: `PickleGit/ViewModels/RepositoryViewModel.cs`
**verification stubs** *(verify each before marking step ✓)*:
- [x] Shift-selecting a large commit range raises one `OnSelectedNodesChanged` (one Reset) and the "Files changed" list appears quickly  (manual)
- [x] Single click, Ctrl+click add/remove, deselect-to-empty, and tab switch-back still show the correct detail panel  (manual)
**Risk**: Some code relied on per-item Add/Remove notifications from `_selectedNodes`.
**Mitigation**: Only subscriber is the ctor handler (re-reads whole collection) and the behavior's `OnViewModelCollectionChanged` (full resync) — both Reset-safe; if anything misbehaves, revert the field type.
**Deviations**: None

### Step 2: Bail out of superseded aggregation jobs per SHA ✓
**What**: In `ComputeAggregatedFiles`' executor lambda, check `version != _aggregationVersion` before each SHA and return early (null); the UI-side code already discards stale results.
**Touches**: `PickleGit/ViewModels/RepositoryViewModel.Detail.cs`
**verification stubs** *(verify each before marking step ✓)*:
- [x] Changing a big multi-selection mid-aggregation shows the newest selection's files, no error dialog  (manual)
- [x] A normal multi-select (no interruption) still shows the full aggregated list with correct commit counts  (manual)
**Risk**: Early return yields a null map that reaches the post-await code.
**Mitigation**: The `version != _aggregationVersion` return after the await runs before `map` is used; add an explicit null guard anyway.
**Deviations**: None

## After Implementation
None.

## Deviation Register

## Handoff
