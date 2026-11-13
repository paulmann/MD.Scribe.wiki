# Markdown features

## CommonMark core

Headings, emphasis, links (inline, reference, autolinks), images, blockquotes, ordered and unordered
lists, fenced and indented code, thematic breaks, HTML blocks and inline HTML, hard/soft breaks,
backslash escapes, entity references.

## GitHub Flavored Markdown

Tables (alignment honoured), task lists, strikethrough, autolinks for bare URLs, fenced code with an
info string, and footnotes.

## MD.Scribe extensions

| Feature | Syntax | Notes |
| --- | --- | --- |
| Alerts | `> [!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]` | GitHub-compatible, themed per kind |
| Math | `$inline$`, `$$block$$` | KaTeX, rendered locally — no CDN |
| Diagrams | ```` ```mermaid ```` | local Mermaid bundle, CSP-safe |
| Wikilinks | `[[Page]]`, `[[Page\|label]]`, `[[Page#Heading]]` | resolved next to the source, then at the browse root |
| Backlinks | — | "Linked from" panel, index in `storage/index/` |
| Tags | frontmatter `tags: [a, b]` | tag pages and `tag:` search operator |
| Glossary tooltips | a two-column table (`Term` / `Definition`) | hover/tap definitions, alias expansion for `Term (ABBR)` |
| Definition lists | `Term` then indented `: definition` | |
| Attributes | `## Heading {#custom-id .extra-class}` | custom ids survive the sanitiser |
| Highlight | `==marked==` | |
| Sub/superscript | `H~2~O`, `E=mc^2^` | |
| Emoji | `:smile:` | local map, no network |
| Smart punctuation | quotes, dashes, ellipses | toggleable |

Each extension has its own `FEATURE_*` key in `.md.ini` (see [Configuration](Configuration)), so a
strict CommonMark deployment is one config change away.

## Code blocks

Highlighted server-side with a local highlighter; the info string selects the language. Long blocks
get a copy button and an optional download link (`FEATURE_COPY_BUTTON`, `FEATURE_DOWNLOAD_BUTTON`).

## Links and media

- Relative links resolve against the current document; `..` above the browse root is refused.
- Downloads: `?file=…&download=1` serves the source with `text/markdown`.
- Remote images load only while `ALLOW_EXTERNAL_IMAGES` is true; nothing else is fetched remotely.
- Raw HTML is always passed through a DOM allowlist — `<script>`, `on*` handlers and `javascript:`
  URLs are removed, never rendered.

## Table of contents

`AUTO_TOC` builds the in-document TOC, `AUTO_NUMBERING` numbers headings, and anchors are generated
from the heading text **including non-Latin scripts** — `## Что сначала попробовал` becomes
`#что-сначала-попробовал` and survives sanitising (fixed in 3.3.0; before that, ids starting with a
non-ASCII letter were dropped).
