---
rfc: 0058
title: Board placement — where a screen sits among the others
status: Implemented
targets: 0.4.5
date: 2026-11-30
updated: 2026-12-03
accepted: 2026-12-01
implemented: 2026-12-03
depends-on: 0021, 0042, 0054
amends: 0042, P5
---

# Board Placement — Where a Screen Sits Among the Others

## Context

### What RFC-0042 refused

[RFC-0042](0042-multi-document-packages.md) let a package hold many screens and, in the same breath, refused to say where they sit. Its first non-goal:

> **No canvas coordinates.** Documents have order, never x/y positions on a board.

The reasoning was sound for what `.gui` was then: a transfer format, the PDF of UI. PDF has an ordered list of pages, not a canvas. Figma has a canvas, and Figma's canvas sits next to edit history and editor state — so the line was drawn around all of it at once.

### What changed

`.gui` is now also the place design *happens*. Packages live in repositories as folders ([RFC-0054](0054-folder-form-packages.md)), designers open them in an editor, and agents read and change them in place. The file is the canvas.

A canvas you cannot arrange is not a canvas. Working in an editor on top of the format makes this concrete:

- **Every board looks the same.** Screens line up in one row in filename order. A flow and its error states, three variations of a home screen, and a deck all get the same strip.
- **Arrangement is meaning, and it is lost.** A designer puts the happy path in a row and the error states under the step they belong to. That layout says *which screens are a sequence and which are alternatives* — exactly what RFC-0042 deferred as "typed relationships". Order is one-dimensional and cannot say it.

### What RFC-0042 was actually protecting

Read closely, the non-goal guards two different things:

1. **Editor state** — viewport, zoom, selection, history. Things the tool knows and the design does not. These stay out ([P5](../PRINCIPLES.md)).
2. **The layout tree** — RFC-0042 notes that "the layout tree is precisely where canvas coordinates would eventually try to appear," and keeps screens as separate documents so nobody fakes a board with `<row>` inside one screen.

Neither is touched by saying *where a whole screen sits among the others*. That is not editor state; it is a choice the designer made, and it is visible. And it does not go inside any screen's layout — it describes the screen from outside.

## Decision

### 1. The root layout node may carry `x` and `y`

```xml
<!-- 01-welcome.guix -->
<gui version="0.5" name="Welcome">
  <col x="0" y="0" w="390"> … </col>
</gui>

<!-- 02-signup.guix -->
<gui version="0.5" name="Sign up">
  <col x="490" y="0" w="390"> … </col>
</gui>

<!-- 02b-signup-error.guix -->
<gui version="0.5" name="Sign up — error">
  <col x="490" y="1000" w="390"> … </col>
</gui>
```

- **What it means:** where the screen's top-left corner sits on the **board** — the package's shared canvas.
- **Same attribute, same meaning.** Everywhere in `.gui`, `x`/`y` means "my position inside my parent frame". The board is treated as an implicit frame, and each document's root is one of its children. No new name, no new concept ([P8](../PRINCIPLES.md), [P13](../PRINCIPLES.md)).
- **It sits with the size.** The root already carries `w` (and `h` when fixed). Position joins it on the same node, so a screen's box is read from one place.
- **Any root works.** `<col>`, `<row>`, `<frame>`, `<grid>` — every root type can take `x`/`y`, as every child of a frame already can.
- **Values:** numbers, as `x`/`y` are everywhere else. Negative values are allowed; boards have no fixed origin.

### 2. A screen's box

A screen's box on the board is its root's `x`, `y`, `w`, and its **height as rendered** — the fixed `h` of a `<frame>` root, or the computed content height of a `<col>`/`<row>`/`<grid>` root. This is the same box previews show today. A device height (`screen`, [RFC-0050](0050-screen-and-scroll.md)) does not change it.

### 3. Optional — absent means auto-arranged

Positions are never required. They appear only when someone places a screen ([P10](../PRINCIPLES.md)). A package with no positions shows the board every package shows today:

- Screens sit in **one row, in document order, top edges at `y = 0`**.
- The first starts at `x = 0`.
- Each next one starts **100** to the right of the previous one's right edge.

The gap is fixed by the format, not left to the renderer, so every tool shows the same default board ([P14](../PRINCIPLES.md)) — and so the positions an editor writes from it (§6) are the same whichever editor wrote them.

Absent is **not** `0 0`. A zero default would pile every unplaced screen at the origin — the worst board there is, and a default that hides its own problem ([P15](../PRINCIPLES.md)).

### 4. Both or neither

`x` without `y` (or `y` without `x`) on a root is a **lint error**. A renderer treats that document as unplaced. A half position is always a mistake, and guessing the missing axis would make it silent.

