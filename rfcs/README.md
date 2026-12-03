# dotgui RFCs

Request for Comments — the decision log for the dotgui format.

Every significant design decision lives here as an RFC. This includes decisions that were accepted, rejected, and superseded. Especially rejected ones — they document why certain ideas were deliberately not pursued, so the same ground isn't covered twice.

Every RFC is judged against the format's constitution: [**../PRINCIPLES.md**](../PRINCIPLES.md). An RFC may not contradict a principle without explicitly amending it. Use the `dotgui-rfc` skill to run a proposal through the principles before drafting.

---

## Format Versions

```
0.1   →  initial format design                              shipped
0.2   →  layout API overhaul                                shipped
0.3   →  vocabulary, visual fidelity, grid, components,
         package model                                      shipped (0.3.11)
0.4   →  libraries: folders, split libraries, linking,
         board placement                                    shipped (0.4.5)
0.5   →  describe, don't run: motion and connections       next
0.6   →  ...                                                as many as it takes
1.0   →  first public stable release                        when the format is solid
```

**The ladder is open-ended.** There is no fixed route from 0.3 to 1.0 — the next version is 0.4, then 0.5, for as long as the format still needs to change. Versions are cut by what actually lands in them, not by a plan. Slow and steady is the intent.

**1.0 is a bar, not a date.** The point of staying pre-1.0 is to keep breaking things until the format is right — every version between here and there exists so a mistake can still be corrected for free. Reaching 1.0 early would be the failure, not the goal.

**What a version is for: telling a consumer what it can handle.** A version number is a compatibility contract, not a changelog. A renderer that speaks `0.2` meeting a `0.3` file needs to know, immediately and without guessing, that the file may use vocabulary and structure it was never built for — multi-document packages, say — so it can refuse honestly instead of rendering something wrong. That is the whole job of the number: it tells a consumer whether to proceed or to update.

**Chapters, and one RFC per point release.** Each minor version is a *chapter* — a themed group of RFCs — and closes when every RFC on its list has shipped, been rejected, or moved to a later chapter. Within a chapter, each RFC that lands gets its own point release — `0.3.1`, `0.3.2`, … — so what a file can contain is traceable to a single decision. A file declares the full point version (`version="0.3.4"`), because a renderer that speaks `0.3.2` cannot read slots from `0.3.4`. Accepted and Proposed RFCs take the lowest numbers, since they are ready to implement one by one; Drafts follow, and their slots are tentative — a Draft that is promoted can move ahead of the queue.

Pre-1.0: no stability guarantees. Breaking changes are free.
Post-1.0: semver applies. MAJOR = breaking, MINOR = additive, PATCH = clarification only.

---

## RFC Lifecycle

```
Draft        →  thoughts, actively changing, no commitment
Proposed     →  direction is set, open for final feedback
Accepted     →  decision made, implementation can begin
Implemented  →  shipped in the format
Rejected     →  considered and deliberately not done
Superseded   →  replaced by a newer RFC
```

An RFC that changes part of an earlier one does not supersede it. The earlier RFC keeps its status, gains an `amended-by:` line in its frontmatter, and gets a short note at each section that changed, linking the amending RFC. The amending RFC states exactly what it changes under `amends:`.

---

## RFC Structure

Each RFC has frontmatter followed by these sections:

| Section | Required on |
|---|---|
| Context | all |
| Decision | all except Rejected |
| Reasoning | all |
| Alternatives Considered | all |
| Drawbacks | Accepted / Implemented |
| Implementation Notes | Accepted / Implemented |
| Test Cases | Accepted / Implemented |
| Unresolved Questions | Draft / Proposed |
| Reasoning for Rejection | Rejected |
| What to Do Instead | Rejected |

---

## Index

### 0.1 — Initial Format Design

