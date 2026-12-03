# dotgui

**UI as text.**

dotgui is an open format for describing user interfaces as plain, portable markup. Export any Figma screen to a `.gui` file. Render it in a browser. Feed it to an AI agent. Build with it programmatically.

> This document is the **prose specification** — the format's intent, rationale, and semantics. For the exhaustive, always-in-sync **element & attribute reference** (generated from the canonical types), see [REFERENCE.md](REFERENCE.md).

No proprietary decoder. No binary blob. No context lost in translation.

---

## Why it exists

Design tools store UI as proprietary formats — binary APIs, closed schemas, data you can only access through vendor SDKs. That works fine for designers. It breaks down the moment you want code or AI to reason about a screen.

Screenshots are imprecise. SVG exports are layout-blind. JSON from the Figma API is verbose, deeply nested, and saturated with authoring noise that has nothing to do with how the screen actually looks.

**dotgui exists because there should be one format that works equally well for a human reading it, a renderer drawing it, and an AI agent reasoning about it.**

That format is text. Structured, readable, self-contained text.

---

## Ethos

### Text is the interface

A `.gui` file is plain markup — XML-inspired, human-readable, purpose-built for UI. You can open it in any editor, diff it in git, pipe it through a shell script, paste it into a prompt. No tooling required to read it. The format is the documentation.

### One package, complete picture

A `.gui` file is a ZIP package. Structure, styles, design tokens, font declarations, binary assets (images, vector artwork), and a preview thumbnail all live in one place. You hand someone a `.gui` file and they have everything — including a visual preview before they open anything.

### Fidelity to source

The format belongs to no tool — it is a neutral interchange format for UI, the way SVG is for vector art (see [PRINCIPLES.md](../PRINCIPLES.md), P1). Any tool can write it and any tool can read it; a source tool's data model is an *input* to an extractor, never the format itself ([RFC-0003](../rfcs/0003-not-figma-data-model.md)).

In practice we focus first on **Figma**, because that is where the overwhelming majority of UI design happens today — the format has to earn its keep in the tool people actually use. But "Figma-first" is a priority, not an identity: `.gui` is meant to describe *any* UI, from any tool, of any era. Auto-layout, fills, gradients, effects, constraints, mixed-style text, image crops, blend modes — everything a design contains is preserved exactly. Nothing is approximated, summarized, or dropped because it was inconvenient to encode. If it's on screen, it's in the file.

### Readable by machines and humans

Attributes are named for what they mean, not what the internal data model calls them. `font-weight="700"` not `fontWeight: [700, 700]`. `direction="horizontal"` not `layoutMode: "HORIZONTAL"`. A file that reads naturally is also a file an LLM can reason about without a translation layer.

### No AI in the format pipeline

The Figma plugin that produces `.gui` is deterministic and rule-based. The cleanup pass that tidies it (now part of `@dotgui/kit`) is deterministic and rule-based. Neither invents meaning, infers intent, or guesses at what the designer meant. The format carries what the design contains — nothing more.

### Visual impact is zero

The cleanup pass is explicitly forbidden from making changes that alter visual output. Every transformation either provably preserves the render or is skipped and logged. Structural cleanup is not an excuse to silently change what the user sees.

### Platform-agnostic

`.gui` makes no assumptions about the target platform. It describes visual structure and properties — not React components, not CSS classes, not SwiftUI views. What you build from it is your decision.

---

## The Pipeline

```
Figma Design
     ↓
dotgui-figma (Figma plugin)
     ↓
raw.gui  (package: design.guix + preview.webp + assets/)
     ↓
gui-optimizer
     ↓
optimized.gui
     ↓
dotgui-render   /   AI Agent   /   Code Generator
```

Each stage has a single, well-defined responsibility. The extractor doesn't optimize. The optimizer doesn't render. The renderer doesn't modify the document. They compose cleanly because they stay in their lane.

---

## The Format

### The .gui package

`.gui` is the format. Always. To the designer, the tool, the renderer, and the AI — the file is `.gui`.

Internally, a `.gui` file is a ZIP package. The markup lives inside as `design.guix` — but that is an implementation detail, never surfaced to the outside. A program that needs to distinguish a package from a raw markup string uses magic bytes: ZIP starts with `PK`, markup starts with `<`.

A package may also be a **directory whose name ends in `.gui`**, holding exactly the same entries ([RFC-0054](../rfcs/0054-folder-form-packages.md)). The ZIP is the form a package is sent in; the directory is the form it is worked on, by an editor, an agent or version control. Converting between them changes no byte. A package is its documents, `library.guix`, `preview.webp` and `assets/` — anything else, and any name starting with `.`, is ignored and reported. Symbolic links, paths that leave the package, and two paths differing only in case or Unicode normalization are errors.

The package library may be one file, `library.guix`, or a directory, `library/`, whose `.guix` files together form the one library — never both ([RFC-0055](../rfcs/0055-library-directory.md)). Subfolders are organisation only, a name declared in two library files is an error naming both, and every file in a package with `library/` declares 0.4.2 or higher. The recommended layout is `library/tokens.guix`, `library/styles.guix` and one `library/components/<name>.guix` per component.

### Multi-document packages

A package may carry one document or many ([RFC-0042](../rfcs/0042-multi-document-packages.md)). **One `.guix` document is exactly one screen, with exactly one root layout node**; everything else is container structure.

```
onboarding.gui
├── 01-welcome.guix
├── 02-signup.guix
├── 03-verify.guix
├── library.guix          ← optional: shared declarations
├── preview.webp          ← contact sheet of the documents in order
└── assets/
    └── logo.svg
```

- Documents sit flat at the package root. One is single-document, more than one is multi-document; a consumer lists the package to find out. `design.guix` is the conventional name for a single document, not a reserved one.
- Order is the lexical sort of the filenames, so prefix them where order matters.
- `library.guix` (or `library/`) is the one reserved name and never a screen. Everything above its layout root is shared with every document; its own layout root is local and makes a natural style guide.
- Resolution is implicit: a name a document does not declare resolves to the library. A name found in neither is an error, and redeclaring a library name is an error, not an override.
- `assets/` is shared at the package root and deduplicated across documents.
- Every document in a multi-document package declares `0.3` or higher.

#### The board

The screens of a package sit on one shared canvas, the **board** ([RFC-0058](../rfcs/0058-board-placement.md)). A document's root layout node may say where its screen sits, with the same `x`/`y` every frame child uses:

```xml
<!-- 02-signup.guix -->
<gui version="0.4.5" name="Sign up">
  <col x="490" y="0" w="390"> … </col>
</gui>
```

- **A screen's box** is its root's `x`, `y`, `w`, and its height as rendered (a `<frame>`'s fixed `h`, or a `<col>`'s content height). Negative values are allowed.
- **Optional.** With no position, screens sit in one row in document order, tops at `y = 0`, the first at `x = 0`, each **100** to the right of the previous one. Absent is not `0 0`.
- **Both or neither.** `x` without `y` (or the reverse) is a lint error, and the screen is treated as unplaced.
- **No overlap.** Screens may touch, never overlap; overlap is a lint error. Every consumer resolves the board the same way: placed screens in document order keep their spot unless they overlap one already settled, then slide right to the rightmost overlapped edge plus 100, until clear; unplaced screens follow in one row to the right of everything settled, tops at the topmost settled edge, 100 apart. A valid board comes out unchanged.
- **Who writes.** Viewers never write. An editor writes nothing on open; on the first change to the board it writes every document's position as shown, then only the screens that move. Agents may leave positions out.
- **Ignored where there is no board:** a screen drawn on its own, a package of one document, a standalone `.guix`. `x`/`y` on the library's root is a warning — the library is not on the board.
- **Position, not tool state.** Each screen file stores its own position; there is no board file. Viewport, zoom, selection, and board labels stay out.
- **Not carried across tools.** Importers and exporters neither write nor read board position: another tool's canvas position does not mean the same thing. Imported screens arrive unplaced.

