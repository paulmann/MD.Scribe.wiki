# Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| HTTP 500 "requires PHP >= 8.5.0" | older PHP | upgrade to 8.5; do not lower the gate |
| HTTP 500 "requires the PHP extension 'X'" | extension missing | enable it in `php.ini` or the FPM pool |
| HTTP 500 "vendor/autoload.php is missing" | bare clone without dependencies | `composer install --no-dev --optimize-autoloader`, or use the release archive |
| "Something went wrong" page | unhandled error | read `storage/logs/app-YYYY-MM-DD.log`; `APP_DEBUG = true` only temporarily, never public |
| Styles or icons 404 | not reached through an entry script, or docroot mismatch | browse `/index.php`; keep `SCRIPT_NAME` intact behind a proxy; layout B needs the root `.htaccess` |
| `.md.ini` downloadable | server ignores `.htaccess` | switch to layout A (docroot `public/`) immediately |
| "Too many attempts" or setup loops | per-IP rate limit (default 10 per 15 min) or the setup code | wait the window out, or read `storage/logs/setup.log` (0600) |
| Actions return 403 `csrf` | stale tab | reload the page to fetch a fresh token |
| Upload 413 | `MAX_UPLOAD_MB` or PHP `upload_max_filesize` / `post_max_size` | raise both; SVG uploads are refused by design |
| "Integrity check failed for X" | archive does not match its manifest | refused by design — retry or install manually |
| Styles wrong after a code change | OPcache with `validate_timestamps = 0` | reload PHP-FPM |
| `updater.php` returns 404 | docroot is `public/` | 3.4.1 ships `public/updater.php`; on an older tree copy it or use the admin panel |
| Manifest served as `application/octet-stream` | `.webmanifest` missing from `mime.types` | `types { application/manifest+json webmanifest; }` (nginx) or `AddType application/manifest+json .webmanifest` (Apache) |
| Anchor links to non-Latin headings do nothing | a build before 3.3.0 dropped non-ASCII ids in the sanitiser | upgrade; ids are `[\p{L}\p{N}][\p{L}\p{N}_:.\-]{0,96}` |
| `tag:` search returns nothing | the document has no frontmatter `tags`, or the index predates the tag | check `?api=search` `filters` echo; rebuild the index |
| Update "succeeds" but nothing changes | you are already on that release — the dry run reports `unchanged` per file | read `unchanged` and `verified` in the dry-run answer |
| Setup page loops after a restore | `.md.ini` restored from an older snapshot without a password hash | set a password again, or restore the current `.md.ini` |

## A document opens from search but a link from the library gives 404

The link in the library table was built from a truncated name: before 3.6.3 the scanner made
paths relative to the unresolved browse root, so with a symlinked content directory every
file in a sub-folder lost its first letter (`index.md` listed as `ndex.md`). The viewer was
never affected — the same document opened fine at its real path. Fixed in 3.6.3. To confirm
on any version, compare what the library links to with what is on disk:

```bash
curl -s "https://host/index.php?page=browser&dir=THE_FOLDER" | grep -o 'file=[^"&]*' | head
ls -la /path/to/content/THE_FOLDER
```

## The site name, home page or other settings reset themselves

Until 3.6.3 a configuration file that existed but could not be read was replaced with defaults
on the next request: `Config` treated "the file is there" as "the file is readable", carried
on with empty values and rewrote it. The usual cause is ownership — a `.md.ini` edited by
`root` or by a CLI script is `root:root 0640`, while PHP-FPM runs as the site user.

```bash
stat -c '%U:%G %a %s' /path/to/mdscribe-data/.md.ini   # must be owned by the pool user
readlink /path/to/mdscribe/.md.ini                    # and must still be a symlink
```

Fix the ownership (`chown site:site`, mode `0640`) and restore the values from a backup; from
3.6.3 the application logs `cannot read … running on defaults, refusing to write` instead of
overwriting, and a copy of the pre-restore file is worth keeping.

## The page still shows the old version after an update

The files are new, the page names the old release. This is opcache, not the update: it keys a
script by the path it was asked for, so a stable request path plus a moved symlink keeps the
old bytecode alive — and a graceful `systemctl reload` does not clear the shared segment.

```bash
php /usr/local/lib/mdscribe/verify-tree.php <site-path> --fingerprint   # what is on disk
php /usr/local/lib/mdscribe/page-fingerprint.php https://host/path/     # what is served
readlink -f <site-path>                                                 # where the symlink points
curl -sI https://host/path/ | grep -i x-powered-by                      # what PHP reports
```

Tree fingerprint matches the release but `x-powered-by` does not → the bytecode is stale:
restart the PHP-FPM pool (a reload is not enough), or use `mdscribe-deploy`, which resets
opcache after every switch. Full explanation: [Updates](Updates#after-an-update).

## Reading the logs

- `storage/logs/app-YYYY-MM-DD.log` — application log, one JSON object per line.
- `storage/logs/audit-YYYY-MM-DD.log` — who changed what: content writes, settings, key rotation,
  cache clears, updates.
- `storage/logs/setup.log` — the one-time first-run code, mode 0600.

## When reporting a problem

Include the version (`src/Core/Version.php`), the PHP version, the web server, the layout (A/B/C) and
the relevant log lines with the content redacted.