| RFC | Title | Status |
|---|---|---|
| [0001](0001-xml-over-json.md) | XML over JSON | Implemented |
| [0002](0002-not-svg.md) | Not SVG | Implemented |
| [0003](0003-not-figma-data-model.md) | Not Figma's own data model | Implemented |
| [0004](0004-package-format.md) | Package format — ZIP with .guix | Implemented |
| [0005](0005-token-system.md) | Token system — flat $name references | Implemented |
| [0006](0006-layout-sugar-tags.md) | Layout sugar tags — row / col / grid | Implemented |
| [0007](0007-appearance-block.md) | Appearance block for multi-fill | Implemented |
| [0008](0008-component-instance-system.md) | Component and instance system | Implemented |
| [0009](0009-optimizer-separate.md) | Optimizer separate from extractor | Superseded |
| [0010](0010-no-ai-in-pipeline.md) | No AI in the pipeline | Implemented |

### 0.2 — Layout API Overhaul

| RFC | Title | Status |
|---|---|---|
| [0011](0011-w-h-unified-sizing.md) | w / h unified sizing | Implemented |
| [0012](0012-align-9point.md) | 9-point align replaces justify + align | Implemented |
| [0013](0013-gap-auto-convention.md) | gap / gap="auto" replaces space-between | Implemented |
| [0014](0014-absent-means-hug.md) | Absent w/h = hug, layout containers only | Implemented |
| [0015](0015-boolean-presence-convention.md) | Boolean presence convention | Implemented |
| [0016](0016-padding-p-per-side.md) | p and per-side padding pt/pr/pb/pl | Implemented |
| [0017](0017-gap-two-value-wrap.md) | Two-value gap for wrap rows | Implemented |
| [0018](0018-rejected-sz-shorthand.md) | REJECTED: sz combined sizing shorthand | Rejected |
| [0019](0019-rejected-strokes-in-layout.md) | REJECTED: strokes-in-layout | Rejected |

### 0.2 — SVG & Asset Improvements

| RFC | Title | Status |
|---|---|---|
| [0020](0020-svg-inline-content.md) | Inline SVG content on the `<svg>` tag | Superseded by 0023 |

### 0.2 — Canvas Model

| RFC | Title | Status |
|---|---|---|
| [0021](0021-root-canvas-model.md) | Root canvas model — drop `viewport`, `<col>` over `<frame>` | Implemented |

### 0.3.0 — Baseline — already implemented

| RFC | Title | Status |
|---|---|---|
| [0023](0023-remove-shape.md) | Remove `<shape>` — geometry as frames, paths as assets | Implemented |
| [0025](0025-complete-stroke-border-model.md) | Complete stroke and border model for UI outlines | Implemented |
| [0026](0026-text-rendering-fidelity.md) | Text rendering fidelity | Implemented |
| [0027](0027-effects-stack.md) | Ordered effects stack | Implemented |
| [0031](0031-images-and-assets.md) | Images and assets as self-contained visual dependencies | Implemented |
| [0032](0032-grid-system.md) | Grid system — track grid and unit grid | Implemented |
| [0037](0037-token-modes-theming.md) | Token modes — multi-value tokens | Implemented |

### 0.3.1 — Paint Model

| RFC | Title | Status |
|---|---|---|
| [0024](0024-complete-paint-model.md) | Complete paint model for visual export fidelity | Implemented |

### 0.3.2 — Multi-Document Packages

| RFC | Title | Status |
|---|---|---|
| [0042](0042-multi-document-packages.md) | Multi-document packages — many `.guix` in one `.gui` | Implemented |

### 0.3.3 — Standalone `.guix`

| RFC | Title | Status |
|---|---|---|
| [0043](0043-standalone-guix.md) | Standalone `.guix` — the served, readable form | Implemented |

### 0.3.4 — Slots

| RFC | Title | Status |
|---|---|---|
| [0044](0044-slots.md) | Slots — components that take content | Implemented |

### 0.3.5 — Prop Types

| RFC | Title | Status |
|---|---|---|
| [0034](0034-component-prop-types.md) | Component prop types — data-typed vocab and override inference | Implemented |

### 0.3.6 — Platform & Meta

| RFC | Title | Status |
|---|---|---|
| [0036](0036-gui-meta-block.md) | `platform` and `source` on `<gui>` | Implemented |