### Standalone `.guix`

A bare `.guix` document is a first-class distribution form ([RFC-0043](../rfcs/0043-standalone-guix.md)). The package is for handing a design to someone; the standalone document is for serving one screen at a URL, where an agent can `GET` and read it.

| | `.gui` package | standalone `.guix` |
|---|---|---|
| Contains | documents, library, assets, preview | one document |
| Screens | one or many | exactly one |
| Assets | local, in `assets/` | absolute URLs only |
| Offline | yes | no, assets are fetched |

- A standalone document may not reference a local asset path: `src="assets/hero.webp"` is an error there, not a missing image.
- **`data:` URIs are never an asset reference**, in a package or standalone, at any size. (A host program may still hand a renderer a pre-resolved asset map at runtime.)
- There is no flag and no preview. A document that declares everything it uses and references only absolute URLs is standalone.
- It becomes a package when it needs a local asset or a second screen. It declares `0.3` or higher.

### Package Structure

```
checkout.gui  (ZIP)
├── design.guix       ← the UI markup
├── preview.webp      ← thumbnail for verification and previewing
└── assets/
    ├── img-1.webp
    └── svg-1.svg
```

The `preview.webp` is not decoration — it is the face of the file. Before any tool opens or parses the markup, the preview can be shown. It is the visual verification that the export captured what the designer intended.

### design.guix structure

The root element is `<gui>`. Everything else is a child.

```xml
<gui version="0.4.4" name="Checkout">
  <tokens>
    <color name="primary" value="#007AFF" />
    <number name="space-md" value="16" />
  </tokens>
  <fonts>
    <font family="Inter" source="google" weights="400 600 700" styles="normal" />
  </fonts>
  <col w="390" fill="#F2F2F7" gap="16" p="24">
    <text value="Checkout" font-family="Inter" font-size="28" font-weight="700" fill="#1C1C1E" />
    ...
  </col>
</gui>
```

### Root Element

`<gui>` is a document envelope — never rendered. Direct children are metadata blocks or exactly one root layout node. Metadata always precedes the layout root.

| Attr | Description |
|---|---|
| `version` | Spec version: a chapter (`0.4`) or a point in it (`0.4.4`). Consumers refuse a version newer than they read. |
| `name` | Screen or layer name |
| `platform` | Intended platform: `ios`, `android`, `web`, `desktop`, … Describes intent only ([RFC-0036](../rfcs/0036-gui-meta-block.md)) |
| `source` | The tool that exported the file; exporters only ([RFC-0036](../rfcs/0036-gui-meta-block.md)) |
| `uid` / `release` | A library package's identity and release ([RFC-0056](../rfcs/0056-linked-libraries.md)) |
| `template` | This document is a starting point to copy, not a screen to ship ([RFC-0057](../rfcs/0057-describing-library-items.md)) |

### Root Canvas

The first layout tag under `<gui>` defines the canvas. Two patterns:

| Root | When | `h` |
|---|---|---|
| `<col w="390">` | Content-driven screen, AI-authored | absent — hugs children |
| `<frame w="390" h="844">` | Fixed artboard, Figma export | required |

`<frame>` children are absolutely positioned. `<col>` children flow vertically. Default to `<col>` — it cannot clip content.

In a package of several screens the root may also carry `x`/`y`: where the screen sits on the board (see *The board*). Drawn on its own, a screen ignores it.

### Colors and dimensions

A color is written in one of three notations, everywhere a color goes — fills, strokes, borders, shadows, gradient stops, tokens and fill styles ([RFC-0033](../rfcs/0033-color-and-dimension-units.md)):

| Notation | Example | For |
|---|---|---|
| Hex | `#FF0000` / `#FF000080` | Opaque colors; the default |
| `rgba()` | `rgba(255, 0, 0, 0.5)` | A color with opacity |
| `oklch()` | `oklch(0.6 0.2 250 / 0.5)` | Wide-gamut color, stored as written |

`rgb()` is drawn for existing exports but is not part of the format; write hex. `fill` colors every node — a frame's background, a text's glyphs — and `border` outlines it; there is no `color` on text and no `stroke` attribute ([RFC-0022](../rfcs/0022-fill-and-border.md)). Named colors, `hsl()` and 3-digit hex are not accepted.

A dimension is a bare number in pixels. Sizes — `w`, `h`, `min-width`, `max-width`, `min-height`, `max-height` — may also be a share of the parent: `w="50%"`. There is no `px` suffix, `rem`, `vw`/`vh` or `calc()`. Grid track lists (`cols`, `rows`) keep their own syntax.

### Tokens

Design system primitives. Referenced anywhere in the tree with `$name`.

```xml
<tokens>
  <color name="primary" value="#007AFF" />
  <number name="radius-card" value="12" />
  <string name="font-base" value="Inter" />
</tokens>
```

```xml
<rect fill="$primary" radius="$radius-card" />
```

### Token Modes

A token may hold more than one value — one per **mode**. Light/dark is the
common case; brand and density are others. The mechanism is generic: a *mode* is
any dimension along which a design's values change. (RFC-0037.)

**Scope:** modes apply to the scalar token types only — `color`, `number`,
`string`. They swap *values*; they never restructure the tree.

#### 1. Declare the axes

A mode **axis** is document-level metadata, sibling to `<tokens>` / `<fonts>`,
never rendered. The axis is named: `name` is its identity, `values` enumerates
its modes, `default` picks the one used when none is active.

One axis uses the bare, self-closing `<mode>`:

```xml
<mode name="theme" values="light dark" default="light" />
```

Two or more axes wrap each `<mode>` in a `<modes>` container:

```xml
<modes>
  <mode name="theme"   values="light dark"          default="light" />
  <mode name="density" values="comfortable compact" default="comfortable" />
</modes>
```

| Attr | Description |
|---|---|
| `name` | Axis identity, author-chosen (`theme`, `brand`, `density`, …) |
| `values` | Space-separated list of the axis's mode values |
| `default` | Value used when no mode is active; must be one of `values` (falls back to the first value if omitted) |

#### 2. Give a token per-mode values

A token varies by mode with `{axis}-{value}` attributes. A token with a plain
`value` (and no axis-prefixed attributes) is **constant across all modes** — the
single-value form is unchanged.

```xml
<tokens>
  <color  name="bg"          theme-light="#FFFFFF" theme-dark="#000000" />
  <color  name="primary"     theme-light="#007AFF" theme-dark="#0A84FF" />
  <string name="cta"         theme-light="Get started" theme-dark="Start now" />
  <number name="radius-card" value="12" />                  <!-- constant -->
</tokens>
```

A token that omits one of an axis's values falls back to that axis's `default`
at resolution time.

#### 3. Apply a mode — root or any layer