### 5. Screens never overlap

Two screens' boxes may not overlap. Touching edges is fine; sharing any area is not. Overlap is a **lint error**.

There is no stacking order and no `z`. A design board with one screen on top of another is always a mistake — an agent that miscounted, or two screens given the same position — never a design. Saying so outright is simpler than defining which one draws on top.

**Every consumer resolves the board the same way.** Given a package, the board is laid out by this one procedure:

1. **Placed screens, in document order.** Each keeps its position unless its box overlaps a screen already settled. If it does, it slides **right**, staying in its row: its `x` becomes the rightmost right edge among the settled screens it overlaps, plus 100. Repeat until it overlaps nothing, then it is settled.
2. **Unplaced screens, in document order** (no position, or half a position). They go in one row to the right of everything settled: the first starts 100 to the right of the rightmost settled edge, with its top at the topmost settled edge. Each next one starts 100 to the right of the previous. With nothing settled, this is the default row of §3.

The earlier document keeps its spot; the later one moves the least it can; rows stay rows. A board that is already valid comes out unchanged.

### 6. Who writes positions

| Consumer | Behaviour |
|---|---|
| **Read-only** — embed, previews, `gui render`, viewers | Resolve the board (§5) and draw it. Never write. |
| **Editor** — a tool that changes the package | Opening never writes. On the **first change to the board** — a move, an added screen — the editor writes every document's position as currently shown, resolved. From then on, each move writes only the screens that moved. |
| **Agent or code generator** | May leave positions out, or write some. A package with some screens placed and some not is valid; the unplaced ones join the end (§5). Overlap is not valid. |

Writing on the first change, not on open, keeps viewing free: a file opened and closed is byte-identical, and two people who only looked at it never conflict. Writing *every* position at once means nothing moves except the screen that was dragged.

### 7. Ignored wherever there is no board

A root's `x`/`y` means something only on a board. It is ignored when:

- a screen is rendered, previewed, embedded, or built on its own;
- the package has one document;
- the document is a standalone `.guix` ([RFC-0043](0043-standalone-guix.md)). Flattening keeps the attribute (flattening is lossless); renderers ignore it.

An app builder never reads it. It is board data, not screen data.

### 8. What the board is

- **The board is the package.** Packages are flat ([RFC-0042](0042-multi-document-packages.md)), so there is one board per package. If a later RFC adds document groups, each group is its own board, and `x`/`y` is relative to its group.
- **Only documents are placed.** `library.guix` and the `library/` directory ([RFC-0055](0055-library-directory.md)) are not documents and are not on the board. `x`/`y` on a library root is a lint warning.

### 9. Still refused

The rest of RFC-0042's line against editor state holds, and is now stated precisely:

- **No viewport, zoom, scroll position, or camera.** Where the editor is looking is the tool's business.
- **No selection, focus, lock, or hidden state.**
- **No board-level drawing.** Sticky notes, arrows, section labels, and connectors are not placed on the board by this RFC. Connections between screens are [RFC-0049](0049-connections.md)'s.

### 10. Not carried across tools

Board position is the package's own arrangement. Importers and exporters — Figma, Penpot, any other canvas tool — neither write it from the source's canvas nor read it back into one. A frame's position on another tool's canvas does not mean the same thing: those canvases hold work in progress, archived variants and scratch frames side by side, with their own origins and spacing. Exported screens arrive unplaced and are auto-arranged (§3); a designer places them on the board.

### 11. Amendments

**RFC-0042, *Non-goals*.** The first bullet is replaced:

> ~~**No canvas coordinates.** Documents have order, never x/y positions on a board.~~
> **No canvas coordinates inside a screen.** A document's root may say where the screen sits on the board ([RFC-0058](0058-board-placement.md)); nothing inside the layout tree may position one screen relative to another.

**P5, the Figma bullet.** Current:

> **Not Figma — no authoring state.** No edit history, no editor metadata, no tool internals, no "design-editor save file".

Amended:

> **Not Figma — no tool state.** No edit history, no viewport, zoom or selection, no editor metadata, no tool internals, no "design-editor save file". Where a designer *places* a screen is part of the design and may be recorded ([RFC-0058](0058-board-placement.md)); where the editor is *looking* is not.

The litmus test is unchanged. It already asks about "editor authoring state", and the amended bullet says what that means.

Both are applied in the change that accepts this RFC.

## Reasoning

### Grammar: a property that already exists

Where it sits ([P11](../PRINCIPLES.md)): **property**, **inline-single**, on the root layout node. No new tag, no new attribute name, no new value form. The only change is that the root — which had no parent frame, so `x`/`y` meant nothing on it — now has one. This is the lowest rung the format has.

