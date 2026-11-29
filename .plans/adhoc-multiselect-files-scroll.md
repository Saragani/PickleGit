---
issue: adhoc-multiselect-files-scroll
title: Restore scrolling and virtualization in the Files-changed lists
type: bug
component: Views/CommitDetailView.xaml
phase: BUILD
step: 4
next: BUILD complete — SHIP when ready
run_mode: manual
updated: 2026-11-29 12:29
---

# Plan: adhoc-multiselect-files-scroll — Restore scrolling and virtualization in the Files-changed lists

## Spec
### Problem Statement
With multiple commits selected, the "Files changed" list has no vertical scrollbar — files past the
bottom of the panel are unreachable. It also isn't virtualized.

Root cause (confirmed via UI Automation on a 500-commit / 2000-file selection: realizedItems=2000,
VerticallyScrollable=False, list height=52000px): the multi-select overlay `Grid`
(`CommitDetailView.xaml:715`) has `Grid.RowSpan="4"` over parent rows `Auto, Auto, Auto, 200`, stopping
one short of the only `*` row. A Grid child spanning Auto rows and no Star row is measured with infinite
height, so the `ListView` sizes to its full content, its ScrollViewer never scrolls, and its
`VirtualizingStackPanel` realizes every row.

Separately, both "Files changed" tree-mode lists (single-commit and multi-select) use a plain
`<StackPanel/>` items host, so they are never virtualized. That was needed because folder rows are 24px
and file rows 26px, and `VirtualizingStackPanel` mis-positions variable-height rows (see `PickleGit/CLAUDE.md`).

### Requirements
- FR1: The multi-select "Files changed" list (flat and tree) is constrained to the panel height and shows a vertical scrollbar when its content overflows.
- FR2: The multi-select flat list virtualizes with Recycling mode and pixel scrolling, matching the single-commit flat list.
- FR3: Folder and file rows in the single-commit and multi-select tree templates share one fixed height (26px).
- FR4: The single-commit and multi-select tree lists use a virtualizing items host (Recycling, pixel scroll).

### Acceptance Criteria
- AC1: Given 500 commits selected (2000 files), When the flat list is shown, Then it has a vertical scrollbar, the last file is reachable by scrolling, and only about one screen of rows is realized. [derived]
- AC2: Given the same selection in Tree mode, Then the tree scrolls, only about one screen of rows is realized, and rows don't overlap or leave gaps. [derived]
- AC3: Given a single commit in Tree mode, Then rows render with no overlap or gaps, folders still collapse and expand, and file selection still opens the diff. [derived]
- AC4: Given the multi-select panel, Then the header ("N commits selected", "Files changed (N)", sort/view toolbar) is still visible and the commit-message area for single commits is unaffected. [derived]

## Constraints
- No third-party controls; stock `ListView` + `VirtualizingStackPanel` only.
- Theme brushes stay `DynamicResource`.
- `VirtualizingStackPanel` mis-positions rows of different heights in custom-templated lists (`PickleGit/CLAUDE.md`). The tree lists may only switch to it once every row template has the same fixed height.
- Out of scope: the staged/unstaged working-directory tree lists (`StagedFileTreeSelector` / `WorkingFileTreeSelector`). They have the same 24/26 split but weren't reported.

## Tests
### Manual / Black-Box
- [ ] Select all 500 commits, Flat mode → scrollbar visible, scroll to the end reaches the last file, realized rows ≈ one screen  <!-- AC1 -->
- [ ] Same selection, Tree mode → scrolls, realized rows ≈ one screen, no overlapping/gapped rows (screenshot)  <!-- AC2 -->
- [ ] Single commit, Tree mode → rows aligned, collapse/expand works, clicking a file opens its diff  <!-- AC3 -->
- [ ] Multi-select header + toolbar visible; single-commit message area still shows  <!-- AC4 -->