A mode is made active with a `mode-{axis}` attribute on the root node or any
layout node. It applies to that node and everything beneath it, until a
descendant overrides it (nearest ancestor wins — exactly Figma's per-frame mode).
Axes are independent attributes and compose.

```xml
<col mode-theme="dark" mode-density="compact">   <!-- dark + compact subtree -->
  <text fill="$primary" value="…" />
  <col mode-theme="light">                       <!-- override: this card is light -->
    <text fill="$primary" value="…" />
  </col>
</col>
```

**The file declares the mode; the renderer resolves the value.** The tree stores
`$token` references plus which mode is active where — never a resolved color. The
resolution cascade for an axis at a node, in order:

1. the nearest ancestor-or-self `mode-{axis}` attribute, else
2. the active mode supplied by the consumer at render time (optional), else
3. that axis's `default`, else
4. the token's constant value.

Because of step 2, a file that pins no mode is fully consumer-controllable — a
renderer or playground can flip it to dark at render time. A subtree that pins
`mode-{axis}` keeps its mode regardless (a deliberate design choice, like a light
hero on a dark page). Two sibling subtrees with different pins render both
appearances side by side in one pass.

**To make a value themeable, it must be a token.** Per-mode values live only on
token definitions in `<tokens>`; an inline literal is static across modes — the
same rule as Figma, where only variable-bound properties change between modes.

### Linked libraries

A `<library>` block holds declarations copied from another `.gui` package and records where they came from: `name`, the library's `uid`, the `release` they were taken from, an optional `src` to find it again, and the `source` tool its `source-id`s read against ([RFC-0056](../rfcs/0056-linked-libraries.md)). Its children are ordinary declaration blocks and resolve as if written directly; a renderer never fetches `src`, so the package renders offline exactly as before. Names stay unique across the package, an identical mode axis may repeat, blocks do not nest, and a document with one declares 0.4.4 or higher. A package used as a library declares `uid` and `release` on the root of the file that holds its library part.

```xml
<library name="acme-ds" uid="7f3e9a1c-…" release="1.4.0" src="../libraries/acme-ds.gui" source="figma">
  <tokens><color name="primary" value="#3B5BFD" /></tokens>
</library>
```

### Descriptions and templates

A library item may say what it is for: `description` on a component, component set, variant, token or style — plain text, one or two sentences, never rendered ([RFC-0057](../rfcs/0057-describing-library-items.md)). An exporter copies the source tool's description verbatim and never writes one of its own.

```xml
<color name="primary" value="#3B5BFD" description="Brand colour for the single main action on a screen. Not for links." />
```

`template` on a document's `<gui>` marks it as a starting point to copy rather than a screen to ship. It changes nothing on screen, and `library.guix` or a `library/` file cannot be one.

### Styles

Named text styles from the design system. Each `<text-style>` captures a full typography definition. Text nodes reference a style by name — individual font attrs are omitted when a style is applied.

```xml
<styles>
  <text-style name="Heading/H1" font-family="Inter" font-size="32" font-weight="700" line-height="40" />
  <text-style name="Body/Regular" font-family="Inter" font-size="16" font-weight="400" line-height="24" />
</styles>
```

```xml
<text text-style="Heading/H1" value="Welcome" x="24" y="80" fill="#1C1C1E" />
```

Color and layout attrs are always inlined — they are not part of the text style definition. Only styles used in the exported tree are emitted.

### Fonts

Font declarations for the renderer. The renderer uses these to load Google Fonts or fall back gracefully.

```xml
<fonts>
  <font family="Inter" source="google" category="sans-serif"
        weights="400 600 700" styles="normal italic" />
  <font family="SF Pro" source="system" weights="400 600" styles="normal" />
</fonts>
```

`source` is one of `google`, `system`, or `unresolved`. Text nodes still carry their own `font-family` and `font-weight` — the fonts block makes those families resolvable.

### Assets

Images and vector artwork are embedded in the package under `assets/` and referenced inline — no declaration block, no `$id` indirection.

```xml
<!-- embedded raster — stored in assets/ inside the package -->
<img src="assets/hero.webp" w="320" h="200" fit="cover" />

<!-- embedded vector -->
<img src="assets/logo.svg" w="120" h="32" />

<!-- external URL — fallback only when embedding is not possible -->
<img src="https://example.com/photo.jpg" w="320" h="200" fit="cover" />
```

All raster images are converted to WebP by the plugin (0.85 quality). The renderer loads `assets/...` paths from the package and `https://` URLs from the network. If a URL reference fails to load, the renderer shows an `asset not loaded` error state — no silent failure.

### Components & Instances

Reusable UI building blocks. A `<components>` block at the top of the document holds all component definitions. Each component declares its overridable surface via a `<props>` block. Instances reference a component by id and pass prop values as flat attributes.

#### Structure

```xml
<components>
  <component name="Button" id="comp-button">
    <props>
      <prop name="label" type="string" target="label" />
      <prop name="show-icon" type="boolean" target="icon" />
      <prop name="bg" type="color" target="surface" />
    </props>
    <row id="surface" gap="8" p="12 24" fill="$primary" radius="8">
      <svg id="icon" src="$svg-arrow" w="16" h="16" />
      <text id="label" value="Button" font-size="16" font-weight="600" fill="#fff" />
    </row>
  </component>
</components>

<instance component="comp-button" x="24" y="48"
  label="Get Started"
  show-icon="false"
  bg="#FF3B30" />
```

---

#### Prop types

Every `<prop>` has a data type that determines how the value is applied to the target layer when an instance passes it.

| type | Applied as | `bind` required |
|---|---|---|
| `string` | `value` attr on the target `<text>` layer | no |
| `boolean` | Removes target layer from render when `"false"` | no |
| `color` | `fill` attr on the target layer | no |
| `image` | `src` attr on the target `<img>` layer | no |
| `component` | `component` attr on a target `<instance>` — swaps the nested instance | no |
| `number` | The layout or visual property named by `bind` | **yes** |

`bind` accepts: `radius`, `opacity`, `gap`, `font-size`, `stroke-width`, `font-weight`, `letter-spacing`, `line-height`, `padding`, `pt`, `pr`, `pb`, `pl`.

---

#### `target` — binding a prop to layers

`target` is the `id` of the layer this prop applies to.

**Optional for `string`** when the component body has exactly one `<text>` layer:

```xml
<!-- implicit — only one text layer -->
<prop name="label" type="string" />

<!-- explicit — multiple text layers require disambiguation -->
<prop name="title"    type="string" target="card-title" />
<prop name="subtitle" type="string" target="card-subtitle" />
```

**Space-separated list** to apply one value to multiple layers at once:

```xml
<!-- accent color drives icon, label, and indicator together -->
<prop name="accent" type="color" target="icon label indicator" />
```

Works for all prop types. A `boolean` prop can show/hide multiple layers; a `number` with `bind="opacity"` can fade multiple layers together.

---

#### 1. String — text content

```xml
<props>
  <prop name="title"    type="string" target="card-title" />
  <prop name="subtitle" type="string" target="card-subtitle" />
</props>

<instance component="comp-card" title="Hello" subtitle="World" />
```

---

#### 2. Boolean — show / hide a layer

The component body defines the default state. Passing `"false"` removes the layer from render.

```xml
<props>
  <prop name="show-icon" type="boolean" target="icon" />
</props>

<!-- icon visible (default) -->
<instance component="comp-button" label="Continue" />

<!-- icon hidden -->
<instance component="comp-button" label="Skip" show-icon="false" />
```

---

#### 3. Color — fill override

```xml
<props>
  <prop name="bg"    type="color" target="surface" />
  <prop name="color" type="color" target="label" />
</props>

<instance component="comp-badge" label="Live"  bg="#FF3B30"  color="#fff" />
<instance component="comp-badge" label="Draft" bg="$gray-200" color="$gray-800" />
```

Token references (`$name`) work the same as hex values.

---

#### 4. Image — asset swap

```xml
<props>
  <prop name="photo" type="image" target="photo" />
</props>

<instance component="comp-avatar" photo="$img-user-1" />
<instance component="comp-avatar" photo="$img-user-2" />
```

---

#### 5. Component — nested instance swap

Replaces a nested `<instance>` inside the component body with a different component. The value is the replacement component's id.

```xml
<props>
  <prop name="leading-icon" type="component" target="leading-icon" />
</props>

<instance component="comp-list-item" label="Notifications" leading-icon="comp-icon-bell" />
<instance component="comp-list-item" label="Settings"      leading-icon="comp-icon-gear" />
```

---

#### 6. Number — numeric property override

Overrides any numeric layout or visual property. The `bind` attr names the property.

```xml
<props>
  <prop name="radius"  type="number" target="surface" bind="radius" />
  <prop name="opacity" type="number" target="surface" bind="opacity" />
  <prop name="gap"     type="number" target="body"    bind="gap" />
</props>

<instance component="comp-card" title="Pill" radius="99" />
<instance component="comp-card" title="Faded" opacity="0.4" />
```

---

#### Component sets (variants)

A `<component-set>` groups related variants. Each `<variant>` has key-value attrs identifying it and its own `<props>` block. Instances always reference a specific variant id — not the component-set id.

```xml
<components>
  <component-set name="Button" id="compset-button">
    <variant id="comp-button-primary" style="primary">
      <props>
        <prop name="label"     type="string"  target="label" />
        <prop name="show-icon" type="boolean" target="icon" />
        <prop name="bg"        type="color"   target="surface" />
      </props>
      <row id="surface" gap="8" p="12 24" fill="$primary" radius="8">
        <svg id="icon" src="$svg-arrow" w="16" h="16" />
        <text id="label" value="Button" font-size="16" font-weight="600" fill="#fff" />
      </row>
    </variant>
    <variant id="comp-button-secondary" style="secondary">
      <props>
        <prop name="label" type="string" target="label" />
      </props>
      <row gap="8" p="12 24" border="1.5 $primary" radius="8">
        <text id="label" value="Button" font-size="16" font-weight="600" fill="$primary" />
      </row>
    </variant>
  </component-set>
</components>

<instance component="comp-button-primary"   label="Continue" />
<instance component="comp-button-secondary" label="Cancel" />
<instance component="comp-button-primary"   label="Buy Now" show-icon="false" bg="#FF3B30" />
```

---

#### Detached instances

When an instance overrides more than 75% of the component body's layers (minimum 4 layers), it is considered structurally diverged. It is emitted as an inline node tree rather than an `<instance>` reference. A `component` attr is preserved as origin metadata — it is informational only and carries no rendering semantics.

```xml
<!-- detached — too many overrides, emitted as inline tree -->
<col component="comp-card" gap="16" p="16" fill="#FF3B30" radius="12">
  <text value="Custom title" font-size="18" font-weight="700" fill="#fff" />
  <img src="$img-custom" w="fill" h="120" fit="cover" radius="8" />
</col>
```

---

#### Ids, paths and source ids

Any node may carry `id`, and a node something points at must ([RFC-0046](../rfcs/0046-identity-and-source-ids.md)). A node nothing points at should not carry one.

- **Format:** lowercase kebab-case beginning with a letter — `[a-z][a-z0-9-]*`. An exporter generates it from the layer name (`"Button Label"` → `id="button-label"`), suffixing `-2`, `-3` on collision, and only on nodes that need one.
- **Scopes:** the screen tree of each document is one scope; each component and variant body is its own. Ids are unique within a scope. Slot content belongs to the scope that wrote it. Component and component-set ids are unique across the whole package.
- **`target`** on a `<prop>` names an id in the component body, or a **path** through instances in it: `tab-1/label` is the node `label` inside the instance `tab-1`. Every segment but the last must be an `<instance>` id; the next segment is read in that instance's component body. A target that does not resolve is an error.

```xml
<component id="comp-tabbar">
  <props>
    <prop name="first-label" type="string" target="tab-1/label" />
  </props>
  <row gap="8">
    <instance id="tab-1" component="comp-tab-item" />
    <instance id="tab-2" component="comp-tab-item" />
  </row>
</component>
```

`source-id` is the source tool's own handle for a node, read against `source` on the `<gui>` root. It is optional and written by exporters only, for exports meant to round-trip; the format never parses it, and a document with any `source-id` must declare `source`. What each tool writes is in [SOURCES.md](SOURCES.md).

`detached-from` on a layout container (`frame`, `stack`, `row`, `col`, `grid`, `group`) names the component it was detached from — an instance an exporter could not keep as one because it was overridden too heavily ([RFC-0035](../rfcs/0035-detached-from.md)). It holds a component or variant id declared in the document or its library and must resolve; it changes nothing on screen. A `slot-accept` that names the component accepts the detached container. `component` is valid only on `<instance>`.

```xml
<col detached-from="comp-heading-green" name="Heading">
  <text value="Search engine optimization" />
</col>
```

### Layout Tags

#### `<frame>` — Fixed container

Children are absolutely positioned. Maps to a Figma frame without auto-layout.

```xml
<frame w="390" h="844" fill="#FFFFFF" radius="16" clip>
  <text x="24" y="80" value="Hello" ... />
</frame>
```

#### `<stack>` — Auto-layout container

Children are flow-positioned. Maps to a Figma auto-layout frame.

```xml
<stack direction="vertical" gap="16" p="24 16"
       align="top-center"
       fill="#FFFFFF" radius="12">
  ...
</stack>
```

`direction` is `horizontal`, `vertical`, or `grid`. The `grid` direction is legacy — use the `<grid>` tag (RFC 032) for new work. Legacy grid adds `columns` (uniform column count), `gap`, and `align`.

**Sizing (`w` / `h`)**

On stack nodes, `w` and `h` are optional. Absent = hug content. Use `"fill"` to fill the parent, or a number for a fixed pixel size.

On `frame`, `shape`, `img`, and `svg` nodes, explicit `w` and `h` are normally required. **Exception:** a `frame` (or any node) that is a direct child of a `<grid>` with a `gc`/`gr` range does not need `w`/`h` — the range drives fill sizing instead.

**Padding (`p` / `pt` `pr` `pb` `pl`)**

`p` accepts CSS shorthand notation: `p="24"` sets all four sides; `p="24 16"` sets top/bottom + left/right; `p="8 16 12 16"` sets each side individually. Per-side attrs (`pt`, `pr`, `pb`, `pl`) override the shorthand when mixed.

**Gap**

`gap="16"` — fixed item spacing. `gap="auto"` (or bare `gap`) — space-between. Two-value `gap="16 10"` sets item gap + row gap (for `wrap` or `grid`).

**Align (9-point)**

`align` is a single 9-point position: `top-left`, `top-center`, `top-right`, `middle-left`, `middle-center`, `middle-right`, `bottom-left`, `bottom-center`, `bottom-right`. Also `stretch` and `baseline`. Replaces the old `align` + `justify` pair.

| Attr | Values | Default |
|---|---|---|
| `direction` | `horizontal`, `vertical`, `grid` | — |
| `gap` | `auto`, number, `"N N"` (item + row) | — |
| `align` | 9-point value (see above), `stretch`, `baseline` | `top-left` |
| `p` | CSS shorthand | — |
| `pt` `pr` `pb` `pl` | px | — |
| `wrap` | boolean presence | — |
| `columns` | number (legacy grid only — use `<grid cols="N">` instead) | — |

#### `<grid>` — Grid container (RFC 032)

The `<grid>` tag supports three modes determined by which attributes are present.

| Attrs present | Mode |
|---|---|
| `cols` and/or `rows` | Track grid — explicit track sizes, children placed by `gc`/`gr` |
| `unit` | Unit grid — fixed coordinate canvas, children placed by `gc`/`gr` |
| `cols`/`rows` + `unit` | ❌ Validation error — pick one |
| neither (legacy) | Auto-flow — `columns="N"` produces `repeat(N, 1fr)` |

**Sizing contract — universal across all modes**

`w` and `h` are always pixels. The fill-vs-hug decision on a grid child comes from whether `gc`/`gr` carries a range:

| `gc` / `gr` | `w` / `h` | Sizing |
|---|---|---|
| `"2/5"` (range) | absent | fills the spanned columns/rows (`100%`) |
| `"2/5"` (range) | `"80"` | 80 px fixed, anchored at the range start |
| `"2"` (start only) | absent | hugs content |
| `"2"` (start only) | `"80"` | 80 px fixed |

##### Mode 1 — Track Grid

Parent declares track sizes. Children declare which track they occupy via `gc`/`gr`.

**`<grid>` attrs — track mode**

| Attr | Example | Meaning |
|---|---|---|
| `cols` | `"3"` | 3 equal columns → `repeat(3, 1fr)` |
| | `"240 1fr"` | Mixed tracks — bare integer = px, explicit unit for `fr`/`auto`/`%` |
| | `"fill 200"` | Responsive — `repeat(auto-fill, minmax(200px, 1fr))` |
| `rows` | same rules | Row track sizes |
| `gap` | `"16"` / `"16 8"` | Column gap / row gap in px |
| `w`, `h` | existing | `fill` or fixed px |

Track template rules:
```
cols="3"        →  repeat(3, 1fr)
cols="240 1fr"  →  240px 1fr
cols="1fr 2fr"  →  1fr 2fr
cols="auto 1fr" →  auto 1fr
cols="fill 200" →  repeat(auto-fill, minmax(200px, 1fr))
```

**Child placement attrs — track mode**

| Attr | Example | Meaning |
|---|---|---|
| `gc` | `"1"` | Sit in column 1, hug content width |
| | `"2/5"` | Columns 2 through 5 inclusive — fills if no `w` |
| | `"1/-1"` | First to last column — spans all columns |
| `gr` | same rules | Row position |
| `col-span` | `"2"` / `"all"` | Span N columns from current position |
| `row-span` | `"2"` | Span N rows |

Range end is **inclusive** — `gc="2/5"` occupies columns 2, 3, 4, and 5 (CSS `grid-column: 2 / 6`). The `-1` sentinel is passed through as-is for full-span shorthand.

Children without `gc`/`gr` auto-flow into the next available cell.

```xml
<grid cols="200 1fr" rows="56 1fr" gap="0" w="fill" h="fill">

  <!-- gc range 1/-1 fills all columns; h="fill" added explicitly since gr has no range -->
  <row gc="1/-1" gr="1" h="fill" fill="#fff" p="0 20" align="middle-left" gap>
    <text value="Dashboard" font-size="17" font-weight="600" />
    <img w="28" h="28" radius="14" src="$avatar" />
  </row>

  <!-- gc="1" gr="2" — no range on either, no w/h → hugs; use fill on children instead -->
  <col gc="1" gr="2" fill="#f7f7f7" p="12" gap="2">
    <row w="fill" p="10 12" radius="8" fill="#007aff" align="middle-left">
      <text value="Home" fill="#fff" font-size="14" font-weight="500" />
    </row>
  </col>

  <col gc="2" gr="2" p="32" gap="16">
    <text value="Overview" font-size="22" font-weight="700" />
  </col>

</grid>
```

##### Mode 2 — Unit Grid

For floating, non-structured interfaces — overlapping cards, canvas-style components, dashboard widgets. Elements sit at intentional positions in a snapped coordinate space. Replaces `<frame>` + `abs` at component level.

**`<grid>` attrs — unit mode**

| Attr | Example | Meaning |
|---|---|---|
| `unit` | `"8"` | Each grid square = 8 px. Presence activates unit mode |
| `w` | `"320"` | Total canvas width in px |
| `h` | `"400"` | Total canvas height in px |

`w ÷ unit` and `h ÷ unit` give the column and row count of the coordinate space.

**Child placement attrs — unit mode**

| Attr | Example | Meaning |
|---|---|---|
| `gc` | `"5"` | Start at unit column 5, hug content width |
| | `"5/20"` | Unit columns 5 through 20 inclusive — fills if no `w` |
| `gr` | same rules | Unit row position |
| `w` | `"128"` | 128 px fixed width, positioned at `gc` start |
| `h` | `"48"` | 48 px fixed height, positioned at `gr` start |

`w` and `h` are always pixels. Use a `gc`/`gr` range for fill sizing, explicit `w`/`h` for fixed pixel sizing.

Children at overlapping coordinates stack in document order — first child is behind, last child is in front.

```xml
<grid unit="8" w="320" h="400" fill="#fff" radius="16">

  <!-- Cover: fills full width (cols 1–40) and 112px tall (rows 1–14) -->
  <img gc="1/40" gr="1/14" fit="cover" src="$cover" />

  <!-- Avatar: 128×128px fixed, positioned at col 13 row 9 -->
  <img gc="13" gr="9" w="128" h="128" fit="cover" radius="64" border="4 #fff" src="$avatar" />

  <!-- Online dot: 32×32px fixed -->
  <col gc="26" gr="21" w="32" h="32" fill="#34c759" radius="4" border="2 #fff" />

  <!-- Name + handle: fills cols 2–39, rows 27–32 -->
  <col gc="2/39" gr="27/32" align="middle-center" gap="2">
    <text value="Sarah Johnson" font-size="18" font-weight="700" fill="#111" />
    <text value="@sarahj" font-size="13" fill="#888" />
  </col>

  <!-- Stats: fills cols 2–39, rows 34–41 -->
  <row gc="2/39" gr="34/41" gap align="middle-center">
    <col w="fill" align="middle-center" gap="2">
      <text value="248" font-size="17" font-weight="700" />
      <text value="Posts" font-size="12" fill="#888" />
    </col>
    <col w="fill" align="middle-center" gap="2">
      <text value="12.4k" font-size="17" font-weight="700" />
      <text value="Followers" font-size="12" fill="#888" />
    </col>
  </row>

  <!-- Follow: 128×48px fixed -->
  <row gc="3" gr="44" w="128" h="48" fill="#007aff" radius="8" align="middle-center">
    <text value="Follow" fill="#fff" font-size="14" font-weight="600" />
  </row>

  <!-- Message: 128×48px fixed -->
  <row gc="22" gr="44" w="128" h="48" fill="#f0f0f0" radius="8" align="middle-center">
    <text value="Message" font-size="14" font-weight="600" fill="#111" />
  </row>

</grid>
```

##### `gc` / `gr` naming

`gc` = grid-column, `gr` = grid-row. Named to avoid collision with the `<col>` and `<row>` tag names:

```xml
<col gc="1" gr="2">      ← unambiguous
<row gc="1/-1" gr="1">   ← unambiguous
```

#### `<group>` — Logical grouping

No layout behavior. Children are absolutely positioned relative to the group origin.

```xml
<group x="0" y="0" w="390" h="200" opacity="0.8">
  ...
</group>
```

A mask is `mask-src` on a layout container — `frame`, `stack`, `row`, `col`, `grid` or `group` — and masks everything the container draws ([RFC-0028](../rfcs/0028-clipping-and-masks.md)). An exporter turns a design tool's mask layer into an SVG or raster asset and writes it there; the mask layer itself is not written.

```xml
<group x="0" y="0" w="390" h="200"
       mask-src="assets/mask-2.svg" mask-x="0" mask-y="0" mask-width="390" mask-height="200">
  ...
</group>
```

| Attr | Notes |
|---|---|
| `mask-src` | The mask: an SVG or raster asset |
| `mask-x` / `mask-y` | Position of the mask relative to the container; default `0` |
| `mask-width` / `mask-height` | Size of the mask; default the container's size |
| `mask-mode` | `alpha` (default) or `luminance` |
| `mask-invert` | Presence flag: cut the shape out instead of keeping it |

The other attributes mean nothing without `mask-src`. `clip` clips children to the box and its radius; `clip-path` clips to a shape — `inset()`, `circle()`, `ellipse()` or `polygon()`, with `%` of the node's box. There is no `mask` flag on a child, no `mask-composite`, and no `path()` or `url()` in `clip-path`.

### Content Tags

#### `<text>` — Text node

Single-style text is self-closing with a `value` attribute. Mixed-style text has `<segment>` children.

```xml
<!-- Single style -->
<text value="Welcome back" x="24" y="80" w="200" h="32"
      font-family="Inter" font-postscript="Inter-Bold" font-size="22" font-weight="700"
      fill="#1C1C1E" line-height="28" />

<!-- Mixed styles -->
<text x="24" y="80" w="200">
  <segment value="Pay " fill="#6E6E73" font-size="16" />
  <segment value="$42.00" fill="#1C1C1E" font-size="16" font-weight="700" />
</text>

<!-- Variable font with OpenType features -->
<text value="Dashboard" font-family="Inter" font-size="28" font-weight="700"
      font-variation='"wght" 700, "opsz" 28'
      font-feature='"tnum", "ss01"'
      fill="#1C1C1E" />

<!-- Decorated text with color and style -->
<text value="On sale" font-family="Inter" font-size="16"
      decoration="underline" decoration-color="#FF3B30"
      decoration-style="wavy" decoration-thickness="2"
      fill="#1C1C1E" />

<!-- List item -->
<text value="First item" font-family="Inter" font-size="16"
      list="disc" list-level="0" fill="#1C1C1E" />
```

**Text attributes**

| Attr | Values | Notes |
|---|---|---|
| `value` | string | Text content. Present on single-style; absent on mixed-style |
| `font-family` | string | Font family name, e.g. `"Inter"` |
| `font-postscript` | string | PostScript name, e.g. `"Inter-Bold"` (best-effort) |
| `font-style-name` | string | Original style name from the font, e.g. `"Bold Italic"` |
| `font-size` | number | Font size in px |
| `font-weight` | `100`–`900` | Numeric weight |
| `font-style` | `"italic"` | Omitted when normal |
| `font-variation` | string | CSS `font-variation-settings` value, e.g. `'"wght" 600, "wdth" 75'` |
| `font-feature` | string | CSS `font-feature-settings` value, e.g. `'"tnum", "ss01"'` |
| `line-height` | number or `"n%"` | px or percent. Omitted when auto |
| `letter-spacing` | number or `"n%"` | px or percent. Omitted when 0 |
| `baseline-shift` | number | Baseline offset in px. Positive = up |
| `paragraph-spacing` | number | Space after each paragraph in px |
| `paragraph-indent` | number | First-line indent in px |
| `align` | `"left"`, `"center"`, `"right"`, `"justified"` | Horizontal alignment. Default `left` |
| `vertical-align` | `"top"`, `"center"`, `"bottom"` | Vertical alignment within fixed-height box |
| `text-style` | string | Named text style reference (omits individual font attrs) |
| `fill` | hex, gradient, token | Text color |
| `fill-style` | string | Named fill style reference |
| `decoration` | `"underline"`, `"strikethrough"` | Text decoration line |
| `decoration-color` | hex | Color of the decoration line |
| `decoration-style` | `"solid"`, `"dashed"`, `"dotted"`, `"wavy"`, `"double"` | Decoration line style |
| `decoration-thickness` | number | Decoration line thickness in px |
| `text-case` | `"uppercase"`, `"lowercase"`, `"capitalize"`, `"small-caps"` | Text transform |
| `leading-trim` | `"cap-height"` | Trims leading to cap height |
| `text-resize` | `"hug"`, `"hug-height"`, `"fixed"`, `"truncate"` | Sizing mode from the source tool |
| `truncate` | boolean presence | Clip text with ellipsis when it overflows |
| `max-lines` | number | Maximum lines before clipping |
| `overflow` | `"clip"`, `"ellipsis"` | Explicit overflow behavior |
| `list` | `"disc"`, `"decimal"` | List marker type |
| `list-level` | number | List nesting depth (0-based) |
| `list-marker` | string | Custom marker string |
| `href` | URL | Wraps text in a hyperlink |

All segment-level attrs override text-level attrs for that segment. Segment attrs are a subset: `value`, `font-family`, `font-postscript`, `font-style-name`, `font-size`, `font-weight`, `font-style`, `font-variation`, `font-feature`, `line-height`, `letter-spacing`, `baseline-shift`, `fill`, `decoration`, `decoration-color`, `decoration-style`, `decoration-thickness`, `text-case`, `list`, `list-level`, `href`.

#### `<img>` — Image and vector asset

`<img>` handles both raster and vector assets. The renderer detects format from the file extension at render time — the author only writes `src`, `w`, and `h`.

```xml
<!-- raster — embedded in package -->
<img name="Hero Image" src="assets/hero.webp" x="0" y="0" w="390" h="240"
     fit="cover" radius="12" />

<!-- vector icon — embedded in package -->
<img src="assets/icon-close.svg" w="24" h="24" />

<!-- external URL — fallback only -->
<img src="https://example.com/photo.jpg" w="390" h="240" fit="cover" />
```

`fit` is `cover`, `contain`, `fill`, or `none`. The `name` attr carries the Figma layer name.

### Geometry Tags

#### `<rect>` — Rectangular box

Sugar for a childless `<frame>`. Signals decorative intent — no layout children. `w` and `h` are required.

```xml
<rect fill="$primary" w="340" h="52" />
<rect fill="$surface" w="320" h="64" radius="12" border="$line" />
<rect fill="none" border="2 dashed $focus inside" w="320" h="64" radius="8" />
```

Supports all visual attributes: `fill`, `border`, `radius`, `opacity`, `blend`, `rotation`, `appearance`. Does not accept layout attributes (`direction`, `gap`, `p`, `align`).

#### `<ellipse>` — Oval or circle

Sugar for `<frame radius="9999">`. Full-radius rendering is the contract — `radius` is not an attribute on `<ellipse>`. Equal dimensions produce a circle.

```xml
<ellipse fill="#FF3B30" w="8" h="8" />      <!-- circle -->
<ellipse fill="$blue" w="80" h="40" />      <!-- oval -->
<ellipse fill="none" border="2 $ink" w="48" h="48" />
```

Arc and donut shapes (progress rings, pie segments) are SVG assets referenced via `<img>`.

#### `<line>` — Separator

Sugar for a thin frame used as a visual divider. Default: horizontal, `thickness="1"`, `w="fill"`.

```xml
<line fill="$border" />                        <!-- horizontal, 1px, fill width -->
<line fill="$border" direction="vertical" />   <!-- vertical, 1px, fill height -->
<line fill="$gold" thickness="2" />            <!-- custom thickness -->
```

### Appearance Block

Used when a node has multiple fills, complex borders, or multiple effects. A non-layout child that describes the parent's complete paint and effect stack.

```xml
<frame w="320" h="180">
  <appearance>
    <fill type="image" src="assets/hero.webp" fit="crop" x="12" y="8" w="640" h="360" />
    <fill type="linear-gradient" value="linear-gradient(180deg, #00000000 0%, #00000099 100%)" blend="multiply" opacity="0.8" />
    <border color="$line" w="1" align="inside" />
    <effect type="drop-shadow" x="0" y="8" radius="24" spread="0" color="#00000033" />
  </appearance>
  ...
</frame>
```

All three stacks — fills, borders, effects — are ordered in document order. Simple single-paint cases use `fill="..."` directly on the element; simple single-border cases use the `border="..."` shorthand. Use `<appearance>` only when multiple layers, border stacks, or paint-level metadata (opacity, blend, transform) are needed.

`fill` types: `color`, `linear-gradient`, `radial-gradient`, `angular-gradient`, `image`.

`fill` attributes:

| Attr | Description | Notes |
|---|---|---|
| `type` | `color`, `linear-gradient`, `radial-gradient`, `angular-gradient`, `image` | Required |
| `value` | Hex color or gradient CSS string | For color and gradient fills |
| `src` | Asset path (`assets/img.webp`) | For image fills |
| `fit` | `cover`, `contain`, `crop`, `tile`, `fill`, `none` | Image scaling mode |
| `opacity` | `0`–`1` | Paint-level opacity; omitted when `1` |
| `blend` | `multiply`, `screen`, `overlay`, `darken`, `lighten`, ... | Paint-level blend mode; omitted when `normal` |
| `visible` | `false` | Emitted only for hidden paints that must be preserved |
| `x` / `y` | number | Crop offset in pixels (when `fit="crop"`) |
| `w` / `h` | number | Crop image dimensions in pixels (when `fit="crop"`) |
| `transform` | string | Compact transform matrix for exact gradient/image mapping |

`border` attributes (inside `<appearance>`):

| Attr | Description | Notes |
|---|---|---|
| `color` | Solid color or token ref | |
| `paint` | Gradient value for gradient borders | DOM renderer uses first solid stop as fallback |
| `w` | Stroke width in px | |
| `align` | `inside`, `center` (default), `outside` | |
| `style` | `solid` (default), `dashed`, `dotted` | |
| `dash` | Explicit dash pattern, e.g. `4 2` | SVG renderers only |
| `cap` | `butt`, `round`, `square`, `arrow-lines`, `arrow-equilateral` | SVG renderers only |
| `join` | `miter`, `round`, `bevel` | SVG renderers only |
| `opacity` | Border-level opacity | |
| `blend` | Border-level blend mode | |
| `visible` | `false` | Preserve hidden borders without rendering |

When `<appearance>` contains at least one `<border>`, the `border` shorthand on the parent element is ignored — the appearance stack owns all border rendering.

`effect` types:

| Type | Attrs | Notes |
|---|---|---|
| `drop-shadow` | `x y radius spread color blend` | |
| `inner-shadow` | `x y radius spread color blend` | |
| `layer-blur` | `radius` | Normal Figma layer blur |
| `background-blur` | `radius` | Figma background blur |
| `glass` | `radius saturation` | Figma glass/frosted effect. `saturation` is a percentage (e.g. `180` = 180%). |

### Fill Values

The `fill` attribute accepts:

| Value | Example |
|---|---|
| Hex opaque | `#1C1C1E` |
| Hex with alpha | `#1C1C1ECC` (last byte is alpha) |
| Linear gradient | `linear-gradient(135deg, #FF6B6B 0%, #4ECDC4 100%)` |
| Radial gradient | `radial-gradient(circle at 50% 30%, #FFF 0%, #000 100%)` |
| Angular gradient | `conic-gradient(from 0deg at 50% 50%, #F00 0deg, #00F 360deg)` |
| Token | `$primary` |

### Shared Visual Attributes

These apply to all layout, content, and geometry nodes:

| Attr | Values | Notes |
|---|---|---|
| `name` | string | Figma layer name |
| `opacity` | `0`–`1` | Omitted when `1` |
| `blend` | `multiply`, `screen`, `overlay`, `darken`, `lighten`, `linear-burn`, `linear-dodge`, ... | Omitted when `normal` or `pass-through` |
| `rotation` | degrees | Omitted when `0` |
| `constraint-h` | `right`, `center`, `scale`, `stretch` | `left` is default, omitted |
| `constraint-v` | `bottom`, `center`, `scale`, `stretch` | `top` is default, omitted |
| `w` | number, `"fill"` | Width. On stack/row/col: absent = hug. On frame/rect/ellipse/img/group: required |
| `h` | number, `"fill"` | Height. On stack/row/col: absent = hug. On frame/rect/ellipse/img/group: required |
| `abs` | boolean presence | Absolute child inside an auto-layout parent |
| `min-width` / `max-width` | px | Omitted when unset |
| `min-height` / `max-height` | px | Omitted when unset |
| `border` | shorthand string | Outline — `"[width] [color] [style] [align]"`. Defaults: `1 solid center`. Example: `"2 #333 dashed inside"` |
| `border-color` | color | Longhand — border color only |
| `border-width` | px | Longhand — border width only |
| `border-style` | `solid`, `dashed`, `dotted` | Longhand — border style only |
| `border-align` | `inside`, `center`, `outside` | Longhand — border alignment only |
| `border-top` | shorthand | Top edge only — `"[width] [color] [style]"`. Always inside-aligned |
| `border-right` | shorthand | Right edge only |
| `border-bottom` | shorthand | Bottom edge only |
| `border-left` | shorthand | Left edge only |

**`w` / `h` sizing rules**

| Node type | Absent means | `"fill"` | number |
|---|---|---|---|
| `stack`, `row`, `col` | hug content | fill parent | fixed px |
| `text` | hug content | fill parent | fixed px |
| `frame`, `rect`, `ellipse`, `img`, `group` | **required — must provide a value** | fill parent | fixed px |
| `line` | `w` defaults to `fill`, `h` defaults to `thickness` | — | fixed px |

**Boolean presence convention**

Bare attributes without a value are treated as `true`. `<frame clip>` = `<frame clip="true">`. Applies to: `clip`, `mask-invert`, `wrap`, `abs`, `truncate`, `reverse-z`.


---

## The Toolchain

### dotgui-figma

The Figma plugin. Select any visible layer — frame, component, group, shape, text, or vector — and export it as `.gui`. The plugin:

- Traverses the Figma layer tree and maps each node to its `.gui` equivalent
- Extracts and encodes all image fills as WebP (0.85 quality) via the Canvas API
- Emits RECTANGLE nodes as `<rect>`, ELLIPSE (no arc) as `<ellipse>`, LINE as `<line>`
- Exports VECTOR, STAR, POLYGON, BOOLEAN_OPERATION, and arc/donut ELLIPSE nodes as SVG assets stored in `assets/` and referenced via `<img src="assets/...">`
- Exports complex multi-layer graphic clusters (groups of graphic-only leaves) as SVG assets in `assets/`
- Resolves Figma Variables to `<tokens>` entries and emits `$token-name` references inline
- Resolves Figma Styles (text, fill, effect) to `<styles>` entries and emits `text-style`/`fill-style`/`effect-style` refs
- Handles mask groups: extracts the mask shape as an SVG asset, hoists it to `mask-src` on `<group>`
- Computes gradient angles and positions from Figma's transform matrices
- Collects font usage and validates families against the Google Fonts catalog
- Generates a PNG preview thumbnail

The extractor is deterministic. Given the same Figma layer, it always produces the same output. It does not guess, summarize, or interpret.

### Cleanup pass (in `@dotgui/kit`)

A post-processing pipeline that converts raw extractor output into a cleaner, smaller, more semantically rich `.gui` file. Once a standalone optimizer ([RFC-0009](../rfcs/0009-optimizer-separate.md)), this now ships as part of the single implementation package, `@dotgui/kit`.

The cleanup pass is also deterministic, non-AI, and rule-based. It does not invent meaning. Every transformation either provably preserves the visual render or is skipped and logged.

**The one rule above all: visual impact must be zero.**

#### Pass Order

Rules run in eight passes, each operating on the output of the previous:

| Pass | Responsibility | Rules |
|---|---|---|
| 1 | Remove invisible and empty nodes | Remove nodes with `visible=false`, `opacity=0`, zero dimensions, or empty text content |
| 2 | Remove no-op effects | Drop effects below perceptibility thresholds (shadow opacity `< 0.05`, blur `< 0.5px`, border width `< 0.5px`) |
| 3 | Normalize values | Uniform color format, collapsed corner radius, rounded floating-point coordinates |
| 4 | Flatten structure | Remove single-child wrapper frames with no visual role; collapse parents and children with identical bounds |
| 5 | Infer layout | Detect vertical/horizontal stacks from child positions (±2px tolerance); detect grid patterns; extract padding |
| 6 | Deduplicate | Remove identical image/SVG assets, remap references to the canonical copy |
| 7 | Final reduction | Re-run flatten pass after layout normalization catches newly eligible nodes |
| 8 | Attach metadata | Add optimizer version, stats, and timing to the output document |

#### Skip Behavior

When a rule cannot be safely applied — ambiguous z-order, uncertain bounds, a protected node — it skips the node, logs the reason, and moves on. The optimizer always produces a valid output file. A skipped rule never causes a failure.

#### Guard Rules

Certain rules are permanent constraints enforced across all passes:

- **Preserve masks** — Never flatten or remove nodes responsible for clipping or masking
- **Preserve z-order** — No transformation may alter visual stacking order
- **Preserve responsive metadata** — Constraints, auto-layout settings, and breakpoints are never stripped
- **Preserve component instances** — Component instance references, IDs, and variant properties are never altered

#### Rule Files

Each rule lives in its own TypeScript file under `gui-optimizer/src/rules/`. The `rules/index.ts` exports two arrays:

- `ALL_RULES` — every rule including guards, for documentation and tooling
- `PIPELINE` — the active execution order, guards excluded

Adding, removing, or reordering rules is a one-line change in `index.ts`.

### @dotgui/render

The renderer: `.gui` drawn by Rust ([dotgui/render](https://github.com/dotgui/render)), compiled to WebAssembly for Node and the browser. Every tool (the CLI, `@dotgui/embed`, agent previews) draws with it, so a file looks the same everywhere. It reads packages and bare `.guix` alike, every document in a package, and refuses a version newer than it reads.

```js
// Node / Bun: rasterize
import { screenshot } from '@dotgui/render/node'
const { image } = await screenshot(guiBytes, { format: 'webp', scale: 2 })
```

```html
<!-- Browser: draw live -->
<script type="module">import '@dotgui/render/canvas'</script>
<gui-canvas src="checkout.gui"></gui-canvas>
```

`<gui-canvas>` draws in a shared worker and lays a transparent layer of the document's text, image `alt`s and `role=`s over the canvas, so screen readers, find-in-page and search engines read what it shows. Modes switch with `el.mode = { theme: 'dark' }`.

---

## Design Decisions

### Why XML, not JSON?

XML has one property JSON does not: **the tag name carries semantic meaning separate from the data**. `<stack direction="horizontal">` reads as a horizontal stack. The equivalent JSON — `{ "type": "stack", "direction": "horizontal" }` — reads as a database record. The `"type"` key is a workaround for something XML gets for free.

XML also has a natural hierarchy that matches UI trees. Nesting communicates containment. Attributes communicate properties. Children communicate children. This is the same instinct behind SVG, JSX, and HTML — tag-based syntax is how UI structure is naturally described.

For AI consumption specifically, this matters even more. Models are trained on enormous amounts of tag-based markup. Asking an LLM to write a `.gui` layout is like asking it to write JSX — it already knows the pattern cold.

Attribute values follow two conventions: **literals** (`color="#1C1C1E"`, `gap="16"`) and **functions** (`fill="linear-gradient(135deg, #FF6B6B, #4ECDC4)"`). Function syntax is borrowed directly from CSS — no new vocabulary to learn.

### Why not SVG?

SVG is a drawing format. It has no concept of layout, no auto-layout, no semantic text nodes, no design tokens, and no structured component hierarchy. It cannot distinguish between a button and a decorative rectangle. An AI reading SVG sees shapes. An AI reading `.gui` sees structure.

### Why not keep Figma's own data model?

Figma's API returns raw authoring state — a 1:1 snapshot of every property in the editor, including defaults, overrides, legacy values, and implementation details of Figma's rendering engine. It's designed for Figma plugins to read, not for downstream tools to consume.

`.gui` is an export format. It carries what matters for rendering and reasoning, stripped of authoring noise, using names that mean what they say.

### Why is the optimizer separate from the extractor?

The extractor runs inside the Figma plugin sandbox, which has strict browser constraints and no filesystem access. It has one job: faithfully capture the design as structured text, as fast as possible.

The optimizer runs after extraction, in any environment, on any input — whether it came from the Figma plugin, a hand-written `.gui` file, or a code generator. The separation makes both tools simpler and makes the pipeline tool-agnostic. Any extractor can produce `raw.gui`. The optimizer does not care where it came from.

### Why no AI in the pipeline?

Consistency. A deterministic pipeline always produces the same output for the same input. It can be tested, diffed, and trusted. An AI step introduces variability — the output might change between runs, between model versions, or with different prompts.

The optimizer's job is structural cleanup, not interpretation. Interpretation is the AI agent's job, downstream.

---

## Versions

The format grows one chapter per minor version and one accepted RFC per point release; the full ladder and every decision, including the rejected ones, live in [rfcs/README.md](../rfcs/README.md).

| Version | Chapter | Status |
|---|---|---|
| 0.1 | Initial format design | shipped |
| 0.2 | Layout API overhaul | shipped |
| 0.3 | Vocabulary, visual fidelity, grid, components, package model | shipped (0.3.11) |
| 0.4 | Libraries: folders, split libraries, linking, board placement | shipped (0.4.5) |
| 0.5 | Describe, don't run: motion and connections | next |
| 1.0 | First stable release | when the format is solid |

1.0 is a bar, not a date: the format stays pre-1.0 until it describes what designers need and its conformance fixtures are solid.