### The three questions

| Question | Answer |
|---|---|
| **Build** — could an AI build the app from it? | Unaffected. Builders ignore board position. |
| **Learn** — does reading it teach how the UI is shaped? | Better. A row of screens with alternatives stacked under one step tells a reader what is a flow and what is a variant. |
| **Move** — does it survive Figma → `.gui` → Penpot? | Unaffected. Importers and exporters neither read nor write board position (§10). |

### Principle pass

| Principle | | Why |
|---|---|---|
| P1 interchange | neutral | Board position is the package's own; it is not mapped to or from other tools' canvases (§10). |
| P2 platform-agnostic | neutral | Says nothing about the target platform. |
| P3 faithful, not a save file | pass | The board is something a viewer sees. |
| P4 everything means something | pass | Position carries the designer's grouping of screens. |
| P5 not Figma | **amended** | Placement is design; viewport/selection stay out. See §11. |
| P6 intent vs computation | pass | Placement is intent; a renderer cannot derive it. When absent or invalid, the renderer computes the board by one fixed procedure. |
| P7 readable, token-efficient | pass | Two short attributes, only where placed. |
| P8 one vocabulary | pass | Same `x`/`y`, same meaning. |
| P9 common case compact | pass | Single-screen and unarranged packages write nothing. |
| P10 conventions | pass | Absent = auto-arranged. |
| P11 grammar | pass | Existing property, inline-single. |
| P12 pays its tax | pass | No new concept; reuses frame-child placement. No stacking order to define. |
| P13 fewer primitives | pass | The board is an implicit frame, not a new primitive. |
| P14 deterministic | pass | The gap and the resolution procedure are fixed, so every consumer draws the same board. |
| P15 honest | pass | No `0 0` default; half positions and overlap are lint errors, not silent guesses. |

### Why on the root, not on `<gui>`

`<gui>` says *who* the document is — `name`, `version`, `platform`, `source`. Size lives on the root layout node ([RFC-0021](0021-root-canvas-model.md)). Putting position on `<gui>` would split one box across two tags: `x`/`y` on one, `w` on another. Position belongs with size.

[RFC-0050](0050-screen-and-scroll.md) puts `screen` on `<gui>`, and that is consistent: `screen` describes the device, not the layout. Board position describes the layout's box.

### Why in each document, not in one board file

Each screen carries its own position:

- **No merge conflicts between people.** Two designers moving two screens touch two files. A shared board file would conflict on every concurrent move.
- **No broken references.** A board file names documents (`doc="signup"`). Rename or delete a screen and the board points at nothing. A position stored in the screen cannot point at the wrong screen.

### Why no overlap, rather than a stacking order

An earlier draft let screens overlap and painted later documents on top. That gave document order two jobs — reading order and paint order — and made "bring to front" a rename. But no one overlaps screens on a board on purpose. Forbidding it removes stacking from the format entirely, turns a silent visual mess into a lint error, and gives every consumer one rule to repair it with.

## Alternatives Considered

**A separate `board.guix` listing placements** (`<place doc="login" x="0" y="0"/>`) — Rejected. It keeps screen files from changing when a screen is moved, but that is a one-line change. In exchange it concentrates every move in one file (merge conflicts), introduces references by name that can dangle, and adds a reserved file. It was argued as allowing one screen on several boards; with groups as folders, a screen is on exactly one board.

**`x`/`y` on `<gui>`** — Rejected. `<gui>` is identity, not layout. It splits position from size.

**Move `w`/`h` up to `<gui>` beside `x`/`y`** — Rejected. Height is usually computed from content ([RFC-0021](0021-root-canvas-model.md)), so `<gui>` could never hold a whole box anyway. The root would still carry its own width, giving two sources for one number. And it would change every existing file to put two attributes side by side.

**A reserved root tag (`<body>`, `<screen>`)** — Rejected. The first layout node already *is* the screen, by position ([RFC-0042](0042-multi-document-packages.md), *Every `.guix` file already has two halves*). A wrapper adds a line and an indent level to every file for a boundary readers already see.

**Required `x`/`y`, or `0 0` when absent** — Rejected. Requiring it makes every AI author plan a grid it does not need ([P6](../PRINCIPLES.md), the RFC-0021 lesson), makes every existing package invalid, and a `0 0` default piles screens on top of each other.

**Stacking by document order, or a `z` attribute** — Rejected. See *Why no overlap*.

**Resolve an overlap by moving the screen to the end of the board** — Rejected. Simpler, but it throws away where the author put the screen. Sliding right in its row keeps it near its intended place.

