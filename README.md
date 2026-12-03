# dotgui core

The canonical specification and type definitions for the `.gui` format.

---

## What is `.gui`?

`.gui` is a file format for user interfaces — think of it the way you think of `.jpg` or `.png` for images, or `.svg` for vector graphics. Except instead of pixels or paths, it describes *UI*.

Like `.svg`, a `.gui` file is human-readable XML you can open in any text editor. Like `.svg`, it is portable — it doesn't belong to any one tool. Unlike `.svg`, it is built specifically for UI: layouts, components, tokens, screens. Not shapes.

A `.gui` file is a **package** (a zip), not a bare XML file. This is a deliberate decision: real UIs have assets — images, fonts, icons. Encoding those as base64 inside the XML would be a token-killer for AI pipelines and a readability nightmare for humans. The package format keeps assets separate and the markup clean.

---

## The problem it solves

HTML is great for prototyping UI. The tooling is everywhere, the rendering is instant, and every AI model can write it. But HTML carries enormous friction at the *source* level: you need a package manager, a bundler, a dev server, an understanding of the DOM, a reason to have Node installed. The pressure is on whoever is creating the source.

Design tools like Figma flip this. Authoring is smooth — drag, style, done. But the output is **vendor-locked**. Your designs live inside Figma. You can export images or a static link, but the source of truth is proprietary. When you want to ideate with an AI, move to a different tool, or open it in a renderer, you are translating through lossy formats every time. The patterns and decisions embedded in your designs don't travel — they stay in the platform as pixels.

`.gui` moves the friction to the **render** side, not the source side.

- Anyone can create a `.gui` file with a text editor and zip utility. No install required.
- Any renderer — a browser, a design tool, a code generator — can consume it.
- AI models can read and write it natively, without extra scaffolding.

---

## Inspiration

`.svg` proved that a text-based, open, portable format can become the universal interchange for an entire visual medium. That is the model.

But SVG was designed for graphics, not interfaces. It has no concept of layout, tokens, components, or screens. Building a UI in SVG means fighting the format.

We wanted something that felt more like writing HTML — semantic, composable, readable — but without the div soup, the implicit inheritance, and the browser-specific rendering quirks. Platform-agnostic. Not "a web technology". A format any renderer can implement.

---

## Why now

The ways of working are changing.

Software development has become increasingly open: open-source tools, open models, open pipelines. Design has not kept up. Designers are largely locked into one or two commercial platforms, and the artefacts they produce are not portable in any meaningful sense.

There is another asymmetry worth naming. The web has an enormous body of text-based knowledge — documentation, tutorials, Stack Overflow, open-source code. AI models get better at web development almost automatically because the knowledge is already in a format they can consume.

Design is not like this. Design knowledge lives in images: screenshots on Dribbble, PDFs with annotated mockups, Figma community files, platform guidelines illustrated with pixels. When a new visual trend emerges, or Apple ships a new design language, the patterns exist — but they exist as images, locked inside closed platforms or buried in documentation that is hard to parse programmatically.

`.gui` changes this. A new design pattern is a `.gui` snippet. A new component style is a `.gui` file. iOS 26 shipping a new interaction model means someone can write it down as structured text — and every model, every tool, every developer gets access to it immediately. No image training required. No vision model needed. Text is the design knowledge here.

This is the same reason HTML documentation made web development so learnable. The format being text meant the patterns were inherently shareable. We want that for UI design.

At the same time, AI-assisted design is becoming real. Models can generate UI from a prompt, iterate on a layout, reason about component hierarchies. But they need a format they can work with — one that is text-based, structured, and round-trippable.

`.gui` is the interchange format that makes this loop possible:

- Ideate in any tool (a coding assistant, a chat interface, a design plugin)
- Iterate using the latest models
- Return to your favourite design tool to refine
- Come back to the AI, push to a renderer, open in another tool — the file stays yours

The goal is not to pick a winner. The goal is to make the medium portable.

---

## What we are not trying to be

We are not building another Figma. We are not building another design tool. We are not trying to replace the tools people love.

We are building the format that lets those tools talk to each other — and to AI — without losing fidelity. An enhancement layer, not a replacement.

---

## The ecosystem