### 0.3.7 — Identity

| RFC | Title | Status |
|---|---|---|
| [0046](0046-identity-and-source-ids.md) | Identity and source ids — addressing nodes, tracing them to their source | Implemented |

### 0.3.8 — Detached Instances

| RFC | Title | Status |
|---|---|---|
| [0035](0035-detached-from.md) | `detached-from` — origin traceability for heavily-overridden instances | Implemented |

### 0.3.9 — Color & Units

| RFC | Title | Status |
|---|---|---|
| [0033](0033-color-and-dimension-units.md) | Color formats and dimension units | Implemented |

### 0.3.10 — Fill & Border

| RFC | Title | Status |
|---|---|---|
| [0022](0022-fill-and-border.md) | fill and border — one way to color and outline a node | Implemented |

### 0.3.11 — Clipping & Masks

| RFC | Title | Status |
|---|---|---|
| [0028](0028-clipping-and-masks.md) | Clipping and masks for visual export | Implemented |

### 0.3 — Decided Against

| RFC | Title | Status |
|---|---|---|
| [0030](0030-vector-and-shape-fidelity.md) | Vector and shape fidelity | Superseded by 0023 |
| [0047](0047-rejected-declared-variant-axes.md) | REJECTED: Declared variant axes and component states | Rejected |

### 0.4.1 — Folder-Form Packages

| RFC | Title | Status |
|---|---|---|
| [0054](0054-folder-form-packages.md) | Folder-form packages — a folder named `*.gui` is a package (amends 0004) | Implemented |

### 0.4.2 — The Library Directory

| RFC | Title | Status |
|---|---|---|
| [0055](0055-library-directory.md) | The library directory — a library split across `library/` (amends 0042) | Implemented |

### 0.4.3 — Describing Library Items

| RFC | Title | Status |
|---|---|---|
| [0057](0057-describing-library-items.md) | Describing library items — `description` on components, tokens and styles | Implemented |

### 0.4.4 — Linked Libraries

| RFC | Title | Status |
|---|---|---|
| [0056](0056-linked-libraries.md) | Linked libraries — `<library>` with a cached copy; tools follow `src`, renderers never do (amends 0042, 0043, 0046, 0055) | Implemented |

### 0.4.5 — Board Placement

| RFC | Title | Status |
|---|---|---|
| [0058](0058-board-placement.md) | Board placement — `x`/`y` on a document's root says where the screen sits on the board (amends 0042, P5) | Implemented |

### 0.5 — Describe, Don't Run: Motion and Connections

| RFC | Title | Status |
|---|---|---|
| [0045](0045-describe-dont-run.md) | Describe, don't run — what .gui is for, and where it stops (amends P3, P5; adds P16) | Draft |
| [0048](0048-motion.md) | Motion — how a design moves, as a spec | Draft |
| [0049](0049-connections.md) | Connections — which element leads where | Draft |
| [0050](0050-screen-and-scroll.md) | Screen and scroll — screen size, scrolling regions, pinned edges | Draft |
| [0051](0051-images-with-a-source.md) | Images with a source — carrying what .gui cannot describe | Draft |
| [0052](0052-variant-overrides.md) | Variant overrides — a variant as the set's body with different values | Draft |
| [0053](0053-literal-dollar.md) | Literal $ — prices in text, token references that fail loudly | Draft |

### 1.0 — Token System Completion (visual-layer freeze)

| RFC | Title | Status |
|---|---|---|
| [0038](0038-composite-token-types.md) | Composite token types — shadow, typography, border, aliases | Draft |
| [0039](0039-rejected-render-wrapper-tag.md) | REJECTED: `<render>` wrapper tag | Rejected |

### 0.2 — Quality

| RFC | Title | Status |
|---|---|---|
| [0040](0040-quality-scoring-model.md) | Quality scoring model — CCAC | Implemented |
| [0041](0041-role-attribute.md) | `role` attribute — UI role vocabulary | Implemented |
