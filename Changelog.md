# Changelog

The repository's [`CHANGELOG.md`](https://github.com/paulmann/MD.Scribe/blob/main/CHANGELOG.md) is the
source of truth. This page is a summary of the current line.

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