| Tool | Repo | What it does |
|---|---|---|
| **dotgui-core** | this folder | Format spec, principles, RFCs, roles — the authority |
| **@dotgui/kit** | `kit/` | The single implementation: parser, **validator**, types, renderer, scorer, linter, autofix, rasterizer, packager (and cleanup) |
| **@dotgui/cli** | `cli/` | The `gui` command-line tool — read, write, lint, render, package |
| **@dotgui/embed** | `embed/` | CDN embed library for rendering `.gui` in any webpage |
| **dotgui-figma** | `dotgui/figma` | Figma plugin — exports screens as `.gui` |
| **dotgui-landing** | `dotgui/web` | Website |

Everything that reads or writes `.gui` — parsing, validation, rendering, scoring, linting, cleanup — now lives in **one package, `@dotgui/kit`**. Earlier designs split these into separate tools (a standalone renderer, a separate optimizer); those were consolidated so there is a single implementation the spec is checked against. See [RFC-0009](rfcs/0009-optimizer-separate.md) for the original separation and why it was later folded in.

The goal is to grow the *edges* — more entry points, more design software integrations, more AI-native tooling — around that one core. A small, well-specified format with many readers and many writers.

---

## What's in this repo

| Path | Purpose |
|---|---|
| [`PRINCIPLES.md`](PRINCIPLES.md) | The constitution — durable design tenets every RFC must satisfy |
| [`GOVERNANCE.md`](GOVERNANCE.md) | How an accepted RFC becomes the spec and propagates to the docs, kit, and website |
| [`spec/DOTGUI.md`](spec/DOTGUI.md) | Full format specification — every tag, attribute, and rule (prose, hand-authored) |
| [`spec/REFERENCE.md`](spec/REFERENCE.md) | Generated element/attribute reference — always in sync with the types (`bun run gen:docs`) |
| [`rfcs/`](rfcs/) | Every design decision, debated and recorded |
| [`roles/`](roles/) | The `role=` controlled vocabulary — one file per recognized UI role |
| [`spec/QUALITY.md`](spec/QUALITY.md) | The CCAC quality model — the authority the scorer implements |
| [`examples/`](examples/) | Reference `.gui` files that conform to the spec |

The **types and validator** are not here — they are the implementation, and live in
[`@dotgui/kit`](../kit/src/schema/) (`kit/src/schema/types.ts`, `kit/src/schema/validate.ts`),
the single package that also owns the parser, renderer, and scorer. This folder is the
**spec/authority**; the kit is the **implementation**, so the two cannot drift.

---

## How RFCs work

Every non-trivial decision about the format lives in [`rfcs/`](rfcs/) as a numbered document. RFCs cover the rationale, the alternatives considered, and the final decision. If you want to know *why* the format works the way it does — why it is XML and not JSON, why the package format, why layout works the way it does — the RFCs are where to look.

The spec in [`spec/DOTGUI.md`](spec/DOTGUI.md) is the normative reference. RFCs are the reasoning behind it. And [`PRINCIPLES.md`](PRINCIPLES.md) is the constitution every RFC is judged against — a proposal cannot contradict a principle without explicitly amending it.

---

## Quick look

```xml
<gui version="0.4.4" name="Profile">
  <tokens>
    <color name="primary" value="#007AFF" />
    <number name="radius-card" value="12" />
  </tokens>
  <col fill="#F2F2F7" gap="16" p="24">
    <row gap="12" fill="#FFFFFF" radius="$radius-card" p="16">
      <img src="assets/avatar.webp" w="48" h="48" radius="24" fit="cover" />
      <col gap="4">
        <text value="Jane Smith" font-family="Inter" font-size="17" font-weight="600" fill="#1C1C1E" />
        <text value="@janesmith" font-family="Inter" font-size="14" font-weight="400" fill="#6E6E73" />
      </col>
    </row>
  </col>
</gui>
```

---

## Format version

Every `.gui` file declares which version of the spec it targets:

```xml
<gui version="0.4.5" name="Checkout">
  ...
</gui>
```

