# Changelog

All notable changes to Kodex are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- The Android app has a new look (2.4): Roboto Flex instead of Inter and
  Plus Jakarta Sans, Kodex's periwinkle as the accent (amber, coral, sky,
  violet and the device's own can still be chosen; amber, the old default,
  moves to periwinkle once), teal only for what is on the device, and new
  bars, section titles and badges.
- The app has five tabs: Läs (where it opens: the book being read, large,
  the others being read, what came last and the collections; side by side
  on a tablet), Bibliotek, Upptäck, Nedladdat and Inställningar. The account
  button at the top opens the settings.
- On a tablet Nedladdat shows the transfers beside the room left and the
  cleanup.
- On a tablet the app's settings are a list of their parts beside the chosen
  one; the launcher icon and the first frame take the new colours.
- Läs has "Nästa i serien": in each series with a finished book and none
  half read, the first one not finished.
- Bibliotek starts with the libraries as cards with their covers, the
  collections, and every series with filters. The series page, book details
  and collections have the new look (a large read button, rows with covers and
  a Läst badge, book details centred on a phone, collections numbered in order).

### Added

- In the app's Upptäck, a new number not in the library, or one coming, can be
  asked for ("Önska": a request on the server, as on the web); one in the
  library can be read straight away. What is coming is grouped by date, and a
  tablet shows the new and coming beside the suggestions and the followed.
- The app's login goes a step at a time: the server's address (with a clear
  error when it isn't a Kodex server), the password with passkey and the
  browser as their own buttons, the two-step code in six boxes (or a recovery
  code), and a wait for the browser that can be reopened or cancelled and gives
  up after five minutes. A server without an admin can get its first one from
  the app (with the setup code from its log when it asks for one).
- The app has Sök: the server's search over titles and metadata and in the
  books' text (a hit opens an e-book at its chapter, a PDF at its page), with
  the words marked; without a connection it searches the catalog on the device.
- The app's image reader turns pages with a keyboard (the arrows the way the
  book reads, Page Up/Down, space) and a mouse wheel; the webtoon strip scrolls
  with the keys.
- After a comic's or manga's last page the app shows the end: read through,
  how long this sitting took and its pace, the next book in the series (with
  its cover), and starting over or closing the book.
- The app's e-book reader has its contents and the text's look: theme (auto,
  light, sepia, dark, black), the book's font or a serif or sans-serif one,
  size, line spacing, margins, turning pages or scrolling, one or two columns
  (two on a tablet lying down) and justified text, kept for every book. The
  bar shows the chapter and how far into the book.

## [2.3.2] - 2026-12-15

### Security

- kepubify 5.1.0 instead of 4.0.4, which was built with Go 1.17 (several
  vulnerabilities in the Go standard library and golang.org/x/text). The
  command line is the same; books already converted stay cached as they are.
- The image installs Debian's pending security updates (glibc, OpenSSL, zstd)
  instead of waiting for a new python:3.14-slim.
- pip is removed from the running image: it is only needed for the build, and
  its bundled urllib3 and msgpack had known vulnerabilities.

## [2.3.1] - 2026-11-30

### Security

- soupsieve, which beautifulsoup4 brings in, is pinned to 4.1.3. The 3.0.4
  the image had has a polynomial-time denial of service in the descendant
  combinator (GHSA-mmhr-3c5m-f64f).

## [2.3.0] - 2026-10-30

### Added

- Bookmarks: a place in a book to find again on any device.
  `GET /api/bookmarks`, `PUT` and `DELETE /api/bookmarks/{id}` (the id is
  the client's own UUID, so sending one twice keeps one). Migration 0019
  adds the table.
- The Android app has Upptäck: the followed series and their new numbers,
  what is coming, and the server's suggestions, as on the web.
- In the app, a series can be followed, read on from where it is, and
  downloaded whole; its books can be filtered, sorted, chosen several at
  a time, and each has a menu of its own.
- The app's downloads have a queue: as many at once as the setting says
  (1, 2 or 4), in an order that can be dragged, paused and resumed, with
  their speed and time left, retries for failed ones, and a history. Downloads
  can go to a memory card, and finished books can be removed after a number
  of days.
- The app's readers keep bookmarks, fit the page whole, by width, by height
  or at 1:1, and set the screen's brightness and black around the pages.
- The app's reading direction is set per kind of library (manga, comics,
  books), and its cache can be emptied from Settings.
- A book's page shows where its file is on the server, in the app and on
  the web, and in the app where the download is on the device.

### Changed

