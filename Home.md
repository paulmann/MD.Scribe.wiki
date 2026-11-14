# MD.Scribe

A self-hosted Markdown documentation platform: point it at a folder of `.md` files and it serves a
CommonMark/GFM viewer, a searchable library, themes and an admin panel with an editor, revisions,
backups and a self-updater. Plain PHP — no database, no framework, no build step on the server.

**Version 3.6.1 "Cachet" · PHP 8.5 (floor 8.5.0, verified on 8.5.12) · MIT licence.**

**New in 3.6.1:** the artifact is built by one command. `php tools/build-release.php --version=X
--out=DIR` clones the release commit, installs runtime dependencies, regenerates the manifest inside
that clone, re-verifies every entry against its file, and writes a flat archive plus its `.sha256` —
refusing, by name, any file that is missing, changed after the manifest was built, or shipped without
being listed. The manifest and every file mtime are pinned to the commit time, so two builds of one
commit are byte-identical. Also in this release: the CSP header stopped repeating `img-src` sources,
and the opcache window is a measured number (61 s without a reset, the first request with one).
Details: [Changelog](Changelog) and [Updates](Updates).

| | |
| --- | --- |
| Runtime | PHP ≥ 8.5 with `mbstring`, `dom`, `libxml`, `json`; `curl`, `zip`, `opcache` recommended |
| Web server | any — nginx, Apache, Caddy, LiteSpeed, `php -S` |
| Storage | files on disk; no database |
| Entry points | `public/index.php` (viewer), `public/admin.php` (admin), `public/updater.php` + `updater.php` (updates) |
| Writes to | `.md.ini`, `storage/`, the content root (editor/uploads only), tracked app files (updates only, with `ALLOW_UPDATE`) |

## Start here

| Page | What it answers |
| --- | --- |
| [Getting started](Getting-Started) | From a release archive to a running site in four commands |
| [Installation](Installation) | Layouts, web-server snippets, permissions, verified hosts |
| [Configuration](Configuration) | Every `.md.ini` key and its default |
| [Markdown features](Markdown-Features) | What the renderer does beyond CommonMark |
| [Search and tags](Search-and-Tags) | Operators, palette, index behaviour |
| [Admin guide](Admin-Guide) | Editor, templates, files, backups, revisions, health |
| [HTTP API](HTTP-API) | Public JSON, admin actions, machine update API, render API |
| [Updates](Updates) | How a release is applied and verified |
| [Troubleshooting](Troubleshooting) | Symptom → cause → fix |
| [Development](Development) | Tests, static analysis, release checklist |
| [Changelog](Changelog) | What changed in 3.5.x |

## What it is not

- Not a hosted service and not a database-backed CMS: every document is a file.
- No build step on the server: frontend assets are committed.
- No CDN: every asset is local (`default-src 'self'`), and the only outbound traffic is the update
  check against the GitHub release of this repository.

## Where the truth lives

The wiki is a guide; the repository is the reference. For anything version-specific read
`README.md`, `docs/configuration.md`, `docs/http-api.md` and `CHANGELOG.md` at the tag you run —
`src/Core/Version.php` holds the version and the PHP floor.