`version="0.4.5"` is the current version. A file declares the full point version, because each point release is one RFC (see the [RFC index](rfcs/README.md#format-versions)). Minor versions keep incrementing pre-1.0 as breaking changes land — v1.0 is a bar (the format is solid and stops moving), not a fixed next step.

| Version | Status | Notes |
|---|---|---|
| `0.1` | Stable | Initial format design. XML over JSON, package format, token system, layout sugar tags, component/instance system. |
| `0.2` | Stable | Layout API overhaul: unified sizing, 9-point align, gap/padding model, absolute children. Also lands the `role=` semantic vocabulary and the CCAC quality-scoring model. |
| `0.3` | Stable (`0.3.11`) | Vocabulary and primitives, complete visual-export fidelity, grid system, component prop types, provenance — and the package model ([RFC-0042](rfcs/0042-multi-document-packages.md) multi-document packages, [RFC-0043](rfcs/0043-standalone-guix.md) standalone `.guix`, [RFC-0044](rfcs/0044-slots.md) slots). |
| `0.4` | Current (`0.4.5`) | Libraries: folder-form packages ([RFC-0054](rfcs/0054-folder-form-packages.md)), the library directory ([RFC-0055](rfcs/0055-library-directory.md)), describing library items ([RFC-0057](rfcs/0057-describing-library-items.md)), linked libraries ([RFC-0056](rfcs/0056-linked-libraries.md)), board placement ([RFC-0058](rfcs/0058-board-placement.md)). |
| `0.5` | Next | Describe, don't run: motion, connections, screen and scroll ([RFC-0045](rfcs/0045-describe-dont-run.md), [RFC-0048](rfcs/0048-motion.md), [RFC-0049](rfcs/0049-connections.md), [RFC-0050](rfcs/0050-screen-and-scroll.md)). |
| `0.n` | As needed | Pre-1.0 breaking changes are free. Versions keep incrementing until the format is proven solid. |
| `1.0` | Planned | First public stable release. Full design-tool layer coverage. Semver applies from this point. |
| `2.0` | Future | Runtime interactions — running them, not just describing them (see [RFC-0045](rfcs/0045-describe-dont-run.md)). |

---

## Using the validator

The validator ships in [`@dotgui/kit`](../kit), not this folder:

```typescript
import { validate } from '@dotgui/kit/validate'

const result = validate(guiString)

if (!result.valid) {
  console.error(result.errors)
}
```

---

## Releasing

Release a spec version when it ships (its RFCs are merged on `main` and marked shipped in [rfcs/README.md](rfcs/README.md)). Tag that version and push the tag:

```sh
git tag -a vX.Y.Z -m "One-sentence summary of what changed.

Details…" && git push origin vX.Y.Z
```

The tag push runs [`.github/workflows/release.yml`](.github/workflows/release.yml),
which creates a GitHub Release titled `.gui format X.Y.Z` with the tag message as its notes
(`Co-Authored-By:` lines dropped; a lightweight tag uses the commit message).
Keep the first paragraph to one plain-English sentence: the dotgui.org release
banner shows the Release title plus that sentence. Tags containing `-`
(`v1.0.0-beta.1`) become prereleases, and a tag that already has a Release is
left alone.

---

## License

The `.gui` format is open and free to implement, forever. This repository is
licensed in two parts, because code and prose want different licenses:

| What | License | Covers |
|---|---|---|
| **Code** | [MIT](LICENSE) | `schema/`, `scripts/`, and any source in this repo. The same permissive license applies to `@dotgui/kit`, `@dotgui/cli`, and `@dotgui/embed`. |
| **Specification & docs** | [CC BY 4.0](LICENSE-DOCS) | `PRINCIPLES.md`, `GOVERNANCE.md`, `spec/`, `rfcs/`, `roles/`, `examples/` |

In plain terms:

- **Anyone can build a `.gui` reader or writer** — open source or commercial —
  with no royalties, no permission, and no strings beyond keeping the copyright
  notice (MIT) and crediting dotgui when reusing the spec text (CC BY 4.0).
- **The format is unencumbered.** There is no patent toll and no field-of-use
  restriction on implementing it. It belongs to no tool.
- These licenses cover this repository and the core open-source toolchain
  only. Products and services built *on top* of `.gui` (hosted services,
  design libraries, and other offerings in the wider dotgui ecosystem) are
  separate works under their own terms — the open license here does not
  obligate them to be open.

This mirrors how open standards work: the format stays a free, permanent
public good (like SVG, PNG, or HTML), while tooling and services around it are
free to choose their own model.