- The Android app has a new look: a charcoal canvas (or warm paper in the
  light theme), an accent colour of the user's choice, Plus Jakarta Sans and
  Inter, and covers that show their kind, download and progress. Hem and
  Bibliotek are one tab, with each library a chip above the shelves.
- CI draws the app's screens at phone and tablet sizes (Robolectric) and
  keeps the pictures as the `app-screenshots` artifact.

## [2.2.0] - 2026-10-29

### Changed

- The web client is built for touch on phones and tablets. On a touch
  screen, buttons, fields, selects, tabs, menu rows and sliders are about
  40 pixels high, and fields keep 16 pixel text.
- On a phone, the tab bar has Mer, a sheet with the pages that don't fit,
  instead of hiding them in the account menu.
- Between md and lg (a tablet held upright), a rail with the names under
  the icons takes the sidebar's place.
- Covers come three to a row on a phone, and shelves scroll sideways
  until the screen is wide.
- On a phone, a book's and a series' cover sits beside the title.
- Bibliotek is marked as the current page on a series and a book.
- Sign-ins in Settings show the browser and system, not the whole user
  agent.
- The PDF reader turns the page with a sideways swipe while the whole
  page is in view.

### Fixed

- Tab lists that don't fit scroll sideways instead of widening the page.
- No text is smaller than 12 pixels: the tab bar, the months in Stats and
  the duplicates' paths.

## [2.1.2] - 2026-10-29

### Fixed

- The app's sync failed on a library brought over from v1: its books have
  no value in a column v1 added late, and `GET /api/sync/changes` answered
  500 instead of reading that as false.
- The Android app said nothing when a sync failed, and "Sync" seemed to do
  nothing. Settings now shows a sync under way and why the last one failed,
  and an empty home or library says the same until the first sync is done,
  with a button to try again.

## [2.1.1] - 2026-10-28

### Fixed

- A web client the service worker kept from before an upgrade could be
  shown for a while afterwards, and the setup form there had no field for
  the setup code, so setting up an admin failed with "the account is
  disabled". The client now compares its version with the server's
  (`version` in `GET /api/auth/config`) and updates itself.
- The pages before login are easier to read on a phone: no text under 12
  pixels, larger buttons and checkbox. They are checked on an emulated
  phone and tablet, both ways round, in CI.

## [2.1.0] - 2026-10-28

### Changed

- The pages before login have a new look: a dark backdrop with the accent's
  glow, a card with larger fields, a button that shows the password, and the
  same layout from a phone to a desktop. Light mode follows it.

### Added

- "Remember me on this device" when logging in: without it, the login ends
  when the browser closes (and lasts a day while used). "Forgot your
  password?" says how to get a new one.
- A server with accounts but no admin who can log in (one adopted from
  v1, whose users only logged in through Authentik) is set up on its first
  page too: with the setup code the api writes to its log, a username and
  a new password. An existing account keeps everything it had. The Android
  app says when a server isn't set up yet, and opens it in the browser.

### Fixed

- The api waits up to two minutes for the database before migrating, so
  it no longer exits when it starts first.
- The passkey offered among the username's suggestions no longer shows an
  error when the device has none.
- Error messages meet WCAG AA in light and dark mode.

## [2.0.0] - 2026-10-28

The v2 rebuild: phase 0 (foundations), phase 1 (matching engine), phase 2
(formats, libraries, jobs), phase 3 (the web client), phase 4 (reading,
collections, OPDS and Kobo), phase 5 (the Android app), phase 6
(acquisition and delivery) and phase 7 (hardening).

### Changed

- The server runs on Python 3.14 with FastAPI 0.162, SQLAlchemy 2.1,
  Pydantic 2.14 and psycopg 3.
- The database schema is managed by Alembic. Existing v1 databases are
  adopted automatically on first start (`python -m kodex.core.migrate`),
  including the columns v1 added on its own and the differences left by
  hand-run migrations. Kodex requires PostgreSQL; SQLite is no longer
  supported.
- PDF metadata, PDF text and the Send-to-Kindle conversion use pikepdf and
  pypdfium2 instead of PyMuPDF. JPEG pages are embedded unchanged when a
  comic is sent to a Kindle.
- CBR archives are read with rarfile, decompressed by `unar` or `bsdtar`;
  the proprietary `unrar` is no longer needed.
- Bearer tokens are verified with joserfc instead of python-jose.
- The server image starts as root only to give `/data` to `PUID`:`PGID`
  (1000 by default; 0 keeps root), then runs as that user. Its healthcheck
  is `/readyz`: the database answers and its schema is current. The worker
  waits for the api to be healthy.
