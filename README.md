<img width="128" height="128" alt="decant_icon" src="https://github.com/user-attachments/assets/414f16ed-3076-444f-bff2-ebdaa19592b4" />

# Decant

**Convert files to Markdown before they upload.**

Decant converts documents to Markdown directly within the LLM UI but on your local machine, without interrupting your workflow or risking privacy concerns by using online conversion.  

At its core is a surface-agnostic pipeline — `intercept → route → transform → substitute`.
The first surface implemented is a browser extension that catches an upload in a
supported file format as you attach it to an LLM chat and swaps in the Markdown
version in place —
built from one source for **Chromium** (Chrome, Brave, Edge) and **Firefox**.
Further surfaces (a command-line converter, a Claude Desktop MCP server, native
desktop, mobile) are mapped in [`docs/SURFACES.md`](./docs/SURFACES.md).

The name is a metaphor: pour the document into a lighter, cleaner vessel and
leave the heavy sediment behind. For LLMs, that sediment is the **image layer** —
many chat backends render every page of a PDF as an image and bill you for it
alongside the text. Handing the model Markdown instead drops that cost. The model spends tokens on your content,
not on re-reading pictures of pages.

> **Status: working, M3 complete, M5a (page capture) shipped.** The browser
> extension converts PDF, Word, Excel, PowerPoint, and HTML to Markdown on
> `claude.ai` and ChatGPT — through the file picker, drag-and-drop, and paste —
> and on Gemini through the file picker — recovering native chart data and
> passing scanned or image-only documents through untouched so it never
> silently degrades them. It also captures **the page you're reading**: one
> click (or `Alt+Shift+C`) converts the live page to Markdown and delivers it
> into the chat you last used, reading that one tab under `activeTab` and
> nothing else. The optional
> **local companion service** adds the higher-fidelity tier: scans escalate to
> OCR, and ambiguous documents can convert without dropping their visuals.
> It builds for both **Chromium** (Chrome, Brave, Edge) and **Firefox** from a
> single codebase, and is **live on the
> [Chrome Web Store](https://chromewebstore.google.com/detail/decant/dnfnlmgofhdjdfodgjdagknbgdaehped)**.
> A Firefox build is packaged and awaiting submission to addons.mozilla.org; the
additional surfaces below are still planned. The
> [Project docs](#project-docs) cover the design; the [Roadmap](#roadmap) tracks
> status.

---

## Why

Uploading a raw PDF to an LLM is often the most expensive way to share it. A
document whose actual text is modest can balloon in token cost once each page is
rendered as an image. Converting to Markdown up front:

- **Cuts token cost** — biggest wins on text-heavy PDFs.
- **Keeps structure** — headings, lists, and tables survive better as Markdown
  than as a flattened page image.
- **Stays on your machine** — conversion is local by default; your documents
  don't go to a third party.

The catch Decant respects: the image layer isn't pure waste. It's what lets a
model read charts, scans, and complex tables. So Decant **never converts
blindly** — visually-heavy documents can pass through untouched, and you stay in
control of what gets transformed.

---

## Benchmarks

Six real PDFs from the [decantCC](https://github.com/jtrachtenberg/decantCC)
evaluation corpus, converted by Decant's in-browser pipeline (the same code the
extension runs). File sizes are measured. Token figures use the same
conservative model as the extension's savings badge: text at ~4 characters per
token, plus **500 tokens per page** for the image layer chat backends render
alongside a raw PDF — the low end of the observed 400–700/page range. Actual
billing varies by model and backend, so treat the token columns as estimates;
the size columns are exact.

| Document | Pages | PDF → Markdown | Est. tokens as PDF | As Markdown | Saved |
|---|---:|---:|---:|---:|---:|
| CERN annual report (charts on most pages) | 56 | 15.6 MB → 140 KB | ~64k | ~36k | ~44% |
| Guide to reading financial statements (clean prose) | 47 | 265 KB → 106 KB | ~51k | ~27k | ~46% |
| Housing tax-credit FAQ (prose, a few figures) | 42 | 839 KB → 62 KB | ~37k | ~16k | ~57% |
| Municipal program report (dense multi-column) | 98 | 4.5 MB → 172 KB | ~93k | ~44k | ~53% |
| Asset-manager climate report (photo-heavy) | 29 | 14.9 MB → 95 KB | ~39k | ~24k | ~37% |
| Corporate sustainability data supplement (dense tables) | 36 | 15.0 MB → 152 KB | ~57k | ~39k | ~32% |

What the numbers say:

- **Estimated token cost drops ~32–57%**, with the biggest wins where prose
  dominates and the smallest where figures carry more of the meaning — exactly
  the trade-off Decant is built around.
- **Size on disk drops 60–99%.** The three print-production PDFs (~15 MB each)
  convert to under 160 KB of Markdown — the upload stops being a large-file
  problem entirely.
- **Conversion is fast**: every document above converted in under ~3 seconds
  (0.2 s for the smallest, 3.1 s for the 627-image data supplement) — no
  noticeable pause between attaching a file and the swap.
- **All six carry real figures**, so Decant classified every one *ambiguous*
  and would prompt instead of converting silently. Choosing **Convert + attach
  figures** keeps the charts as a cropped mini-PDF and honestly nets each
  attached page back out of the claimed savings.

Whether the *meaning* survives conversion is the question being answered by the
[decantCC](https://github.com/jtrachtenberg/decantCC) project, which scores
conversions by asking an LLM questions whose gold answers come from the source
document.

To benchmark your own documents:

```bash
node scripts/bench-pdf.mjs "<file.pdf>"
```

---

## How it works

Under the hood, Decant is a small, general pipeline:

```
intercept  →  route by file type  →  transform  →  substitute back into the upload
```

Conversion is split along the line that actually matters — **parsing vs.
recognition**:

- **Parsing** (fast, in-browser, zero install): reading data that's already
  structured. Digital PDFs carry a real text layer; Office files (DOCX/XLSX) are
  just zipped XML. This is handled in the browser with mature JS libraries.
- **Recognition** (optional local companion): turning pixels into structure —
  OCR on scanned pages, neural table extraction, figure description. This needs
  real models, so it runs in an optional local helper process you can install
  if and when you want that quality tier.

For most everyday uploads — clean PDFs, Word docs, spreadsheets — the in-browser
path is the right tool, and nothing extra needs to run.

---

## Configuration

Two independent layers, both **default-off**:

### Activation — where Decant runs
Decant does nothing on any page unless its host is explicitly whitelisted. It
ships with [claude.ai](https://claude.ai), [chatgpt.com](https://chatgpt.com),
[gemini.google.com](https://gemini.google.com), and
[www.perplexity.ai](https://www.perplexity.ai) enabled (with other common LLM
hosts pre-listed but off).
claude.ai, ChatGPT, and Perplexity get the full treatment — picker,
drag-and-drop, and paste all substitute the converted file. Gemini converts
through the file picker only; its uploader rejects synthetic drops, so on
Gemini drag-and-drop/paste intentionally send the original file unconverted
rather than lose it (a brief on-screen notice says so).
[copilot.microsoft.com](https://copilot.microsoft.com) isn't pre-listed, but
gets the full treatment too once you add it yourself in options.
[www.kimi.com](https://www.kimi.com) converts through its file picker — the
paperclip picks via a detached file input that never touches the DOM,
invisible to normal event interception, so Decant hooks input creation itself
with a small page-world shim and relays the pick to the converter
([ADR 0019](./docs/adr/0019-main-world-detached-picker-bridge.md)). Like
Gemini, kimi's drag-and-drop/paste intentionally send the original file
unconverted: with no file input in the page there's nothing to substitute
through, so Decant steps aside rather than lose the upload, with the same
brief notice ([ADR 0020](./docs/adr/0020-no-input-drop-stand-aside.md)).
Manage the list from the **options page**. Enabling a host asks Chrome for
permission to run there and registers the content script dynamically, so the
install prompt stays minimal and nothing injects into sites you haven't opted in.
Disabling or removing a host releases its permission. If Chrome's grant for an
enabled site disappears out-of-band (revoked via Chrome's own site-access
settings), the site's row shows a **needs access — grant** button that restores
it in one click.

### Routing — what happens to each file type
Rules keyed by MIME type / extension decide each file's fate:

- `inbrowser` — convert with the built-in JS engines
- `companion` — send to the local helper for high-fidelity / OCR
- `http` — send to any endpoint you configure and substitute the result
- `passthrough` — leave the file untouched (the default for anything unmatched)

Defaults route PDFs and Word docs to Markdown; everything else passes through
until you say otherwise. Because routing is generic, you can point any file type
at any endpoint — e.g. route images to a local OCR service and have the extracted
text dropped into the upload.

> **Privacy note:** routing to a non-`localhost` endpoint means a document leaves
> your machine. Decant warns you before that happens; it's always an opt-in.

---

## Install

Decant is on the
**[Chrome Web Store](https://chromewebstore.google.com/detail/decant/dnfnlmgofhdjdfodgjdagknbgdaehped)** —
one click installs it in Chrome (and other Chromium browsers that support the
store, like Brave and Edge). A Firefox listing is awaiting submission to
addons.mozilla.org (`docs/store/firefox-amo.txt` holds the submission notes);
until then Firefox uses the from-source route below. The Firefox build needs
**Firefox 140+** (142+ on Android).

### From source (development)

To run a local build instead:

```bash
git clone https://github.com/jtrachtenberg/decant.git
cd decant
npm install
npm run build            # Chromium (Chrome/Brave/Edge) → dist/
npm run build:firefox    # Firefox                       → dist-firefox/
npm run package          # build, then zip for store upload → release/
npm run package:firefox  # same, for the Firefox add-on            → release/
```

Both builds come from one source; the Firefox build is derived at build time
(event-page background, gecko id, AMO-shaped name and version floors, data
collection declaration) and a few Firefox-only content-script quirks are
handled at runtime.

**Chrome / Brave / Edge** (all load the `dist/` build unmodified):

1. Go to `chrome://extensions` (`brave://extensions`, `edge://extensions`)
2. Enable **Developer mode** (top right)
3. Click **Load unpacked** and select the `dist/` folder

**Firefox** (temporary add-ons are cleared when Firefox restarts):

1. Go to `about:debugging` → **This Firefox**
2. Click **Load Temporary Add-on** and select `dist-firefox/manifest.json`

### Optional: the local companion (recognition tier)

For OCR and high-fidelity conversion of image-heavy documents:

```bash
cd companion
pip install -r requirements.txt
python server.py   # serves on http://127.0.0.1:8765 by default
```

Decant talks to it over `localhost` only. If it isn't running, routes that depend
on it fall back gracefully (in-browser conversion or passthrough). Allow the
`127.0.0.1` permission the options page asks for when you add the companion
rule — Decant only sends to endpoints you have granted, and the companion
refuses requests from web pages ([access control](./companion/README.md#access-control)).

---

## Roadmap

- **M0 — Hello, swap. ✅ Complete.** Interception proven: file picker,
  drag-and-drop, and paste uploads on `claude.ai` are intercepted and the file
  is substituted before the site sees it.
- **M1 — In-browser conversion. ✅ Complete.**
  - PDF → Markdown via pdf.js across picker, drag-and-drop, and paste, with
    heading/table structure and multi-column reflow in reading order.
  - Per-document classifier: **convert** (text) / **passthrough** (scans, no
    usable text) / **ambiguous** (text plus charts — prompts a per-file choice).
  - Manual overrides: the ambiguous prompt and a **passthrough hotkey**
    (`Alt+Shift+O`) that sends the next upload untouched.
- **M2 — Polish & config. ✅ Complete.**
  - Options page: default-deny activation whitelist (dynamic permissions),
    routing table, hotkey binding, JSON import/export, non-localhost warnings,
    and a **report-a-bug** link that opens a prefilled GitHub issue.
  - `http`/`companion` transport with per-rule fallbacks — a dead endpoint can
    never lose an upload; `npm run mock-endpoint` is the executable contract.
  - **DOCX / XLSX / PPTX / HTML engines** (mammoth, SheetJS, Turndown + native
    parsers); dropped visuals are marked in place (`[image omitted: label]`).
  - **Charts recovered as data** — cached OOXML series become Markdown tables
    instead of lost pictures
    ([ADR 0005](./docs/adr/0005-charts-recovered-as-data.md)).
  - Flattened-chart "label soup" caught by a column-convergence check;
    packaging pass, per-site adapters (claude.ai/ChatGPT full, Gemini
    picker-only), and the estimated **token-savings badge**.
- **M3 — Companion tier & the image layer. ✅ Complete.**
  - Local **companion service** (`companion/`): Flask, MarkItDown default,
    **Docling** opt-in for OCR/quality, `echo` for contract tests.
  - **Forward escalation** (`onEmpty`): scans the browser can't read escalate
    to companion OCR; native PDFs stay fast and local. Plus a **"Convert with
    companion"** choice on the ambiguous prompt. Both opt-in, always
    fall back without losing the upload.
  - **Extract-and-reference**: a **"Convert + attach figures"** choice —
    PPTX/DOCX images attach as sibling files (contact sheet on overflow);
    PDF chart pages ship as a **cropped, page-stamped mini-PDF** the model can
    cross-reference by the document's own printed page numbers, with savings
    netted honestly
    ([ADR 0006](./docs/adr/0006-extract-and-reference-figures.md)). Pages
    whose figure is a single embedded photo/diagram get the **raster XObject
    decoded at native resolution** instead of a page-render crop (gated
    conservatively — ambiguity always falls back to the crop). Handles
    JPEG2000/JBIG2 images and pure vector charts, and keeps the most
    figure-valuable pages when a document exceeds the attachment cap.
  - A **"set as default"** choice on the ambiguous prompt + matching options
    setting (`ask` by default — automation is opt-in). Even a single-page PDF
    prompts when its image is a **real figure** (size/pixel significance, not
    page count — [ADR 0008](./docs/adr/0008-figure-significance-ambiguity.md));
    lone logos still convert quietly.
  - **Corrupt chart tables gated**: a table cell holding control characters
    (a font with no text mapping — provably garbage) makes the whole table
    emit as `[chart table omitted — unreliable extraction; see attached
    figure, document page N]` instead of plausible-looking wrong data, and
    floating legend/axis text boxes beside a chart's grid are kept out of its
    rows instead of shredding into them.
  - **Decoration out, symbol charts in**
    ([ADR 0009](./docs/adr/0009-background-demotion-vector-symbol-charts.md)):
    full-bleed cover/divider art and images the page's text is printed over
    no longer count as figures, while charts that encode values as colored
    vector symbols (risk matrices, heatmap grids — invisible to both the
    raster and convergence signals) are detected from their multi-hue fill
    pattern, attached as flattened chart pages **cropped to the chart's own
    band** (whole page whenever the band isn't confident), and flagged in
    the Markdown so the model knows the rows are missing their values.
  - **Designed/interactive PDFs read clean** (testing-period hardening):
    full-bleed background art that design tools slice into abutting raster
    tiles is reassembled and judged as one component, so decorated text pages
    stop attaching as figures and crops frame the real photo/infographic
    ([ADR 0010](./docs/adr/0010-tiled-art-reassembly.md)); nav rails and
    running headers repeated at the same position across pages are stripped
    as furniture before reconstruction, ending the column interleave they
    caused ([ADR 0011](./docs/adr/0011-repeated-text-furniture.md)); and
    column detection generalizes past a single gutter — 3–4-column pages
    reflow stream-by-stream via recursive splits that must each earn
    acceptance (convergence, interleave, and glue evidence; symbol rails like
    R/S commitment letters stay row-paired with their entries), with aligned
    prose columns no longer formalized into fake pipe tables
    ([ADR 0012](./docs/adr/0012-n-column-guarded-recursion.md)); and line
    reconstruction assembles cells in x order with word spacing, span
    regions, and headings judged at each glyph run's own size - fixing
    spliced subscripts (tCO2e, Nb3Sn), display headings interleaved into
    side legends, symbol letters emitting as fake headings, and hanging
    panel headers gluing two streams into one line
    ([ADR 0013](./docs/adr/0013-display-band-reconstruction.md)); and
    letter-chip tag rails (G/RM/S/MT pillar tags beside disclosure items)
    bind to their items as one table row per item, validated end-to-end by
    an LLM Q&A that previously failed on the converted output
    ([ADR 0014](./docs/adr/0014-tag-rail-row-binding.md)); and decoration
    stops attaching as figures — images reused across pages (background-art
    sets, gradient strips) demote via a document-level census extending the
    decode gate's repetition rule to classification, panel textures the
    page's text is printed over demote by text density,
    transparency-flattener debris demotes by paint overlap, the Tier 2
    convergence flag attaches only with visual evidence, and vector-chart
    bands crop to their own panel on landscape slide layouts — cutting one
    corpus doc's attachments 18 → 10, exactly its real photos/charts, with
    crops framing the figure instead of the page
    ([ADR 0015](./docs/adr/0015-repeated-image-and-text-density-demotion.md));
    and icon-key pages decode to text — a page whose repeated textless icons
    (status badges, legend symbols) are defined in its own KEY legend gets
    each icon's label written into its row as a table cell, recovering the
    one column no text layer carries (24/24 status values correct on the
    calibration doc) and releasing the page from the charts-PDF attachment
    when the accounting closes exactly
    ([ADR 0017](./docs/adr/0017-icon-key-symbol-references.md)); and
    side-by-side panel tables emit separately, each headed by its own
    rebound panel heading (PHASE 1/2/3), fixing a measured LLM
    phase-attribution miss
    ([ADR 0018](./docs/adr/0018-panel-heading-rebinding.md)).
  - **Unreadable fonts stop passing as text**
    ([ADR 0024](./docs/adr/0024-undecodable-text-layer.md)): some maps and
    data tables are drawn *as font glyphs*, from a font carrying no character
    map — so they paint no raster and no colored fills, and their "text"
    extracts as page after page of replacement characters that every gate read
    as healthy prose. Decant now measures how much of a page decoded, drops
    the unreadable runs (keeping the captions and labels they were burying),
    and treats the failure as figure evidence on its own — no corroborating
    image needed, because undecodable glyphs prove something is being painted
    that can't be read. Pages with nothing readable left attach regardless of
    the cap, like scans. On the calibration document that is 43,159
    replacement characters gone from the Markdown and the whole figures
    section reaching the charts PDF (35 → 66 pages), with the other six corpus
    docs byte-identical.
  - **CJK headings keep their words together.** Word spacing was inferred from
    geometry on both sides of the text layer — pdf.js's own space-in-flow
    heuristic and Decant's gap threshold — which assumes a space-delimited
    script. Japanese, Chinese, Korean and Thai are not, and their display type
    is set on a wide enough advance that headings arrived split character by
    character ("第 一 章 概 要"), losing their heading markers with it. A gap
    flanked by two non-space-delimited characters no longer makes a word break,
    while a mixed boundary (Japanese prose with inline English) still does.
  - **Right-to-left documents read in the right order.** pdf.js hands back one
    item per glyph in left-to-right *visual* order, so Arabic and Hebrew pages
    used to extract backwards — words reversed, table columns flipped, and
    Arabic spelled in presentation-form code points no reader or search box
    would match. Decant now detects a line's script direction and reconstructs
    it in reading order, keeps embedded English terms and numbers unreversed,
    puts bidi-mirrored punctuation back where it belongs (`12%+` → `+12%`), and
    normalizes presentation forms to their base letters. The same
    normalization fixes CJK pages whose fonts map ideographs to lookalike
    Kangxi radicals. Latin documents are byte-identical.
  - **A full-width paragraph no longer hides the columns beneath it.** When two
    columns sit on independent baselines — no printed line holds both — the
    gutter is recovered from the two left-edge bands, confirmed by a clear
    whitespace corridor between them. A full-width intro paragraph above the
    columns was being measured as left-column content (its lines run margin to
    margin, and their midpoint falls left of the gutter on a page with the
    usual wider left margin), which put the "left column's right edge" past the
    right column's start and collapsed the corridor to a negative width. The
    page then failed detection and read straight across, alternating the two
    streams line by line. Full-width rows are now identified by whether they
    *cross* the gutter rather than by where their midpoint lands. Two of seven
    corpus documents gained correctly ordered pages; the rest are
    byte-identical.
  - **A label outdented past the gutter keeps its own value**
    ([ADR 0025](./docs/adr/0025-straddling-runs-are-not-furniture.md)). Crossing
    the gutter used to be enough, on its own, to treat a run as a full-width
    heading. On a well-completion figure that promoted one specification label
    to its own region and left the value on its dot-leader line behind in the
    column, so a steel-cover dimension read as belonging to an unrelated
    drawing callout — cleanly, with nothing to signal the error. A crossing run
    must now also *look* full-width: alone on its baseline (a banner or a column
    header), starting at the measure's left edge, or covering most of it. And it
    is only pulled back into a column when its row really holds two streams —
    when something shares the baseline on the far side of the gutter. Across
    seven documents no page became newly low-confidence, one became clean, and a
    financial primer gained a second repaired page whose prose had been glued to
    a facing table column.
  - **Type set as artwork is no longer read as body text**
    ([ADR 0026](./docs/adr/0026-prop-text-layers.md)). An explainer spread about
    financial statements draws three miniature statements at **1.6pt** — visual
    structure for the 9pt commentary around them, and 7,163 of the page's 9,431
    characters. Because body height is a character-weighted vote, those props
    *became* the body: every readable line then measured 4.5× "body" and the page
    emitted 32 headings, its own prose among them. The props also glued onto the
    commentary mid-sentence and shipped the miniature figures as pipe tables —
    asserting a balance sheet the document never stated. Type this small is now
    recognised as artwork: barred from setting body height, and dropped from the
    transcription with a marker in its place. The test is deliberately stricter
    for dropping than for measuring, because a WHO statistics report sets **4pt
    chart labels that are the data** — 1,500 characters of leading-cause names
    per page — and deleting those would be far worse than the artwork this
    catches. Six of seven corpus documents, the WHO report included, are
    byte-identical.
  - **A ruled line drawn as text no longer costs a table.** A heading rule is
    sometimes painted not as a stroke but as a long run of one glyph from a
    symbol font with no character map — the financial primer underscores its
    "Preferred Stock Versus Common Stock" comparison with **45 and 37
    repetitions of U+0002**. That cost the page its table twice over: the run
    sits between the heading row and the first data row, so row grouping
    bridged the two and swallowed *Voting Rights / Does not vote / May vote*
    into the header; then its control characters condemned the whole table as
    corrupt, replacing seven clean rows with the omitted-table note — which in
    turn routed a 47-page, entirely textual document into the ambiguous prompt
    and attached page 17 as a "chart page". Such runs are now recognised as
    rules and dropped. The test is narrow on purpose: **C0 controls only**
    (undecodable U+FFFD runs already have an owner in the garbled-text signal,
    and claiming them here would silently withdraw its marker), and only when
    the run is the item's *entire* content — a corrupted value has readable
    characters among its junk, so the corruption signal stays intact. An
    aspect-ratio clause was measured out rather than assumed: ordinary text
    runs down to 0.165 advance-per-character over height, below the 0.33 of the
    rule itself, so the populations overlap. Length carries the separation and
    sits in an empty valley — no homogeneous control run anywhere in the corpus
    is shorter than 12 characters. The document now converts; five of six
    corpus documents are byte-identical.
  - **A table's rows no longer have to fill every column**
    ([ADR 0027](./docs/adr/0027-ragged-grid-binding.md)). Grid detection asked
    for consecutive rows all beginning content at the same x positions, and
    every part of that was too strong. A sustainability report's emissions table
    states `% Change` on its total rows only — sparse by design — so no three
    consecutive rows ever shared a band set and no table formed at all: the
    labels were stranded above as a flat list and each short row's figures
    packed **left**, filing sixteen of twenty-three rows' years one column over.
    Meanwhile a column of figures is set flush *right*, so its starts range over
    17pt down one 10pt column, and its heading is set flush left 20pt out again
    — one row's starts describe the columns only as that row sets them. Bands
    are now intervals re-derived from the whole run, a row belongs when it fills
    a majority of them, and a run steps over the rows that don't when they are
    plainly not rows of the table. A cell that took two lines to set merges into
    one; two figures stacked never do. The anti-prose guard is rebuilt on the
    evidence absorbing those rows leaves intact — **vertical extent**: a table's
    column is exactly as tall as the table, where a page column keeps setting
    lines past any run of baselines that happens to align inside it. The
    financial primer's comparison table gains its row-label column ("Callable |
    May be callable"), both its balance sheets and its income statement bind
    row-major, an asset manager's TCFD tables complete, and a partnership's
    cash-flow statement stops arriving as one mega-cell. A table also stops
    owning the text set *larger* than it: a grid drops the boxes that float
    beside it, which is right for a chart's axis labels — furniture, set at or
    below the size of what it annotates — and exactly backwards on a page
    teaching how to read an income statement, where the statement is 4pt
    artwork and the 9pt margin notes pointing at it are the subject. Such text
    is now read back as its own band, one margin at a time. One of six corpus
    documents is byte-identical; residuals are characterised in the ADR.
  - **A baseline band is not a printed row**
    ([ADR 0029](./docs/adr/0029-baseline-bands-and-printed-rows.md)).
    Row grouping admitted a run when it fell within half the row's *tallest*
    box, so the largest type on a line set how far that line reached down the
    page, and the line claimed whatever it reached first rather than whatever
    was closest. On a well-completion figure a 10pt drawing callout took the
    specification label 4.7pt below it, leaving that label's own dot leader and
    value — 0.7pt away — to start a row of their own. Runs now settle onto the
    nearest baseline in reach. The reason this sat open since ADR 0025 turns out
    not to be the financial tables it was blamed on: **correct rows destroy the
    evidence gutter detection runs on**. Where two columns are typeset on
    independent baselines, no printed line holds both streams, so no printed
    line shows the corridor between them — the old mis-grouped rows did, and
    gutter detection had been reading the right answer off the wrong unit. So
    the two notions are now separate: a *band* (everything printed at about this
    height) measures the page's vertical whitespace, and a *printed row* (a band
    settled onto nearest baselines) says which cells share a line. Grid binding,
    column blocks, the rail detector and column routing read rows; gutter
    detection reads bands, and is byte-identical across a sweep that moves the
    corridor around. Measuring it turned up one more: ADR 0025's rule for
    telling a full-width banner from one cell of a two-stream row was resting on
    the very mis-grouping this fixes — its proof that a figure's outdented
    specification label was *not* a banner was the callout printed level with
    it, and settling takes that row-mate away. That test now reads bands too.
    Across the corpus five of 275 pages change, all of them false joins coming
    apart — two columns 2.2pt out of step gluing into fabricated sentences, a
    number gluing to the word beside it at a different type size, formula
    subscripts gluing to their neighbours. No page converges worse, none is
    newly flagged, and the balance sheets ADR 0025 rejected this on are
    byte-identical. Residuals in the ADR.
  - **A page's columns are the page's, not each band's**
    ([ADR 0030](./docs/adr/0030-page-level-column-model.md)).
    Reconstruction chops a page into horizontal bands — above and below every
    grid, and again inside every region — and each band then decided where the
    columns were from scratch, over its own few rows. On a designed four-column
    spread the bands disagreed and the page came apart: six numbered objectives
    were emitted in order but with two other columns' text spliced between
    them. The bands were not failing to *find* the page's corridors; they were
    finding them and being outvoted, because the widest column held three
    infographics standing side by side and the corridors between *those* were
    locally the densest evidence on the page. So the page's columns are now
    decided once, over the whole page, by a census that counts
    **contradictions rather than proposals** — a corridor of the page is one
    nothing is printed across, which every band can be asked about directly and
    which local density cannot sway. Then the harder question, which no
    geometry answers: is a corridor a boundary between the page's **columns**
    or between a data table's **cells**? A statement's money columns open
    corridors the same width, standing the same height, as a designed spread's.
    What separates them is what abuts them — values lining up under a heading
    are short and numeric, while a layout's columns are blocks of prose — and
    over the corpus that reading splits the two populations with nothing
    between them (layouts 0.07–0.21, data tables 0.92–1.00). So the model
    claims prose columns only, and every column of a page it claims is routed
    in **one pass** rather than one binary cut and a recursion that the block
    flush kept fragmenting. A heading hung into the gutter is judged against
    the corridor the model measured rather than a line through the middle of
    it, so it stays in its own column instead of being promoted to full-width
    furniture and dragging the next column in with it. Twelve of 308 corpus
    pages change, **all of them in the one designed report** — the other five
    documents, balance sheets and partners'-capital statements included, are
    byte-identical. **No page loses a word and no page reads worse.** The one
    page that loses a table turns out to be a correction: it had been pairing
    two independent colour legends into "Short term = Very high", a
    relationship the page never states. The open residual is the confidence
    metric, addressed next.
  - **A low convergence score only means something on a page made of fragments**
    ([ADR 0031](./docs/adr/0031-kind-aware-confidence-flag.md)).
    Reading a page's layout correctly made it score *worse*. The
    flattened-figure marker — "labels may be scrambled, values unreliable" —
    fires when a page's emitted cells fail to line up on a few left edges,
    which is sound evidence on a chart's label soup or a table read badly, and
    evidence of nothing on a designed layout whose blocks have no reason to
    share a left edge. So the report page whose three climate commitments had
    just been un-scrambled was told its labels might be scrambled, and attached
    as an image for it. Two corpus pages score **0.48 apiece** — one clean
    prose, one a table whose values came away from their labels — and no
    threshold separates them. The fix is not a new metric but the second half
    of the question: **is this page made of fragments or of sentences?** The
    marker now needs both a low score and a page whose cells read as short or
    numeric (0.17–0.26 for the two false alarms, 0.42–0.85 for the four real
    ones). Two pages change, by exactly the one line each that should never
    have been there; every true marker still fires, no text moves, and the
    attached-figures PDF returns to what it held before. The alternative that
    looked obviously right — scoring each column separately, using machinery
    that already exists for it — was measured and is worse, and the ADR records
    why.
  - **A generated report is laid out by a program, and it shows**
    ([ADR 0032](./docs/adr/0032-generated-reports.md)).
    A four-page site-report export — a project header, then issues as
    field/value pairs with a photograph beside each — prompted for images and
    put **all four pages** in the charts PDF, for a document that is almost
    entirely text. Three failures met on it, and each is a case six *authored*
    corpus documents had no example of. The image census fingerprints a picture
    by its pixel dimensions and demotes any size seen on two pages as
    decoration; a generator normalizes every attached photo to one thumbnail
    size, so six distinct site photographs read as six counts of furniture,
    nothing on any page qualified as a figure, and the attachment logic fell
    through to its "then attach everything" branch — where a footer logo is
    enough to make a page a candidate. Furniture is the same thing in the same
    **place**, page after page, which is what the *text* furniture detector has
    always keyed on; the image census now asks the same question, so a logo
    stays furniture even when the cover prints it larger and elsewhere, while a
    size some page lays out as a **set** is content. The page-area floor moved
    off the figure and onto the page, measured as a union rather than a sum: a
    row of three 3.2% diagrams is 9.6% of figure and used to read as nothing,
    while a page painting one logo twice at the same spot used to report double
    its footprint. And a form's label rail — `Name:`, `Due Date:`, `Priority:`
    down one side of a wide gap — is no longer split from its values, which had
    been emitting six labels and then six values with nothing to say which went
    with which; a wrapped value now folds back into the cell it continues
    instead of ending the table it sits in. Three of 308 corpus pages change,
    two of them repairs — a caption's wrapped tail and a split heading, both
    rejoined. The third gets worse and the ADR says so.
  - **The interface can be translated** ([ADR
    0033](./docs/adr/0033-message-catalogue-for-ui-strings.md)). Every string a
    user reads now comes from a message catalogue
    (`src/_locales/<lang>/messages.json`) rather than from a template literal
    at the point it is displayed, and the manifest's own name, description and
    shortcut labels go through it too. Adding a language is adding a directory:
    the browser picks the catalogue from the UI locale and falls back to
    English key by key, so a partial translation is a supported state. The work
    was not mechanical, because several notices were not strings but sentences
    assembled at the call site — `` `Decant: ${verb} “${file}”…` ``,
    `` `${n} visual element${n === 1 ? "" : "s"}` `` — which hands a translator
    half a sentence and asks them to make it fit around a fragment whose
    position and agreement English chose. Those became whole messages per case,
    with callers naming *what happened* and the catalogue owning the grammar.
    Every entry carries a translator description, the options page is marked up
    rather than rewritten (an inline `<code>` shortcut stays inside its
    sentence via a `%s` slot), and the options page sets `dir` and `lang` from
    the browser's UI locale so an RTL locale mirrors it. Conversion output is
    deliberately excluded — those markers
    are read by a model, and the corpus is compared on them byte-for-byte.
    Ships with **Spanish, French, German, Brazilian Portuguese and Japanese**
    alongside English. Those five are machine-translated and have not been
    reviewed by native speakers — corrections are welcome and need no code
    (see [Contributing](#contributing)). The store listing's product name is
    deliberately *not* translated, so the title reads the same in every market;
    the description is.
  - **A form's band headings sit between the columns' rules, not on them**
    ([ADR 0034](./docs/adr/0034-centred-headings-and-straddled-stacks.md)).
    A government medical-history form (SF-93) read its three-column checklist
    out of order: the block's centred title — 9pt over a 7pt body, but 170pt
    of text printed entirely *inside* the middle column's x-range — crossed no
    corridor, so the promotion that starts from crossing could never see it,
    and it rode the middle column along with the form items above it. A
    centred narrow heading now spans on what it *is* — alone on its band,
    larger than the body, centred on the measure, not flush-left, not a
    wrap's last line, not mid-sentence — the same shape as a "Chapter" line
    narrower than the gutter gap. And the checklist header's `DON'T KNOW`
    cell, set as two stacked lines vertically centred on the row (baselines a
    half-leading either side — no baseline assignment can bind that), merged
    as three interleaved lines; a line-level repair now splices a terse,
    width-matched, midpoint-anchored stack into the row it annotates, so the
    header reads `CHECK EACH ITEM YES NO DON'T KNOW`. A glyph-level version
    was measured first and the corpus refused it (bullet dingbats pair down
    every list); at the line level the corpus is **byte-identical**.
  - Deferred as nice-to-haves (post-M3): **figure descriptions** as inline
    text (describe-in-text via the companion's VLM — the mini-PDF already
    gives the model the figures themselves); companion quality-gate polish
    ("companion dropped N figures" badge + Docling chart-extraction enrich);
    in-place rule editing on the options page; quick-add `responseField`.
- **Hardening pass (September 2026 code review). ✅ Merged for 0.3.4; manual QA pending before the store upload.**
  - **Companion escalation works again.** `onEmpty` OCR escalation and the
    ambiguous prompt's **Convert with companion** were being refused by the
    background relay; they now go through, using the stored rule, and only to
    endpoints whose host permission you granted.
  - **The companion only answers Decant.** It refuses web-page origins and
    foreign `Host` headers, sends no CORS headers, caps uploads at 64 MB, and
    can require a token (`DECANT_TOKEN`, appended to the endpoint as
    `?token=`). See [`companion/README.md`](./companion/README.md#access-control).
  - **Oversized files pass through instead of crashing the tab.** Files over
    100 MB, and Office packages whose XML inflates past 16 MB, attach as the
    original without being parsed.
  - **Fidelity fixes.** PDF text that looks like Markdown (`# of employees`,
    `- 3`, `*15%*`) is escaped instead of becoming headings, bullets or
    emphasis; charts Decant can't read (chartEx types, SmartArt it can't
    resolve, OLE objects) are marked and prompt instead of vanishing, scatter
    charts become (x, y) tables, chart dates and percentages keep their
    formatting; PPTX follows the presentation's slide order, marks hidden
    slides and recovers SmartArt text; a Windows CSV is no longer rewritten as
    a table; captured page images attach in page order.
  - **Uploads Decant doesn't convert are left alone** — a PNG or ZIP dropped on
    another upload area lands there, and the passthrough hotkey is only spent
    on an upload it would have converted.
  - **CLI.** Piped output is no longer truncated at 64 KB; `companion`/`http`
    rules in `--config` work; the packaged binary unpacks its assets into a
    private per-run directory.
  - The content script ships minified (4.2 MB → 2.1 MB).
  - **0.3.4 release pass (October 2026).** pdf.js 6.4, mammoth 1.13 (which
    drops bluebird and with it the bundle's last `eval`), JSZip 3.10.2 and
    esbuild 0.28.2. An HTML file declaring windows-1252 or latin-1 now keeps
    its curly quotes, dashes and € on Node builds that decode that label as
    plain latin-1 (the CLI). A PPTX OLE object (an embedded worksheet, say) is
    marked once instead of twice.
  - **0.3.5 (November 2026).** Page capture works on amazon.com product
    pages again: a `<table>` with no rows (empty until script fills it) no
    longer crashes the HTML conversion. The same fix covers `.html` files that
    contain an empty table.
- **M4 — Profiles.** Per-host overrides on the global config: convert PDFs to
  Markdown everywhere, but always pass through on one site, or forward a file
  type to a specific endpoint on another. Same rule shape as global routing,
  merged per file type and resolved most-specific-wins (one-shot hotkey → site
  profile → global). Design in `SPEC.md` §3.8 and `docs/ARCHITECTURE.md` §2.1.
- **M5 — Web-page capture and interception.** *(M5a shipped — live QA closed;
  in the store from 0.3.2)*
  - **M5a — page capture, the headline.** One click (or `Alt+Shift+C`, or a
    context-menu pick) on any page captures its **live rendered DOM** — SPAs
    and logged-in pages included — converts it to clean Markdown, and delivers
    it straight into the composer of the LLM chat you last used: the open tab
    you touched most recently (`lastAccessed`), or the site you last injected
    into, or your first enabled site (in every case, only sites Decant has
    actually been granted access to — anything else could never receive the
    delivery). Read access comes from `activeTab` (the
    click *is* the consent — no wildcard, no per-origin prompts, no `tabs`
    permission). Delivery focuses the chat only after the file lands; a chat
    with no file slot (Gemini/kimi) gets the Markdown on the clipboard with a
    paste hint, and the page you clicked narrates the whole run ("capturing…"
    → "sending…" → outcome); every failure reports as an on-page notice —
    never a silent loss. Page images attach by default — turn the toggle off
    in options or the capture menu to send text only — as sibling files
    (extract-and-reference,
    [ADR 0006](./docs/adr/0006-extract-and-reference-figures.md)), capped at
    5 / 8 MB; images the page can't share (CORS) stay as URL references and
    the Markdown says so. Serializer: open shadow roots inlined,
    lazy/`srcset` images resolved, CSS-hidden elements and site furniture
    dropped, the captured page never modified. Design and spike results in
    [ADR 0023](./docs/adr/0023-page-capture-live-dom.md) and `SPEC.md` §3.11.
  - **M5b — pasted URLs, follow-on tier.** A URL pasted into the composer
    converts in place, ask-first with a set-as-default opt-in — covers pages
    you haven't opened. Design in
    [ADR 0022](./docs/adr/0022-web-page-interception.md) and `SPEC.md` §3.10.

---

## Project docs

- [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) — the surface-agnostic core
  design: the `intercept → route → transform → substitute` pipeline, the
  swappable converter interface, the parsing-vs-recognition boundary, and the
  engine landscape.
- [`docs/SURFACES.md`](./docs/SURFACES.md) — the surfaces Decant can ship on
  (browser, Claude Desktop MCP, native desktop, mobile) and the expansion
  strategy.
- [`SPEC.md`](./SPEC.md) — the **browser-extension surface**: Manifest V3
  interception mechanics, the config model, and the M0–M3 milestones.
- [`docs/CLI.md`](./docs/CLI.md) — the **command-line surface**: the headless
  reuse of the conversion core that generates decantCC's test input, its forced
  `--mode` flags, and the Windows-`.exe`-first packaging path.
- [`docs/adr/`](./docs/adr/) — the decision log (architecture decision records).
- [`docs/QA-fidelity-check.md`](./docs/QA-fidelity-check.md) — how to check a
  conversion for information loss and file a triageable bug report.
- [`docs/smoke-checklist.md`](./docs/smoke-checklist.md) — the manual pre-publish
  pass: the real extension in a real browser, format by format and site by site.
- [`docs/privacy.md`](./docs/privacy.md) — privacy policy: what Decant accesses,
  how files are processed, and what never leaves your device.

---

## Contributing

**Translations.** Every string the extension shows lives in
`src/_locales/<lang>/messages.json`, one file per language, each entry carrying
a description explaining where the text appears and what constrains it. To fix
a wording, edit the entry; to add a language, copy `en/` to your locale code
(`pt_BR`, not `pt-BR`) and translate the `message` values — leaving `$name$`
placeholders and the `%s` slot where your grammar wants them, which is the
point of their being whole sentences. You can skip any entry: a missing key
falls back to English rather than breaking. `npm test` checks that a
translation still substitutes what its English original does and still fits
the stores' name limits. The five shipped translations are machine-produced
and unreviewed, so corrections from native speakers are especially welcome —
`npm run pseudo-locale -- <code>` renders a fake language if you want to see
where a string lands before writing it.

Early-stage and moving fast — [issues](https://github.com/jtrachtenberg/decant/issues) and [discussion](https://github.com/jtrachtenberg/decant/discussions) are welcome. If you're
opening a PR, please read [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) for the
intended architecture (especially the parsing-vs-recognition boundary and the
default-deny config model), and [`SPEC.md`](./SPEC.md) for the browser-surface
specifics your change touches.

---

## License

Decant is released under the **PolyForm Noncommercial License 1.0.0** — see
[`LICENSE`](./LICENSE). You're free to use, modify, and share it for any
**non-commercial** purpose; commercial use by others isn't granted. The rationale
is recorded in
[`docs/adr/0001-license-polyform-noncommercial.md`](./docs/adr/0001-license-polyform-noncommercial.md).

A note on terms: this makes Decant **source-available**, not "open source" in the
OSI sense (the OSI and FSF definitions don't permit non-commercial restrictions).
That's a deliberate choice, not an oversight.

**Commercial use** — noncommercial covers individuals, hobby projects, and
nonprofits/education/government (see the license for the full list). A for-profit
company using Decant internally (e.g. rolling it out across a team or bundling it
into a deployment image) is *not* covered and needs a separate commercial license.
If that's you, reach out at **j.trachtenberg@gmail.com** — happy to sort it out.

Third-party dependencies keep their own permissive licenses (see
[`THIRD-PARTY-NOTICES`](./THIRD-PARTY-NOTICES)). Any GPL-licensed conversion tools
are used only at arm's length via the separate companion process, never bundled
into the extension.

---

## Early testers wanted

If you'd like to help test Decant with your own documents, visit our GitHub Discussions:

👉 https://github.com/jtrachtenberg/decant/discussions

Please remove any personally identifiable or confidential information before sharing files or screenshots.

---
## Support

Decant is free. If it saves you money on tokens and you'd like to give something
back, donations are welcome and entirely optional — they don't affect the license
or anyone's ability to use the project.

https://buymeacoffee.com/jtrachtenberg
