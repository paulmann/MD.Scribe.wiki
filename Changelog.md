# Changelog

The repository's [`CHANGELOG.md`](https://github.com/paulmann/MD.Scribe/blob/main/CHANGELOG.md) is the
source of truth. This page is a summary of the current line.

## 3.6.0 "Signet" — 2026-11-14

**Added**

- **`tools/verify-release.php`** — 17 checks over the published asset: the digest the release publishes, every manifest entry, a refusal of unexpected files, `php -S` on a free port, six routes, the PWA media type and the version on the page, then the browser gate pointed at that extracted tree.
- **`tools/deploy/mdscribe-deploy`** — placement that proves itself: digest check, staged manifest check, one atomic symlink swap (`mv -T`), opcache reset, live verification, automatic rollback. `--dry-run`, `--status`, `--rollback`, `--install-tools`. Releases live side by side in `mdscribe.releases/`, runtime state in `mdscribe-data/`.
- **Fingerprints** — `verify-tree.php --fingerprint` (a sha256 over the manifest's path/sha256 pairs, identical for two installations of one release) and `page-fingerprint.php` (the served HTML with the per-request nonce and CSRF token normalised away). The deploy prints both as `=== release evidence ===`.
- **A rendering gate in CI** — `tools/frontend/check-render.mjs` drives a real browser: diagrams rendered, no failed diagram, no empty icon, KaTeX with zero errors, display math inside the column, zero CSP violations, zero console errors, the table fits and wraps, the shipped Mermaid major, theme re-render, and a fixture proving a server-side repair reaches the renderer.

**Changed**

- **Asset drift is blocking**, and it covers `public/assets` and `src/View/Icons.php`. Tailwind's inputs are pinned (`source(none)`): before, the word "invisible" in a changelog entry added a utility to the shipped stylesheet.
- **PHPUnit 12.5.** One test exercises a path where the application logs through `error_log()`; the line is declared with `expectOutputRegex()` instead of silencing the check.

**Fixed**

- **The updater replaced the files but not the manifest.** `config/manifest.json` is excluded from its own file list, so the replacement loop could never carry it — after an update the tree held the new files while describing the old release, and every later status check reported them as locally modified. `apply()` now installs the archive's manifest, the previous one travels in the backup, and a restore puts the pairing back.
- **`restoreApp()` skipped every nested file on Windows** — native separators failed a `/`-only allowlist, so `config/manifest.json` was silently dropped.
- **A deploy could remove `vendor/` and still look successful** — `rsync --delete` from a git archive removed 731 files and every page served a fatal.
- **A switch did not change the code that ran** — opcache keys scripts by the path it was asked for, not by the symlink target, so the site kept reporting the previous version for minutes; a reload does not clear the shared segment.
- **Deployed files were world-writable** — an archive built by `zipfile` carries no POSIX modes and `unzip` produced `0666`.

## 3.5.0 "Loom" — 2026-11-14

**Added**

- **Mermaid 12.3.0.** Edge IDs with animation (`A e1@--> B`, `e1@{ animate: true }`), step-by-step flow animation (`e1@{ step: 1 }`, 12.3+), the `A ---o B` / `A ---x B` edge markers and the `@{ shape: … }` family. Verified on an 18-diagram matrix in a live browser: 17 render, the 18th is the deliberate broken fixture.
- The 12 defaults are pinned to the previous appearance (`look: classic`, `layout: dagre`): a sequence diagram keeps its 11.x geometry exactly, a flowchart keeps 12's wider layout — measured, and written down in [Markdown features](Markdown-Features#diagrams-mermaid-1230).

**Fixed**

- **A repaired diagram was parsed unrepaired.** The server wrote the repaired source into the `<pre>` body and the author's text into `data-mermaid-source`, but the loader read the attribute — so every auto-repair was discarded and the diagram failed to parse while the badge announced the repair. Reproduced on 11.17.2 too, so the defect predates this release.
- **The vendor rebuild dropped the icon fallback.** `node build.mjs --vendor` and `node generate-icons.mjs` both write `src/View/Icons.php`, but only the second added the `circle-alert` entry `Icons::svg()` falls back to; a rebuild left an empty `<svg>` for any unknown name. Both generators now apply the same rule and a test fails if the fallback disappears.

**Changed**

- `league/commonmark` 2.10.7, KaTeX 0.19.1, lucide 0.577, tailwind 4.3.5, esbuild 0.28.2, `actions/checkout@v7`, `actions/setup-node@v7`.
- Dependabot runs monthly with a two-pull-request cap per ecosystem; lucide 1.x and phpunit 13.x are ignored by version (not by update type — `ignore` also silences security updates).

The release archive `MD.Scribe-3.5.0.zip` was verified against its own manifest (979 entries, all
sha256 matching) and served from a clean extraction before publishing.

## 3.4.4 "Keystone" — 2026-11-13

Found by looking at the rendered page, not at the status codes.

**Fixed**

- **Wide tables were clipped at the column edge.** Document tables were drawn at their unwrapped content width with `nowrap` headers, so a table wider than the reading column ran past it and the text was cut mid-word. Measured: a 736px column held an 896px table; after the fix the same table is 734px with zero clipped cells and the text wraps.
- **The documented MIME fix could break a whole vhost.** The guide advised a `types { application/manifest+json webmanifest; }` block to type the manifest. A `types` block *replaces* the inherited MIME table, so every `.css`, `.js` and `.svg` became `application/octet-stream` and the site rendered unstyled — measured on nginx 1.24 on the host this was deployed to. The guides now warn against it and map only the extension.

**Changed**

- The web app manifest is served by the application (`?api=manifest`) with `Content-Type: application/manifest+json`, so no host MIME rule is needed; sub-directory installs get the right `scope`/`start_url` (`/docs/`). The static file remains as a fallback.

## 3.4.3 "Keystone" — 2026-11-13

Patch on top of 3.4.0. Everything below 3.4.0 is included.

**Changed**

- **PHP 8.5 floor.** 8.3 and 8.4 are dropped in the bootstrap gate, `composer.json` and the CI
  matrix. Any 8.5.x patch is accepted; 8.5.12 is the verified version.
- **MIT licence**, replacing PolyForm Noncommercial 1.0.0.
- The self-updater installs the **release archive** (which ships `vendor/`) instead of a branch
  tarball that could never satisfy its own manifest. Unsafe archive paths are refused; `check()`
  reports `archive` and `installable`, and the panel disables **Apply** when the release carries no
  archive.
- `config/manifest.json` is regenerated (948 files, 723 of them runtime vendor); it had been frozen at
  3.1.0.

**Added**

- Search operators `tag:`, `path:` and quoted values, combinable with free text.
- Five document templates (blank, ADR, meeting notes, how-to, reference) with a **New from template**
  panel.
- Editor toolbar (bold, italic, code, link, wikilink, list, alert, table) with `Ctrl/⌘+B` / `+I`.
- Offline reading: `manifest.webmanifest` and a service worker — assets cache-first, documents
  network-first with the last read copy as the fallback, JSON APIs never cached (`PWA_ENABLED`).

**Fixed**

- The updater was unreachable on a docroot-`public` install (`public/updater.php` bridge added).
- A dry run now judges the release archive, not the local manifest, so "nothing to replace" is a real
  answer rather than a tautology.
- Buttons that referenced icon names absent from the generated map (`file-plus`, `folder-plus`,
  `image-plus`) rendered as the fallback warning triangle.
- The updater landing page no longer links to `public/admin.php` on installs where that path does not
  exist.
- Documented the static MIME type for `.webmanifest` and the deliberate exclusion of
  `bin/md-scribe-render` from static analysis.

## 3.3.0 "Lattice" — 2026-11-13

Wikilinks, backlinks, tags index, revisions, static export, and the sanitiser fix that keeps ids for
headings in non-Latin scripts (the reason `#что-сначала-попробовал` anchors were dead).