**Editors write positions when a file is opened** — Rejected. Viewing would change the file: a diff from looking, and merge conflicts between people who only looked. Writing on the first change gives the same board with no side effect.

**Leave the auto-arrange gap to the renderer** — Rejected. Tools would show different default boards, and the first editor to write positions would bake its own gap into the file.

**Keep the non-goal; let editors store layout in a sidecar** — Rejected. Every editor would invent its own sidecar, layout would not survive moving between tools, and agents reading the package would not see it. This is the "tool every consumer rebuilds privately" pattern [RFC-0054](0054-folder-form-packages.md) ended for folders.

## Drawbacks

- **Overlap depends on rendered height.** Content height is computed, and renderers differ slightly (text shaping alone varies by a few percent). Screens placed edge to edge could overlap in one renderer and not another, and get nudged in one only. Screens placed with a real gap are unaffected, and an editor writes its result back, so the effect is a small, one-time nudge.
- **Moving a screen changes that screen's file.** A one-line diff on `x`/`y`. Semantic diff (`gui diff`) reports it as a move.
- **The first board change rewrites every document.** Writing all positions at once is one large, one-time diff — every document gains `x`/`y`. This is the price of nothing jumping.
- **The overlap check needs layout.** A parser alone cannot know a `<col>`'s height, so overlap is checked only where the package is laid out (kit), not by a bare parser. Half positions are checked anywhere.
- **The non-goal is narrower now.** RFC-0042's "no canvas coordinates" was a bright line. "No coordinates *inside a screen*, no tool state" is a finer one and needs the same review discipline.

## Implementation Notes

- **Spec.** `spec/DOTGUI.md`: a *Board* section stating §2–§8. `spec/REFERENCE.md` and `spec/spec.json`: `x`/`y` documented on root layout nodes as board position.
- **Kit — `layoutBoard(package)`.** One shared function returning each document's resolved box (§2, §3, §5). Embed, previews, `gui render`, and Popover all call it; no consumer re-implements the procedure. The gap (100) is a constant exported from kit.
- **Kit — lint.** `board-half-position` (error, parser-level), `board-overlap` (error, needs layout; reported against the later document), `board-position-on-library` (warning).
- **Kit — write.** A helper that takes the resolved boxes and writes `x`/`y` onto every document's root, for editors to call on their first board change.
- **Embed / previews / `gui render`.** Draw the board from `layoutBoard()`. Never write.
- **Popover.**
  1. Read: draw the board from `layoutBoard()`.
  2. First board change (drag or add): write every document's resolved position, then apply the change.
  3. Afterwards: a drag writes only the moved screen. Dropping a screen onto another is refused or resolved by §5 before writing — the file is never saved with an overlap.
  4. A new screen gets a position at write time (end of the row, or where it was dropped).
- **CLI.** `gui lint` reports the three rules; `gui diff` reports a changed root `x`/`y` as "moved".
- **Importers and exporters.** Write and read no board position (§10).

## Test Cases

| Package | Expected board |
|---|---|
| 3 documents, no positions, widths 390 | `(0,0)`, `(490,0)`, `(980,0)` |
| 1 document with `x="500" y="200"` | Single screen drawn alone; position ignored |
| A at `0 0`, B at `0 0` (both w 390) | A at `(0,0)`; B slides to `(490,0)`; lint `board-overlap` on B |
| A at `0 0`, B at `200 0`, C at `490 0` (w 390) | A `(0,0)`; B overlaps A → `(490,0)`; C overlaps B → `(980,0)` |
| A at `0 0`, B at `0 1000`, C unplaced (A h 844, B h 600) | A, B unchanged; C at `(490,0)` |
| A at `0 0`, B with `x="300"` only | B treated as unplaced → `(490,0)`; lint `board-half-position` |
| A at `0 0`, B at `390 0` (touching, w 390) | Valid; both unchanged |
| `library.guix` root with `x="0" y="0"` | Library not on the board; lint `board-position-on-library` (warning) |
| Editor opens a package with no positions and closes it | File byte-identical |
| Editor drags B in a package with no positions | Every document gains `x`/`y` as shown; B has its new position |
| Valid board resolved by `layoutBoard()` | Output equals input |

## Unresolved Questions

None of these block implementation.

- **`preview.webp`.** RFC-0042 makes it a contact sheet in order. When positions exist, should it show the board as arranged?
- **Groups.** This RFC assumes one board per package. A groups RFC (folders as pages) would make one board per group, with positions relative to the group — and must say what happens to a screen's position when it moves between groups.
- **Board labels.** Section titles on the board ("Onboarding", "Errors") are the most likely next request. They need their own RFC; tools should not store them in a sidecar meanwhile.
