# Viewport Scroll Actions — Design

Date: 2026-04-16
Author: anpryl
Status: Proposed
Supersedes: [PR #63](https://github.com/umputun/revdiff/pull/63) (closed per maintainer request to split scope)

## Context

PR #63 bundled two independent concerns: viewport-scroll actions (`zz`/`zt`/`zb` semantics) and a multi-key sequence infrastructure (`pendingKey`, `HasPrefix`, `ZZ`/`ZQ` quit aliases). The maintainer ([@umputun](https://github.com/umputun)) asked for a split into two PRs — one per concern — and flagged concrete issues in each half (offset-clamp bugs, missing tests, CI failures from multi-key complexity, timeout/feedback/layout concerns for multi-key).

This document is the design for the first of the two split PRs: **viewport scroll actions only, no multi-key, no default bindings.**

## Goals

- Add three remappable actions: `scroll_center`, `scroll_top`, `scroll_bottom`.
- Implement the viewport-repositioning behavior (cursor stays put; view scrolls around it) for the **diff pane**, **file tree**, and **markdown TOC**.
- Ship **with no default key bindings** — users opt in via `~/.config/revdiff/keybindings`.
- Address every PR #63 review comment that applies to viewport-scroll (defer everything multi-key to PR 2).

## Non-goals

- Multi-key sequence infrastructure (`pendingKey`, `HasPrefix`). Deferred to PR 2.
- `ZZ`/`ZQ` quit aliases. Deferred to PR 2.
- Any handler-signature change from `tea.KeyMsg` to `keymap.Action`. Explicitly avoided (maintainer: "one-way door").
- Unifying diff-pane and sidepane scroll mechanics under a single abstraction. Different math, different state, different refresh semantics; the shared surface is ~3 arithmetic lines.

## Rationale: no default bindings

Vim's canonical keys `zz`/`zt`/`zb` require multi-key infrastructure, which is out of scope. Viable single-key alternatives all have problems:

- `z`/`t`/`b` as single keys — `t` is occupied by `toggle_tree`. Rebinding it is a user-visible regression.
- `H`/`M`/`L` (vim cursor-jump semantics) — `L` is occupied by `toggle_line_numbers`; semantics differ from the feature this PR implements.
- Arbitrary free letters — lose any vim mnemonic entirely.

Shipping the **actions without defaults** sidesteps the debate entirely. The maintainer decides defaults later (possibly rebinding to `zz`/`zt`/`zb` once PR 2 lands), and users who want them can bind today.

## Design

### Layer 1 — Keymap (`app/keymap/keymap.go`)

Three new action constants:

```go
ActionScrollCenter Action = "scroll_center"
ActionScrollTop    Action = "scroll_top"
ActionScrollBottom Action = "scroll_bottom"
```

Register in three existing tables:

| Table | Entry | Reason |
|---|---|---|
| `validActions` | all three | otherwise user's `map z scroll_center` line is rejected by the parser |
| `defaultDescriptions()` | three entries under `"Navigation"` section | so the help overlay picks them up *after* a user binds a key |
| `defaultBindings()` | **no entries** | shipping keyless — that is the point |

Help strings:

```
scroll_center  — scroll current line to center of viewport
scroll_top     — scroll current line to top of viewport
scroll_bottom  — scroll current line to bottom of viewport
```

Existing `HelpSections()` (keymap.go:270) already skips unmapped actions — so unbound actions stay hidden from the help overlay until the user binds a key. No new code path.

### Layer 2 — Diff pane (`app/ui/diffnav.go`)

Two of three helpers exist on master:

- `centerViewportOnCursor()` — diffnav.go:216
- `topAlignViewportOnCursor()` — diffnav.go:277

Add one new method, mirror of the existing pair:

```go
// bottomAlignViewportOnCursor scrolls so the cursor sits at the last visible row.
func (m *Model) bottomAlignViewportOnCursor() {
    cursorY := m.cursorViewportY()
    offset  := max(0, cursorY-m.layout.viewport.Height+1)
    m.layout.viewport.SetYOffset(offset)
    m.layout.viewport.SetContent(m.renderDiff())
}
```

Contract identical to the existing two: `cursorViewportY()` supplies the coordinate (already handles collapsed mode, annotations, word-diff width); viewport clamps internally; `SetContent` refreshes.

### Layer 3 — Sidepane (`app/ui/sidepane/`) — Option B, shared helpers

The existing codebase already chose free-function helpers for scroll math (`ensureVisible`, sidepane.go:73). Extend that pattern rather than introducing interfaces or cross-package abstractions.

Add four package-level helpers in `sidepane.go` alongside `ensureVisible`:

```go
// clampOffset constrains offset to [0, max(count-height, 0)].
// Shared with the Scroll* helpers below and with ensureVisible's tail logic.
func clampOffset(offset, count, height int) int { ... }

// computeCenterOffset returns an offset that puts cursor at viewport center, clamped.
func computeCenterOffset(cursor, count, height int) int { ... }

// computeTopOffset returns an offset that puts cursor at viewport top, clamped.
func computeTopOffset(cursor, count, height int) int { ... }

// computeBottomOffset returns an offset that puts cursor at viewport bottom, clamped.
func computeBottomOffset(cursor, count, height int) int { ... }
```

All three `compute*Offset` functions route through `clampOffset` — **single source of truth for the clamp bug class** the maintainer flagged.

Refactor `ensureVisible` to call `clampOffset` for its last four lines (behavior-preserving; covered by existing tests).

Six new methods — three on `*FileTree`, three on `*TOC` — each a one-line delegation:

```go
func (ft *FileTree) ScrollToCenter(height int) { ft.offset = computeCenterOffset(ft.cursor, len(ft.entries), height) }
func (ft *FileTree) ScrollToTop(height int)    { ft.offset = computeTopOffset   (ft.cursor, len(ft.entries), height) }
func (ft *FileTree) ScrollToBottom(height int) { ft.offset = computeBottomOffset(ft.cursor, len(ft.entries), height) }
// identical shape for *TOC using t.cursor / len(t.entries)
```

`height <= 0` is handled by `clampOffset` returning 0 — no separate guard in each method.

### Layer 4 — Routing (`app/ui/diffnav.go`, `model.go`)

**No signature changes.** Pane handlers continue to accept `tea.KeyMsg` and resolve the action internally, matching the existing master pattern.

Inside each of the three pane-nav handlers, add three `case` arms in the existing `switch action`:

- `handleDiffNav` (diffnav.go:420):
  - `case ActionScrollCenter:  m.centerViewportOnCursor()`
  - `case ActionScrollTop:     m.topAlignViewportOnCursor()`
  - `case ActionScrollBottom:  m.bottomAlignViewportOnCursor()`
- `handleTreeNav` (diffnav.go:465) — call `m.ui.fileTree.ScrollTo{Center,Top,Bottom}(height)`, then trigger the pane redraw the same way existing tree-nav actions do.
- `handleTOCNav` (diffnav.go:502) — same shape against `m.ui.toc`.

`handleKey` in `model.go:549` is **untouched**. The gocyclo and revive lint failures on master-of-PR-63 originated from multi-key buffering code that this PR never introduces.

## Testing plan

### Unit tests

- `sidepane_test.go` — one table-driven test covering `clampOffset`, `computeCenterOffset`, `computeTopOffset`, `computeBottomOffset` across these cases:
  - height=0 → 0
  - empty list → 0
  - cursor=0, Top → 0
  - cursor=0, Center → 0 (clamp engages)
  - cursor=last, Bottom → `max(0, count-height)`
  - cursor=last, Center → `max(0, count-height)` (clamp engages — the near-end bug Copilot flagged)
  - mid-list cursor → expected mid offset
- `filetree_test.go` — sanity test per new method against a known fixture (2–3 cases).
- `toc_test.go` — same shape as filetree_test.go.
- `diffnav_test.go` — one subtest per action asserting `viewport.YOffset` matches expectation after dispatch on a small diff fixture.
- `keymap_test.go` — assert:
  - all three action constants satisfy `IsValidAction`.
  - `defaultBindings()` has no key mapped to any of the three (regression guard for the "keyless" contract).
  - `defaultDescriptions()` contains entries for all three actions.

### Manual verification

- `--dump-keys` does **not** mention the three actions when no keybindings file exists (they're unbound).
- With `~/.config/revdiff/keybindings` containing `map z scroll_center`, pressing `z` on a mid-file line repositions the viewport so that line is centered; cursor does not move.
- `make lint` passes — no gocyclo, no revive hits.
- `make test` passes with race detector.

## Docs touched

- `README.md` — add `scroll_center`, `scroll_top`, `scroll_bottom` to the "Navigation" line of the actions list (line ~671). Add a short note: *"Unbound by default; add to `~/.config/revdiff/keybindings`, e.g. `map z scroll_center`."*
- `site/docs.html` — same additions in the actions reference table.
- `.claude-plugin/skills/revdiff/references/usage.md` — same additions.

No `CHANGELOG.md` entry in this PR — changelog is generated on release by the maintainer.

## Maintainer / Copilot feedback traceability

| Comment | Source | Addressed by | Status |
|---|---|---|---|
| Split PR 1 from PR 2 | umputun | Whole design — viewport scroll only | ✅ |
| `ScrollToCenter`/`Bottom` offset not clamped near end | umputun + Copilot (×2) | `clampOffset` as single source of truth, routed through by all three `compute*Offset` | ✅ |
| No unit tests for new sidepane scroll methods | umputun + Copilot | Table-driven test on helpers + per-method sanity tests | ✅ |
| gocyclo 21 on `handleKey` | umputun | `handleKey` not modified; pane-nav handlers get three small `case` arms each | ✅ (avoided) |
| revive empty-else at `model.go:576` | umputun | `model.go` switch untouched | ✅ (avoided) |
| Handler signature `KeyMsg → Action` one-way door | umputun | Signatures unchanged; resolution stays inside pane handlers | ✅ (avoided) |
| `pendingKey` no timeout | umputun | — | ⏳ PR 2 |
| No prefix-buffered visual feedback | umputun | — | ⏳ PR 2 |
| `HasPrefix` no conflict detection | umputun | — | ⏳ PR 2 |
| Non-Latin layouts broken for multi-key sequences | umputun + Copilot (×2) | — | ⏳ PR 2 |

## Scope fence

**In**: three action constants, `bottomAlignViewportOnCursor`, four sidepane helpers, six sidepane methods, nine routing cases (3 actions × 3 panes), eight test additions, three docs updates.

**Out**: anything multi-key; signature changes; default bindings; abstraction across diff + sidepane; refactoring `centerViewportOnCursor` / `topAlignViewportOnCursor` (they work; leave them).

## Implementation notes (resolved from initial open questions)

### Pane dispatch

There is no `paneTOC` focus value — focus is always `paneDiff` or `paneTree`. `handleTreeNav` (diffnav.go:465) checks `m.file.mdTOC != nil` at the very top and forwards to `handleTOCNav` when TOC is active:

```go
if m.file.mdTOC != nil {
    return m.handleTOCNav(msg)
}
```

Dispatch matrix:

| focus | TOC active? | Handler |
|---|---|---|
| `paneDiff` | any | `handleDiffNav` → `m.*ViewportOnCursor()` |
| `paneTree` | no  | `handleTreeNav` → `m.tree.ScrollTo*(height)` |
| `paneTree` | yes | `handleTOCNav` → `m.file.mdTOC.ScrollTo*(height)` |

The existing check already forwards correctly — we just add the three `case` arms in each of the three handlers.

### Height source

`m.treePageSize()` (diffnav.go:548) returns `max(1, m.paneHeight())` and is already the height passed into every other tree/TOC nav operation (`Move`, `EnsureVisible`). Reuse it for `ScrollTo*(m.treePageSize())`. No new accessor, no new layout state.

### Post-scroll hooks — no interference

Each pane handler does post-move work. Cursor does not move during a scroll action, so these are effectively no-ops or correct behavior:

- `handleTreeNav` tail (line 497–498): `m.tree.EnsureVisible(...)` — cursor is already visible after `ScrollTo*`, so `ensureVisible` does nothing. `loadSelectedIfChanged` — same file, no reload.
- `handleTOCNav` tail (line 528–529): `m.file.mdTOC.EnsureVisible(...)` — same, no-op. `m.syncDiffToTOCCursor()` — TOC cursor unchanged, diff viewport unchanged.
- `handleDiffNav` — the three `centerViewportOnCursor`/`topAlignViewportOnCursor`/`bottomAlignViewportOnCursor` methods already call `SetContent(m.renderDiff())` themselves; no separate refresh needed.

## Follow-ups (explicitly out of this PR)

- **PR 2** — multi-key infrastructure with all five maintainer concerns addressed upfront: configurable timeout, status-bar feedback, conflict detection in `HasPrefix`, non-Latin layout alias handling, preservation of `tea.KeyMsg` through the handler chain. Separate design doc when that PR is scoped.
- Potential default binding of `z` / `b` (and `t` once multi-key lands) once the maintainer is comfortable.