## Steps
> BUILD: one step per turn, driven by `.claude/scripts/checkpoint.sh` (see `.claude/rules/workflow.md`). **Before starting each step**: read `## Deviation Register` and apply any unresolved entries (not marked ✓) targeting this step — the entry's `→ Step M:` clause says exactly what to do differently. **At checkpoint**: (1) if any deviation occurred — state what deviated and why, ask for user approval, and wait for it before continuing; (2) verify all stubs — first review implementation against each stub description and fix any logic errors; then for `(unit)` run the relevant test project (once one exists); for `(manual)` use the `run` skill to drive the app and observe — all stubs must be GREEN before outputting the checkpoint; (3) run `checkpoint.sh adhoc-multiselect-files-scroll N --deviations "<text>"` — it writes the **Deviations** field, ticks stubs, marks Step N ✓ / Step N+1 ← current, and syncs frontmatter atomically; (4) in `manual` run mode, wait for `approved: step N` before proceeding.

### Step 1: Span the multi-select overlay across the star row ✓
**Why**: Spanning the `*` row is what gives the overlay a finite measure height. Alternatives (moving the overlay out of this Grid, or a fixed `MaxHeight`) are larger changes, or break on resize.
**What**: Change the multi-select overlay `Grid`'s `Grid.RowSpan="4"` to `Grid.RowSpan="5"` so it covers rows 0–4, including the `*` row. Row 4's commit-message `Border` is already collapsed in multi-select (`DetailCommit` is null).
**Touches**: `PickleGit/Views/CommitDetailView.xaml`
**verification stubs** *(verify each before marking step ✓)*:
- [x] 500-commit selection, Flat mode: list height ≈ panel height, VerticallyScrollable=True, realized rows ≪ 2000  (manual)
- [x] Multi-select header/toolbar visible; single-commit view still shows its commit message area  (manual)
**Risk**: The overlay now covers row 4. If anything in row 4 is visible during multi-select, it gets hidden.
**Mitigation**: Row 4 only holds the commit-message `Border`, bound to `DetailCommit`, which is null in multi-select. If something does show, revert to RowSpan 4 and move the overlay out of the row structure instead.
**Deviations**: None

### Step 2: Make the multi-select flat list's virtualization explicit ✓
**What**: On the multi-select flat `ListView`, add `VirtualizingStackPanel.IsVirtualizing="True"`, `VirtualizingStackPanel.VirtualizationMode="Recycling"` and `VirtualizingPanel.ScrollUnit="Pixel"`.
**Touches**: `PickleGit/Views/CommitDetailView.xaml`
**verification stubs** *(verify each before marking step ✓)*:
- [x] 500-commit selection, Flat mode: scrolling to the end reaches the last file and the rows render correctly (screenshot)  (manual)
**Risk**: None
**Deviations**: None

### Step 3: Give tree folder rows the same height as file rows ✓
**What**: Change the folder-row `Grid Height="24"` to `26` in `CommitFilesTreeSelector.FolderTemplate` and `AggregatedFilesTreeSelector.FolderTemplate`.
**Touches**: `PickleGit/Views/CommitDetailView.xaml`
**verification stubs** *(verify each before marking step ✓)*:
- [x] Single-commit and multi-select Tree mode: folder rows render 26px tall, content vertically centered (screenshot)  (manual)
**Risk**: A slight visual change; the folder rows get 2px taller.
**Mitigation**: If the look is off, adjust the folder row's inner content margin instead. The height itself must stay 26 for Step 4.
**Deviations**: None

### Step 4: Virtualize both Files-changed tree lists ✓
**What**: Remove the `<StackPanel/>` `ItemsPanel` override from the single-commit tree `ListView` and the multi-select tree `ListView`, so they fall back to the default `VirtualizingStackPanel`. Add `IsVirtualizing="True"`, `VirtualizationMode="Recycling"` and `ScrollUnit="Pixel"` to both.
**Touches**: `PickleGit/Views/CommitDetailView.xaml`
**verification stubs** *(verify each before marking step ✓)*:
- [x] 500-commit selection, Tree mode: scrollable, realized rows ≪ total, no overlapping or gapped rows while scrolling (screenshots top/middle/end)  (manual)
- [x] Single commit, Tree mode: rows aligned, folder collapse/expand works, clicking a file opens its diff  (manual)
**Risk**: The known VSP row mis-positioning (`PickleGit/CLAUDE.md`) could still show up if a row's real height differs from 26 (borders, padding from `DarkListViewItem`).
**Mitigation**: Look for overlap or gaps in the screenshots. If it fires, revert this step only; Steps 1–3 stand on their own.
**Deviations**: None

## After Implementation
None.

## Deviation Register

## Handoff