- A new web client (`web/`, Vite, React, TanStack Router and Query,
  Tailwind, shadcn/ui) replaces the Next.js app, and the api serves it, so
  the stack is db, api and worker. `NEXTAUTH_*`, `WEB_PORT` and
  `PUBLIC_BACKEND_URL` are gone.
- Kodex handles logins itself and needs no identity provider. The first
  visit to a server without users creates the admin. OpenID Connect is
  optional and works with any provider (Authentik, Keycloak, Authelia,
  ...); it keeps v1's users by their subject. Its settings are now
  `OIDC_*` (v1's `AUTHENTIK_*` names still work), and there is no default
  required group: set `OIDC_REQUIRED_GROUP` and `OIDC_ADMIN_GROUP` to keep
  v1's. The provider must allow `<server>/api/auth/oidc/callback`, and
  `OIDC_CLIENT_SECRET` moves to the api. A provider login no longer
  renames the Kodex account. `python -m kodex.core.auth.cli set-password`
  sets a password from the command line.
- Search runs in PostgreSQL (titles, series, authors, typos, CJK titles,
  summaries and book text), and so do smart collections: Meilisearch, its
  container and the `MEILISEARCH_*` settings are gone.
- The API is under `/api`, described by `/api/openapi.json` (docs at
  `/api/docs`); v1's paths still answer for the Android app.

### Added

- MIT license.
- Backups: a nightly `pg_dump` into the backups volume (`BACKUP_KEEP`, 7),
  and `python -m kodex.core.backup dump|list|verify|restore`. `verify`
  restores the newest dump into a scratch database and compares it with
  the live one. docs/operations.md has restores and PostgreSQL upgrades.
- Every setting can come from a file, `NAME_FILE=/run/secrets/name`, for
  Docker and Podman secrets.
- The containers run with a read-only root filesystem and
  no-new-privileges, and stop cleanly on SIGTERM, giving running requests
  25 seconds. The image builds for amd64 and arm64, and runs under
  rootless Podman.
- The image is published at `ghcr.io/demacish/kodex` for amd64 and arm64,
  and the compose file pulls it (it builds the image only with `--build`,
  or when none is published). Templates for Portainer, Synology and Unraid
  are in `deploy/`.
- English documentation: installing, configuration, running Kodex,
  security, migrating from v1, the API, and why PostgreSQL.
- Accessibility checks (axe, WCAG 2.1 AA) in the end-to-end tests.
- A new Android app (`androidApp/`, minSdk 28), built and tested in CI.
  It logs in with a password, a code for two-step login, or through the
  browser for passkeys and the identity provider. The app gets a key of
  its own, which can be revoked under Inställningar. The catalog is kept on
  the device and synced in deltas (`GET /api/sync/changes`). Books download
  in the background with a notification, on Wi-Fi only if you choose, resume
  where they stopped, and are checked against the server's SHA-256
  (`GET /api/books/{id}/digest`). The next books in a series being read can
  download on their own. Downloaded books read offline:
  - comics and manga left to right or right to left, two pages side by side,
    wide pages in halves, or as a vertical strip, with zoom, tap zones and
    colour filters, and the next book in the series after the last page;
  - EPUB with Readium, including reading aloud;
  - PDF with androidx.pdf.

  Reading positions go to the server when there is a network. A home-screen
  widget shows the book read last. The app is in Swedish and English.
- Acquisition, an add-on that is off by default (`ACQUIRE_ENABLED`,
  docs/acquire.md). A series' missing numbers can be requested from its
  page. With the add-on on, approving such a request is all it takes: Kodex
  finds the issue in Prowlarr, downloads it with qBittorrent or SABnzbd,
  moves it into the series' folder, scans and matches it, fulfils the
  request and tells the person who asked.
- Trackers: reading in any client goes to the reader's lists at
  MangaUpdates, Kitsu, AniList and MyAnimeList, every quarter of an hour and
  only forward. Accounts connect under Inställningar, and series are linked
  under Spåra, suggested from the matcher's external ids. Tokens are
  encrypted with the new `SECRET_KEY`. AniList and MyAnimeList need a client
  registered by the admin (`ANILIST_*`, `MYANIMELIST_*`).
- `shared/`, the plain-Kotlin part of the app. It holds the API client, held
  to `web/openapi.json` by a contract test, delta sync, the outbox of
  reading positions, and the reader's page rules: the same layout as the web
  client and the server's page order.
- OPDS 1.2 with page streaming (OPDS-PSE) and OPDS 2.0 with the Progression
  draft, at `/opds` and `/opds/v2`: reading now, newest, followed series,
  libraries and series in pages, and search. Covers and streamed pages are
  JPEG. The page a PSE app is on becomes the reading position.
- Kobo sync at `/kobo/<key>`: a Kobo e-reader gets the EPUBs of a
  collection as KEPUB (kepubify is in the image), and reading positions go
  both ways; store purchases keep syncing through Kobo's store
  (`KOBO_STORE_PROXY`). Setup for KOReader, OPDS apps and Kobo is in
  docs/clients.md.
- Reading positions say what kind of locator they are, and KOReader,
  Kobo, OPDS apps and the web reader all report into the reading journal,
  where the newest position wins (KOSync used to keep the furthest one).
  Old journal entries are thinned to one a day after
  `READING_JOURNAL_DAYS` (90).
- A Statistik page: books finished per month, the days you read, streaks
  and pages.
- Smart collections can match what you read: unread, reading or finished,
  followed series, and the next unread book of each series; and on title,
  series, publisher and year. Rules can be negated (`not`).
- Reading lists in and out as CBL files: a collection exports in its order
  with Comic Vine ids, and an imported list becomes a collection of the
  books that are here, with the ones that are missing. A manual
  collection's order can be dragged.
- Passkeys: log in without a password, or use one as the second step.
- Two-step login with an authenticator app, with ten one-time recovery
  codes. Admins can reset a user's two-step login and passkeys, also from
  the command line (`reset-two-factor`).
- One-time sign-in links an admin makes for a user, who chooses their own
  password; this is how v1's Authentik-only users get one.
- Linking a Kodex account to the OpenID Connect provider, and unlinking it;
  `OIDC_CREATE_USERS=false` lets in only linked accounts.
- Matching engine (`kodex.matching`). Books are grouped into series from
  file and folder names and embedded metadata without any network access;
  a changed grouping becomes a proposal in the review queue instead of a
  silent move, and moved files keep their identity through their content
  hash. Series are then matched against Comic Vine, Metron, MangaDex,
  AniList, MangaUpdates, Open Library, Google Books and Hardcover: ids
  already in the files are used first, otherwise candidates are scored on
  title, issue coverage, year, publisher, page counts and covers (pHash).
  Only clear matches backed by at least two independent signals are
  applied automatically; everything else goes to the review queue.
  Thresholds and weights live in `matching.toml`.
- Review queue (Admin → Granskning) with candidates, manual search, "no
  match", regroup proposals, bulk actions and undo for every decision.
  Series can be split and merged, and books moved between series; fields a
  person has set are locked against automatic changes.
- E-books are identified by an ISBN in the book first: in the OPF, or, for
  a PDF, printed on its first pages. A PDF's own title and authors are read
  from its document properties, leaving out what authoring tools leave
  behind there. File names with the words run together
  (`riversandriverboats.pdf`) count as the title they spell.
- Manga numbered by volume are compared with the volumes a series'
  chapters are collected in at MangaDex.
- Collected editions are matched to collected runs: a comic without a
  number and with more than 100 pages counts as one, a thick "Book 2" is
  volume 2, and a volume's own title ("Harbour Watch v00 - Stormfront!") and named
  editions ("Compendium", "Omnibus") are searched too. Their covers are
  compared as well, also when the trade dress differs from the issue
  cover the artwork comes from (OpenCV keypoint matching), and a run with
  the very same cover is preferred over one that only shares the artwork.
- A content id per book, a hash over its pages that writing metadata into
  the file or converting a CBR to a CBZ doesn't change; moved and converted
  files keep their book (progress, collections) by it. Every KOReader
  document id a file has had stays mapped to its book, so devices holding
  an older copy keep syncing.
- Duplicates: books with the same pages are marked as copies of the
  oldest one after every scan, and books with the same number and nearly
  the same cover in different files are listed for review
  (`GET /library/duplicates`).
- Libraries can be read-only (no uploads, sorting moves, write-back or
  conversions) and can opt in to write-back: ComicInfo.xml into CBZ files
  (merged with the existing one, pages untouched, so a book keeps its
  identity, duplicates and KOReader sync) and series.json in Mylar3's
  format alongside Kodex's own backup (`POST
  /library/libraries/{id}/write-back`). A CBR or CB7 can be converted to
  CBZ (`POST /library/books/{id}/convert`); the original stays until it is
  deleted and shows as a duplicate meanwhile.
- Covers in three sizes (200, 400 and 1000 px, WebP), made with pyvips by
  a job after each scan from the downloaded cover or the book's own (an
  archive's front cover, an EPUB's cover image, a PDF's first page):
  `GET /books/{id}/cover?size=small|medium|large` (`thumb=true` is
  medium). A new cover or a changed file makes them again.
- Background jobs run on Procrastinate in PostgreSQL; Redis is no longer
  part of the stack. Periodic jobs (library polling for network shares,
  the weekly release check, a nightly cleanup of ended jobs) are
  deduplicated in the database however many workers run, replacing the
  scheduler thread in the api process. A job's result or error is kept for
  the admin job view (`JOB_RETENTION_DAYS`).
- Faster scans: the library's books are loaded in one query, so an
  unchanged file costs a stat, and new or changed files are read in a
  process pool (`SCAN_WORKERS`, default one per CPU). On a 2-core machine
  50 000 files scan at about 125 files/s and an unchanged rescan takes a
  few seconds. A file that fails to read no longer undoes the rest of the
  scan. Measure with `tools/bench/scan.py`.
- CB7 (7z) comics. Archives are recognised by their content, so a ".cbr"
  that is really a zip opens.
- Archive reading is bounded: entries that would unpack beyond 256 MiB or
  compress suspiciously well, and archives with more than 20 000 entries,
  are refused, and no entry is ever written under its own name.
- Translated and reprint editions (recognised by publisher, configurable
  in `matching.toml`) give way to the original in the files' language.
- Provider clients share a response cache and rate limits stored in the
  database, so several workers respect the same budget.
- File-name parser with a golden corpus, and an evaluation
  (`python -m kodex.matching.eval`) over a synthetic corpus of 624 cases in
  thirteen strata that runs as a CI gate.
- Synthetic test-library generator and pinned public-domain test EPUBs.
- CI for backend, web and a full Docker Compose smoke test.
- The web client, in Swedish and English, light or dark: home shelves,
  libraries, series (with what to read next and gaps in the numbering),
  books, search in titles and in the text, following, the release
  calendar, suggestions, collections and story arcs, requests and
  settings; for admins the review queue first, then libraries, jobs,
  import, duplicates, flagged pages, missing files, users, integrations
  and statistics. It installs as an app and its shell works offline.
- Readers: comics and manga page by page, as spreads, continuous or as a
  webtoon, right to left, with filters, trimmed margins, keys, taps and
  swipes; PDF with pdf.js; EPUB with foliate-js, with search in the book.
  Pages come as WebP at the screen's width (`?max_width=`, `?trim=true`).
- A reading journal: every position each device reports is kept, the
  newest wins, and a reader offers a newer position from another device.
- Personal API keys for apps, OPDS readers, KOReader sync and Kobo,
  shown once; roles (admin, user, guest); user management; throttled
  password logins.
- `MATCHING_PROVIDERS` picks the metadata sources.
- The page is sent with a Content Security Policy, so scripts in books
  don't run.

### Security

- Authenticator secrets are encrypted at rest with `SECRET_KEY`; those
  already stored are encrypted by the next migration.
- Cover and metadata fetches refuse addresses on the server's own machine
  and network, also after a redirect (SSRF).
- Uploads are written to disk as they arrive, not held in memory.
- Responses carry `X-Content-Type-Options`, `Referrer-Policy` and
  `X-Frame-Options`.

### Fixed

- A page of a library's series no longer builds every series in the
  library: with 50 000 books it took 375 ms, now 67 ms.

- Pages are in natural order ("2.jpg" before "10.jpg"), and two pages with
  the same file name in different folders of an archive no longer show as
  the same page.
- A library's path must lie inside the libraries root.
- A skipped item in the review queue can be undone.
- Uploading into a library folder the server may not write to says so
  (409) instead of failing with a server error.
- Automatic enrichment no longer changes which Comic Vine issue a book is
  linked to for a series the matching engine has matched; it only fills in
  missing details.

[Unreleased]: https://github.com/Demacish/kodex/compare/v2.3.2...HEAD
[2.3.2]: https://github.com/Demacish/kodex/compare/v2.3.1...v2.3.2
[2.3.1]: https://github.com/Demacish/kodex/compare/v2.3.0...v2.3.1
[2.3.0]: https://github.com/Demacish/kodex/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/Demacish/kodex/compare/v2.1.2...v2.2.0
[2.1.2]: https://github.com/Demacish/kodex/compare/v2.1.1...v2.1.2
[2.1.1]: https://github.com/Demacish/kodex/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/Demacish/kodex/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/Demacish/kodex/releases/tag/v2.0.0
