# Project Context

> Single source of truth for any contributor (human or AI) working on PlayCache.
> Captures what the project is, how it's structured, and the conventions to follow.

## 1. What this project is

**PlayCache** is a cross-platform desktop application (PySide6 GUI) for
**Windows and Linux** that scans a drive or folder of installed games, fetches
metadata from free online services (RAWG primary, TheGamesDB fallback + merge
step), and catalogues them into a local SQLite database. The data model and
Excel export follow a 6-column reference layout (GAME NAME, PLATFORM,
GOG / STEAM, USER RATING, GAME TYPE, SHORT DESCRIPTION).

Development was led by **Stavros Antoniou** with the assistance of AI tools
(Claude and GLM-5.2 via the OpenCode CLI). All code, tests, and docs were
produced in collaboration with AI assistants and reviewed by the author.

### Primary user workflow
1. Launch `python run.pyw` → the GUI opens **maximized** (stdout/stderr
   redirected to `playcache.log`). App icon shows in the window title bar,
   taskbar, and Alt-Tab (Windows AppUserModelID set to `PlayCache.App`). The
   games table is **sorted alphabetically by name (case-insensitive)** on
   startup.
2. Click **Scan Drive…** → pick a drive/folder → options (rescan, only-missing,
   recursive, dry-run, filter, limit) → **Start Scan**. Or click **Add Game…**
   (Ctrl+N) to manually add a game by name without a folder on disk.
3. Background thread scans folders, calls APIs, upserts to SQLite; live progress
   shown in the scan dialog and the status bar. The status bar also shows the
   TheGamesDB monthly quota (e.g. `TGDB: 890/1000`) and RAWG call count
   (e.g. `RAWG: 42 calls`) in the status bar after the first API call.
4. Browse the sortable/filterable games table — columns auto-fit to content
   (Excel-style); select multiple rows with Ctrl/Shift. Filter the view with
   the left panel: Search (name substring), Store (data-driven), Platform
   (data-driven: PC, PC (Linux), SWITCH, PS2, ANDROID, ...), Status, and
   Genre (every genre found in the Type column; a game with joined genres
   like "Action / RPG" matches both). The table uses a
   **dark slate theme** with subtle zebra striping and an indigo selection
   state. The Status column renders as a **colored badge** (green=ok,
   amber=not_found, red=error, blue=pending) with smart contrast text chosen
   by WCAG luminance. The Source column gets a subtle accent color (indigo for
   TGDB, sky for RAWG). Right-click for context-aware actions (Re-fetch N
   games, Delete N games). Click a row to see cover image + full metadata in
   the detail panel. Edit fields inline — edits persist as *manual overrides*
   that survive rescans. Click **Find Duplicates…** (Ctrl+D) to fuzzy-match
   similar games on the same platform and bulk-remove the redundant copies
   (copies on different platforms are never offered as duplicates).
5. Click **Stats** for a polished overview: metric cards (total, with metadata,
   with cover art, with release date, with ESRB, with Metacritic, manually
   edited) and bar charts (by status, source, platform, store, ESRB, disk,
   release year). Status bars are color-coded (green=ok, amber=not_found,
   red=error). The "By disk" chart shows **volume labels** (e.g. "TOSHIBA 2TB")
   instead of drive letters. In-bar text color is chosen automatically via WCAG
   luminance (white on dark fills, dark slate on light fills).
6. Export to Excel anytime. Or **Backup…** (Ctrl+B) to save everything in
   one `.zip` (catalog, manual edits, every cover image, non-secret
   settings; missing covers are downloaded first), and **Restore…** (Ctrl+I)
   to import one — merge (upsert by `folder_path`) or replace-all. A restore
   on another PC needs no network: covers come from the zip, and each game
   is relinked to the drive that now carries its volume.
7. Click **About** in the toolbar for app info and copyright notice. The status
   bar also shows a permanent "© 2026 Stavros Antoniou" label.

### Non-goals (intentionally out of scope)
- No cloud sync, no accounts, no telemetry.
- No launcher / install / play functionality — cataloguing only.
- No auto-update of game binaries; folders on disk are never modified.
- Not a web app or a CLI tool (the CLI was removed in favour of GUI-only).

## 2. Tech stack

| Layer | Choice | Notes |
|-------|--------|-------|
| Language | Python 3.12+ | Uses `from __future__ import annotations` for PEP 604 unions |
| GUI framework | PySide6 6.11 (LGPL) | Qt's model/view architecture, signals/slots, QThread. Cross-platform (Windows + Linux). |
| GUI theme | Hand-rolled QSS in `playcache/gui/theme.py` | Centralized slate-based dark palette; smart text color via WCAG luminance |
| Storage | SQLite (stdlib `sqlite3`) | Single-file DB; `v_excel` view mirrors the xlsx layout |
| HTTP | `requests` | Synchronous calls; runs inside background threads |
| Excel export | `openpyxl` | Matches the 6-column reference Excel layout |
| Backup format | zip (`catalog.json` + `covers/`), or gzip JSON (`.json.gz`, catalog only) | stdlib `zipfile` / `gzip` + `json`; versioned envelope (v2) |
| Fuzzy matching | stdlib `difflib.SequenceMatcher` | No extra deps |
| Image loading | `QNetworkAccessManager` | Async, non-blocking, disk-cached |
| Icon generation | `QPainter` + `Pillow` | Multi-resolution `.ico` (16–256px) |
| Testing | `pytest` | 553 tests, all use mocked API responses (no network) |
| Linting | `ruff` | All source + tests are ruff-clean |

### Runtime dependencies (`requirements.txt`)
```
requests>=2.28
openpyxl>=3.0
PySide6>=6.5
```
No other third-party packages. SQLite, `difflib`, `json`, `configparser`,
`hashlib`, `unicodedata`, `re`, `pathlib` are all stdlib.

## 3. Repository layout

```
PlayCache/
├── run.pyw                     # GUI entry point — launches QApplication maximized (no console)
├── run.py                     # Console entry point (same app, stdout visible, maximized)
├── requirements.txt
├── playcache.spec               # PyInstaller build spec (portable releases)
├── config.example.ini          # Copy to config.ini and fill in API keys
├── README.md                   # User-facing docs
├── PROJECT_CONTEXT.md          # ← this file
├── ROADMAP.md                  # planned work
├── scripts/                    # Developer utilities
│   ├── make_icon.py           # Regenerate app icon (.png + .ico)
│   └── make_shortcut.py       # Create Windows desktop shortcut
├── playcache/                  # The library (importable package)
│   ├── __init__.py             # version = "1.10.0"
│   ├── models.py              # GameRecord dataclass + computed disk/release props
│   ├── config.py              # Config loader: ini + env vars
│   ├── db.py                  # SQLite schema, upsert, overrides, stats
│   ├── folder_scanner.py      # folder classification (container / game / grouping /
│   │                          # no evidence), smart name detection, loose archives,
│   │                          # installers, dumps and APKs as entries, same-platform dedupe
│   ├── platforms.py           # PC vs console vs Android: path hints, file-name
│   │                          # system tags, ROM/APK extensions, disc-header
│   │                          # sniffing, zip member peeking
│   ├── textutils.py           # HTML strip, truncate, ratings, fuzzy match
│   ├── rawg_client.py         # RAWG API client — primary source
│   ├── thegamesdb_client.py   # TheGamesDB fallback client; genres/devs/pubs/boxart/quota
│   ├── cataloger.py           # scan → fetch → merge → upsert + conflict detection
│   ├── image_cache.py         # async Qt cover-image fetcher + disk cache
│   ├── exporter.py            # SQLite → .xlsx matching reference
│   ├── backup.py              # full backup (.zip: catalog + covers + settings),
│   │                          # .json.gz catalog-only, restore with path relinking
│   ├── volumes.py             # volume serial / filesystem UUID + path inside the
│   │                          # volume; current roots; drive-letter-independent paths
│   ├── covers.py              # cover cache file names, missing-cover list, downloads
│   ├── assets/                # App icon resources
│   │   ├── app.ico            # multi-resolution (16–256px) Windows icon
│   │   └── app.png            # 256px PNG (reference / Linux)
│   └── gui/                   # PySide6 GUI package
│       ├── __init__.py        # exports MainWindow
│       ├── theme.py           # centralized dark palette + DARK_QSS + contrast_text()
│       ├── qtutils.py         # Qt helpers (worker_is_running guards dead QThread refs)
│       ├── item_delegate.py    # GamesItemDelegate — status badges + source accents
│       ├── table_model.py     # QAbstractTableModel (fieldEdited signal)
│       ├── scan_dialog.py     # scan config + ScanWorker QThread + conflict prompt
│       ├── detail_panel.py    # cover + YouTube search + metadata + edits
│       ├── settings_dialog.py # API keys / scan params editor (atomic write)
│       ├── stats_dialog.py    # polished stats overview: cards + bar charts (data-driven)
│       ├── about_dialog.py    # About dialog: app icon, version, copyright
│       ├── duplicates_dialog.py # fuzzy duplicate finder + resolver
│       └── main_window.py     # toolbar, filters, table, proxy, status bar
└── tests/                     # pytest suite
    ├── conftest.py                   # QT_QPA_PLATFORM=offscreen + session qapp fixture + autouse fixture that closes/deletes top-level widgets after every test
    ├── test_textutils.py             # 44 tests (colon rule, scrub_query, ratings, truncate)
    ├── test_folder_scanner.py        # 189 tests (smart detection, archives, installers, category folders, dedupe, platform variants, archive-name platforms)
    ├── test_platforms.py             # 82 tests (path hints, name hints, extensions, disc headers, zip peeking, combine/resolve)
    ├── test_platform_duplicates.py   # 12 tests (platform-aware purge / Find Duplicates / conflicts / TGDB, Platform filter)
    ├── test_db.py                    # 21 tests (upsert_many atomicity + NOCASE view + int coercion)
    ├── test_cataloger_integration.py # 5 end-to-end tests (mocked APIs + merge)
    ├── test_cataloger_behavior.py    # 10 tests (cancel sentinel, only_missing, provider, rescan seeding)
    ├── test_cataloger_conflicts.py   # 6 tests (new/old/both + override migration + no re-prompt)
    ├── test_rawg_client.py           # 11 tests (retry, Retry-After, fallbacks, key scrubbing)
    ├── test_thegamesdb_client.py     # 15 tests (quota capture incl. 403, null fields, includes)
    ├── test_models_disk.py           # 7 tests (Linux mount walk, octal escapes, cached disk)
    ├── test_manual_overrides.py      # 10 tests + schema migration
    ├── test_item_delegate.py         # 16 tests — paint regression + badge geometry
    ├── test_close_after_scan.py      # 4 tests — Close works after a finished scan (dead QThread refs)
    ├── test_main_window_fixes.py     # 21 tests — refetch worker races, busy guards, store + genre filters
    ├── test_scan_dialog_reject.py    # 6 tests — Escape/X routed through the cancel guard
    ├── test_detail_panel_fixes.py     # 9 tests — website scheme, save re-resolution, no-cover
    ├── test_settings_env_key.py      # 4 tests — env-sourced API keys never written to ini
    ├── test_stats_grid.py            # 3 tests — chart grid overlap regression
    ├── test_post_scan_purge.py       # 9 tests — exact-duplicate purge after scan
    ├── test_backup.py                # 20 tests (atomic write, replace_all atomicity, row validation)
    ├── test_portable_backup.py       # 31 tests (zip with covers/settings, v1 import, volume relink on restore and rescan, cover downloads, settings restore)
    ├── test_exporter.py              # 10 tests (atomic save, formula injection sanitization)
    ├── test_entry_points.py          # 2 smoke tests (run.py / run.pyw --version)
    └── test_image_cache.py           # 6 tests (scheme rejection, cache robustness)
```

**Total**: ~8,840 LOC source + ~6,740 LOC tests = ~15,580 LOC (plus `run.pyw` / `run.py`).

## 4. Architecture at a glance

```
┌─────────────────────────────────────────────────────────────┐
│                        run.pyw (GUI, maximized)              │
├─────────────────────────────────────────────────────────────┤
│  playcache/gui/                                            │
│    MainWindow ──► GamesTableModel ◄── GamesProxyModel       │
│      │              ▲                  (sort: case-insensitive│
│      │              │ set_records()      Game col by default) │
│      │              │ columns: Game, Platform, Store, Disk,  │
│      │              │   Released, Rating, ESRB, Type,         │
│      │              │   Source, Status                        │
│      │              │   (auto-fit; GamesItemDelegate renders  │
│      │              │    Status as colored badge + Source as  │
│      │              │    accent text)                         │
│      ▼              │                                        │
│    ScanWorker ──► Cataloger ──► Database.upsert() ──┐       │
│      (QThread)     │                                 │       │
│      AddGame… ─────┤ uses                             │       │
│      FindDups… ───► DuplicatesDialog (fuzzy match)   │       │
│      QuotaWorker ─►│                                 │       │
│      (startup)     ├─► RAWGClient      (primary)      │       │
│                    │     • genres/devs/pubs/stores    │       │
│                    │     • rating/metacritic/website  │       │
│                    │     • background_image → cover   │       │
│                    └─► TheGamesDBClient (fallback)     │       │
│                    │   + _merge_from_tgdb() fills      │       │
│                    │     esrb_rating/thegamesdb_id     │       │
│                    │     after RAWG succeeds            │       │
│                    │                                   │       │
│    theme.py ──► DARK_QSS (centralized palette)       │       │
│    item_delegate.py ─► GamesItemDelegate              │       │
│                                                         ▼     │
│                                                  SQLite games  │
│                    FolderScanner ─────────────►  table + v_excel view
│                      (drives, containers,           │           │
│                       smart name detection,          │           │
│                       conflict detection)            │           │
│                                                     ▼           │
│                  ImageCache ──► QNetworkAccessManager ──► covers/ │
│    backup.py ──► export_backup / import_backup (.zip / .json.gz) │
└─────────────────────────────────────────────────────────────────┘
```

### Data flow
1. **Scan** (`scan_games`): walks the drive, skips Windows/Linux system
   folders, descends library containers (`steamapps/common`, `GOG Games`,
   `Epic Games`) and classifies every other folder (`_classify`):
   * **game** - a real game binary / GOG or Steam metadata at the top; or a
     downloaded package (repack parts, bare `setup.exe`, scene `.nfo`+ISO,
     cue/bin, one multi-part set); or loose files that all belong to the
     folder's title (one GOG product incl. DLC/goodies, `Red Alert 2.7z` +
     `Red Alert II Portable.zip`); or install-step subfolders sharing one GOG
     build ID (`1-Install Base/`, `3-Ann Upd/`);
   * **grouping** - holds at least one subfolder with game evidence under a
     different title (`000Kidz/`, `1-FPS/`, `1-PORTS/` with a single game),
     or loose files for several products (`Steamworld/` with three
     installers, `Metal Slug/` with numbered sequels): descended, and its
     loose archives/installers/dumps/APKs become entries one by one;
   * **skip** - no game evidence within 3 levels (empty folders, music,
     documents). Extras folders (`DLC`, `Bonus`, `MD5`, `Crack`, `Redist`,
     `Patch`, `Soundtrack`, ...), content folders (`bin`, `Engine`,
     `*_Data`, `Disc 1`) and platform-named folders (`PC`, `Mobile`,
     `Steam release`) are always part of their parent game.
   Each entry gets a **platform** (`platforms.py`): file content first
   (ROM/APK extensions, GameCube/Wii/Saturn/Dreamcast/Xbox headers, ISO9660
   system IDs incl. PS1/PS2/PSP/PS3, zip member lists), then the nearest
   folder name that names a system (`PS2`, `Nintendo GameCube`, `[Switch]`,
   `1-Linux Games`, `1-PORTS`, `EMU Redump` -> `CONSOLE`), else `PC`. The
   entry's own file or folder name is read too (`name_hint`): an upper-case
   system prefix (`GAMECUBE Super Mario Sunshine.7z`), a scene platform tag
   (`Super.Mario.Odyssey.NSW-GRP.rar`) or a PC build word (`Windows`, `x64`,
   `Win64`, `PC`); a console named there loses to a ports/mods folder above
   it (`1-RECOMPILATIONS/N64 Zelda.7z` is a PC port), and the tags are
   stripped from the title. Strong
   PC content (executables, repack parts) beats a console folder name. A
   game folder that also holds a build for another platform (GOG Linux
   `.sh` next to a Windows installer, an `.apk`, a console dump) yields one
   extra entry per platform (`_variant_entries`). Finally **dedupe**
   (`dedupe_games`) collapses entries with the same title key on the same
   platform: installed folder > game folder > loose installer > archive/dump
   > variant, then known store, then shorter path. Different platforms are
   always kept. Names are **smart-detected** via authoritative metadata
   first, then evidence scoring over every remaining signal:
   1. Steam `appmanifest_*.acf` manifest (matched by `installdir`)
   2. GOG `goggame-*.info` JSON metadata
   3. **Evidence scoring** (`_best_name_from_evidence`): candidates are
      collected from installer filenames (`Hollow Knight-Setup.exe`,
      `doom_eternal_installer.exe`, `DoomEternalSetup.exe` — source-group
      tags stripped), PE VERSIONINFO
      `ProductName`/`FileDescription` of the ≤3 largest executables
      (Windows-only via ctypes `version.dll`; rescues bare `setup.exe`
      installers and generic `game.exe` binaries), the cleaned folder name,
      plain exe stems (≥1MB), and the parent folder name (only when the
      folder name itself is junk). Each candidate scores
      `weight × title-quality` (+0.10 when two sources agree); executables
      are searched one subfolder level deeper when the top level is empty
      (multi-disc layouts). Weights: installer 0.90, folder name typed by
      a person 0.88 (machine-style `name_with_underscores` 0.60), main GOG
      `setup_*` installer 0.85 (largest installer set, patch/DLC installers
      ignored), PE product 0.75, PE description 0.70, stem 0.55, parent
      0.40. A near-identical candidate with better spelling or spacing
      replaces the winner (`Soulreaver` -> `Soul Reaver`, typo fixes).
   4. **Game archives** (`.zip`/`.7z`/`.rar`/`.iso`) are catalogued as games
      in their own right: the title is parsed from the archive filename
      (`Hollow.Knight.v1.0.231.32-bit.(48932).zip` → `Hollow Knight`), with
      URL prefixes (`downloads.example.com-…`), source-group tags (kept
      encoded in `SOURCE_TAGS`), dotted versions and `(id)`
      tags stripped. Multi-part RARs yield only `part1`. Resolution rules
      when a folder contains archives but no game executables:
      * an archive whose squashed name equals the folder's squashed name
        (tagged releases: `Fifa.19-<tag>/` + `<tag>-fifa19.iso`) → the **folder**
        is the game, the archive is skipped;
      * exactly one multi-part volume set (`SPFL26.part01+.rar`) → the
        **folder** is the game, all archives (incl. side rar files) skipped;
      * otherwise the archives are yielded as entries **and** subfolders are
        still descended (meta folders like `Garten Of Ban Ban/` mixing
        loose archives and per-game subfolders work).
      Disc-dump region/revision tags — `(USA)`, `(Europe)`, `(Rev 2)`,
      `(En,Fr,De,Es,It)` — are stripped from folder and archive names.
   Then detects store + platform. If a game is found that already exists in the
   DB on a **different disk** with the **same platform**, a conflict handler
   prompts the user to choose which copy to keep (new / old / both).
   After the scan dialog closes, `MainWindow` runs
   `Database.purge_exact_duplicates()` — rows sharing an exact
   (case-insensitive) `game_name` and platform are removed, keeping the most complete
   copy (fetch_status ok → most populated fields incl. manual overrides →
   newest `updated_at`); never removes every copy of a game.
2. **Fetch** (`Cataloger._fetch`): tries RAWG first; on no-confident-match
   or error, falls back to TheGamesDB. Fuzzy `SequenceMatcher` picks the best
   result above `fuzzy_threshold` (default 60). Retries 429/5xx with backoff.
3. **Merge** (`Cataloger._merge_from_tgdb`): when RAWG succeeds, TheGamesDB is
   *also* queried to fill fields RAWG lacks — `esrb_rating` (ESRB text like
   "T - Teen"), `thegamesdb_id`, and `cover_url` if still empty. Only empty
   fields are filled; RAWG-sourced data is never overwritten. Skipped silently
   if TheGamesDB is unavailable. RAWG's numeric `user_rating` (rating ×2 → /10),
   `metacritic_score`, and `website` are always populated by the primary fetch.
4. **Overrides** (`Cataloger._apply_overrides`): after fetch + merge, the
   cataloger re-applies the game's `manual_overrides` map so user edits are
   never overwritten by fresh API data.
5. **Persist** (`Database.upsert`): SQLite `INSERT ... ON CONFLICT(folder_path)
   DO UPDATE`; the `v_excel` view reproduces the 6-column reference Excel layout
   columns for export.

## 5. Data model

### `GameRecord` dataclass (`models.py`) — the canonical record

| Field | Type | Notes |
|-------|------|-------|
| `folder_name`, `folder_path` | `str` | From filesystem; `folder_path` is the unique key |
| `game_name` | `str` | Cleaned for search; replaced with API title on match |
| `platform` | `str` | `"PC"` (default), `"PC (Linux)"`, `"PC (Fan Port)"`, `"PC (Mod)"` |
| `store` | `str` | `"Steam"`, `"GOG"`, `"Epic"`, `"GOG / Steam"`, `"Other"` |
| `user_rating` | `str` | `"9/10"`, `"8.5/10"` — API rating normalised to /10 |
| `esrb_rating` | `str` | ESRB text from TheGamesDB (e.g. `"T - Teen"`, `"E - Everyone"`) |
| `game_type` | `str` | Genres joined with `" / "` (e.g. `"Action / RPG"`) |
| `short_description` | `str` | HTML-stripped, truncated to 320 chars |
| `rawg_id`, `rawg_slug` | `int?`, `str?` | RAWG identifiers for re-fetch |
| `thegamesdb_id` | `int?` | TheGamesDB identifier for re-fetch |
| `release_date` | `str?` | ISO date (`YYYY-MM-DD`) |
| `developer`, `publisher` | `str` | From API |
| `metacritic_score` | `int?` | RAWG's Metacritic score (merge step) |
| `cover_url` | `str?` | Background image URL (RAWG) |
| `website` | `str?` | Official site |
| `data_source` | `str` | `"thegamesdb"`, `"rawg"`, `""` |
| `fetch_status` | `str` | `"ok"`, `"not_found"`, `"error"`, `"skipped"`, `"pending"` |
| `fetch_message` | `str` | Error / debug context |
| `manual_overrides` | `str` | JSON: `{"user_rating": "10/10", ...}` |
| `volume_id` | `str` | Volume serial (Windows) / filesystem UUID (Linux), normalised; `""` for manual entries, network shares, rows not rescanned since v1.10.0 |
| `volume_path` | `str` | Path inside that volume, `/`-separated (e.g. `1-RPG/Doom`) |

**Computed properties** (not stored in DB — derived from other fields):

| Property | Type | Notes |
|----------|------|-------|
| `disk` | `str` | Volume label + drive letter from `folder_path` (e.g. `"TOSHIBA 2TB (D:)"`). Uses the Windows API (`GetVolumeInformationW`) with caching. Returns `"Manual"` for manually-added games (`/manual/…` paths). |
| `release_date_display` | `str` | `release_date` reformatted as DD-MM-YYYY (Greek regional format). Handles partial dates: `2023-05` → `??-05-2023`, `2023` → `2023`. Returns `""` if unknown. |

### SQLite schema (`db.py`)

- **Table `games`**: 26 columns. `folder_path` is `UNIQUE` (upsert key).
  `manual_overrides`, `esrb_rating`, `volume_id`, `volume_path` are
  `TEXT NOT NULL DEFAULT ''`. `created_at` / `updated_at` timestamps.
- **Indexes**: `game_name`, `fetch_status`, `store`, `volume_id`.
- **View `v_excel`**: reproduces the 6 Excel columns exactly, ordered by name.
- **Migration**: `_migrate()` adds new columns to pre-existing DBs — currently
  handles `manual_overrides`, `esrb_rating`, `volume_id` and `volume_path`
  additions (all `NOT NULL DEFAULT ''` so old rows get empty strings, not
  NULL) and creates the `volume_id` index.
- **Editable columns** (`EDITABLE_COLUMNS`): `game_name`, `platform`, `store`,
  `user_rating`, `game_type`, `short_description`, `release_date`, `developer`,
  `publisher`, `website`. Everything else is read-only in the GUI.

## 6. Configuration

`Config.load()` (`config.py`) reads from (in priority order):
1. Environment variables: `RAWG_API_KEY`, `THEGAMESDB_API_KEY`, and
   `PLAYCACHE_<SECTION>_<KEY>` for any config value.
2. `config.ini` in the working directory (or `~/.playcache/config.ini`).
3. `config.example.ini` as a reference template.

Key settings: `db_path`, `request_delay` (0.3s), `request_timeout` (20s),
`max_retries` (3), `fuzzy_threshold` (60), `description_max_chars` (320),
`skip_folders` (Windows system folders).

**API keys** (in `[rawg]` and `[thegamesdb]` sections of `config.ini`):
- RAWG — https://rawg.io/ (free, 20k req/month, renews monthly; requires a free
  account to get an API key). Required — this is the
  primary data source. Key goes in `[rawg] api_key`. The client tracks request
  count per session (shown in the status bar as `RAWG: N calls`). RAWG's API
  does **not** return rate-limit data in responses, so the true remaining quota
  is only visible on the RAWG dashboard.
- TheGamesDB — https://thegamesdb.net/ (free, 1000 req/month, renews monthly;
  requires a free account to get an API key).
  Optional but **recommended** — fills `esrb_rating` and `thegamesdb_id` in the
  merge step after RAWG succeeds, and serves as the fallback when RAWG has no
  match. Key goes in `[thegamesdb] api_key`. The API returns
  `remaining_monthly_allowance`, `extra_allowance`, and
  `allowance_refresh_timer` with each response, which the client captures and
  the status bar displays (e.g. `TGDB: 890/1000`).

## 7. Key conventions

- **No comments in code** unless explicitly requested by the user. (Module
  docstrings and section dividers are OK; inline `# ...` comments are not added.)
- **Type hints** everywhere; `from __future__ import annotations` at the top of
  every module so `X | None` syntax works on Python 3.9+.
- **Dataclasses** for value objects (`GameRecord`, `ScannedFolder`, `Config`).
- **Context manager** for DB connections (`Database.connect()`) — always commits
  on success, rolls back on exception, closes in `finally`.
- **Background threads** for any blocking work (scans, refetch-all). Qt signals
  carry progress back to the UI; never touch widgets directly from a worker.
- **Mocked APIs in tests** — no network calls. Each API client has a fake
  substitute returning canned JSON matching the documented response shape.
- **Defensive parsing** of API JSON — use `.get()` with defaults; tolerate
  missing keys (the fake test clients prove this works with sparse data).
- **Dark theme is centralized** — all colors live in `playcache/gui/theme.py`.
  Never hardcode hex colors in dialogs/widgets; import from `theme.py` so the
  palette stays consistent. `contrast_text(bg_hex)` picks white or dark slate
  text based on WCAG luminance — use it for any text rendered on a colored fill.
- **Version single source of truth** — `playcache/__init__.py::__version__`
  is the only place the version is hardcoded. `pyproject.toml` reads it
  dynamically (`tool.setuptools.dynamic.version`). The window title
  (`PlayCache X.Y.Z`), the status bar permanent label (`vX.Y.Z`), the About
  dialog, the `--version` CLI flag, and the backup envelope all reference
  `__version__`. The release workflow stamps the version from the git tag
  during the build (doesn't commit it).
- **Lint**: `ruff check playcache/ tests/ run.py run.pyw` must pass.
- **Tests**: `python -m pytest tests/ -q` must pass (currently 548 passing,
  1 platform-gated skip on Windows for a Linux-only `.sh` installer test).
- **Platform labels** live in `playcache/platforms.py` (`ALL_PLATFORMS`).
  PC variants keep the reference-sheet spelling (`PC`, `PC (Linux)`,
  `PC (Fan Port)`, `PC (Mod)`); consoles are upper-case short names
  (`SWITCH`, `PS2`, `GAMECUBE`, ...); `CONSOLE` means "a console, system
  unknown". Use the constants, not string literals, in new code.
- **Scanner fixtures need game files** — the scanner never catalogues a
  folder without game evidence, so tests create at least one file
  (`game.exe`, an installer, an archive) in every fixture game folder.
- **No emojis** in source, docs, or UI strings unless explicitly requested.
- **No `print()` in library code** — use `logging` (`log = logging.getLogger(__name__)`).
  `run.pyw` redirects stdout/stderr to `playcache.log`; `run.py` (console entry)
  and smoke tests may `print` for user output.
- **Commits follow AGENTS.md** — update PROJECT_CONTEXT.md + ROADMAP.md, pass
  pytest + ruff, commit with a concise imperative message, push to `origin/main`,
  and verify the GitHub Actions run is green.

## 8. Build / run / test commands

```powershell
# Install dependencies
python -m pip install -r requirements.txt

# Configure (one-time)
Copy-Item config.example.ini config.ini
notepad config.ini        # paste RAWG API key; TGDB key optional but recommended

# Run the GUI (no console window; output goes to playcache.log)
python run.pyw

# Run the GUI (console visible — useful for debugging)
python run.py

# Run the test suite (no network required)
python -m pytest tests/ -q

# Lint
ruff check playcache/ tests/ run.py run.pyw scripts/

# Regenerate the app icon (requires PyQt/PySide6 + Pillow)
python scripts/make_icon.py

# Create a desktop shortcut (Windows; requires pywin32)
python scripts/make_shortcut.py

# Headless GUI smoke test (CI-friendly)
$env:QT_QPA_PLATFORM='offscreen'
python run.pyw

# Backup/restore the catalog programmatically (also available via toolbar)
python -c "from playcache.config import Config; from playcache.db import Database; from playcache.backup import export_backup; c=Config(); export_backup(Database(c.db_path), 'backup.zip', covers_dir='covers')"
python -c "from playcache.config import Config; from playcache.db import Database; from playcache.backup import import_backup; c=Config(); print(import_backup(Database(c.db_path), 'backup.zip', covers_dir='covers'))"

# Build a portable release locally (requires: pip install pyinstaller)
pyinstaller playcache.spec --noconfirm
# Windows: dist/PlayCache/PlayCache.exe
# Linux:   dist/PlayCache/PlayCache

# Create a GitHub release (triggers CI build of Windows zip + Linux AppImage)
git tag v1.0.0
git push --tags
```

## 9. Known limitations & gotchas

- **Drive-letter-independent catalog (2026-11-26, v1.10.0)** — every row
  stores `volume_id` (Windows volume serial; Linux filesystem UUID, NTFS and
  FAT/exFAT UUIDs reduced to their last 8 hex digits so the same disk gets
  the same ID on both systems) and `volume_path` (path inside the volume).
  A scan that finds an unknown path first looks for a row with the same
  volume + inner path and **moves** it (`Cataloger._relink`, summary key
  `relinked`) - no fetch, data and overrides kept. Restore re-points rows
  whose folder is missing at `volumes.current_roots()`; rows without a
  volume ID (v1 backups) fall back to "same path on exactly one other drive
  letter". Rows of a disconnected disk are never touched: matching is by
  volume ID, not by "path missing". Older rows get their volume ID on the
  next scan or backup while their folder exists. Network shares (UNC) have
  no volume ID. Linux ext4 UUIDs cannot match a Windows serial (Windows
  cannot read ext4 anyway). Folders moved to a different place *inside*
  the same disk are not relinked (only drive letter / mount changes).
- **Full backups (2026-11-26, v1.10.0)** — the `.zip` stores covers
  uncompressed (`ZIP_STORED`, already compressed images); the GUI downloads
  covers that were never displayed before writing it (progress dialog,
  "Skip" keeps the rest). Restore only extracts `covers/<name>` where
  `<name>` is computed from a catalog `cover_url`, so crafted member names
  cannot write elsewhere; each cover is capped at 32 MB and `catalog.json`
  at 512 MB. Settings restore writes only `[catalog]` tunables and
  `skip_folders` (validated types/ranges); API keys and `db_path` are never
  exported or overwritten.

- **Platform detection (2026-11-26, v1.9.0)** — `platforms.py` decides PC
  vs console vs Android per entry. Content verdicts come from extensions
  (`.nsp`/`.xci` -> `SWITCH`, `.nup` -> `SWITCH 2`, `.sfc` -> `SNES`, `.apk` -> `ANDROID`, `.chd` ->
  `CONSOLE`, ...), disc headers read from the first ~40 KB (plus a few
  seeks for Xbox and PS2 `SYSTEM.CNF`), and zip member names (no
  extraction). `.7z`/`.rar` contents are never read: their platform comes
  from the archive's own name (system prefix, scene tag, `Windows`/`x64`
  build words) and then the folder names; an archive whose name says
  nothing, or an unreadable/empty one, counts as weak PC. Region tags like
  `(USA)` / `(Europe)` are deliberately not a console signal - Redump names
  PC discs the same way (`Unreal (USA) (Rev 2)`). A system prefix only
  counts in upper case (`GAMECUBE Zelda`, `PS2 God of War`), so titles like
  `Wii Sports` or `Genesis Noir` are not hints.
  Path hints use **every** folder in the absolute path, including folders
  above the scan root - a parent named `Linux`, `PS2` or `EMU` affects all
  games below it (nearest folder wins). Console words are matched as whole
  folder names (`PS2`, `PS2 Games`, `Sony PlayStation 2`, `[PS2]`), so game
  titles like `Wii Sports Club` are not hints. Generic ISO9660 images
  without a console signature are treated as PC. TheGamesDB no longer
  overwrites a scanner platform; it only refines empty or `CONSOLE`.
- **Folder evidence is required (2026-11-26, v1.9.0)** — folders with no
  executable, installer, repack part, archive, disc image, ROM or APK within
  3 levels are skipped. An installed game whose only binaries sit deeper
  than 3 levels would be missed (none seen in practice).
- **Dedupe is title-key based** — `_title_key` ignores case, accents,
  punctuation, spacing, leading/trailing articles, Roman numerals
  (`II` == `2`) and edition words (`Complete/GOTY/Deluxe/Definitive ...
  Edition`); `Enhanced`, `Remastered` and `Special` editions stay distinct.
  Two different games whose keys collide on one platform keep only one
  entry; `scan_games(..., dedupe=False)` returns every entry.
- **Grouping-folder descent + loose installers (2026-09-08, v1.6.0;
  superseded by `_classify` in v1.9.0)** — real
  libraries organize games into genre buckets (`1-ARCADE/`, `1-RPG/`, …) that
  mix game subfolders with loose `setup_*.exe` / `gog_*.sh` download files.
  The scanner now:
  - recognizes library containers by SUFFIX too (`"1-GOG Games"` ends with
    `"gog games"` → container), so numbered prefixes don't hide the library;
  - classifies a folder as a **grouping folder** (`_is_grouping_folder`) when
    it has ≥1 non-support subfolder, no game binary/GOG metadata among its
    direct files, and either no files (≥2 non-support subfolders) or ≥2
    distinct installer game names — grouping folders descend UNCONDITIONALLY
    (any nesting depth) and never yield a row for themselves;
  - yields loose GOG installer files as game entries
    (`_installer_entries`): `setup_*.{exe,sh,bin}` via the setup parser
    (multi-volume `-N.bin` deduped by name; 5+ digit build IDs directly before
    the `(id)` token are stripped — shorter pure numbers are title numbers
    like "Metal Slug 4"), `gog_*.sh` via the same token rules, and other
    `*.sh` via a conservative trailing version/build/noise stripper
    (`rogue_legacy_en_1_4_0_22617.sh` → "Rogue Legacy").
  A game bundle folder (installer + `Bonus/`/`DLC/` support subdirs, ONE
  distinct installer name) is NOT a grouping folder — it stays a single game
  row. Same game via folder AND installer yields two rows; the post-scan
  exact-name purge keeps the most complete copy.
- **Second code audit pass (2026-09-08)** — ~60 findings fixed (see the
  ROADMAP decision log for the full list). New invariants to preserve:
  - Scan cancellation propagates: `except InterruptedError: raise` sits BEFORE
    the per-game `except Exception` in `Cataloger.scan_to_db` — the cancel
    sentinel must never be converted into an "error" upsert.
  - Conflict prompts fire only for genuinely NEW folder paths (the
    already-catalogued skip check runs first) — don't reorder them back.
  - Rescans seed `rawg_id`/`thegamesdb_id`/`game_name` from the existing row
    and pass `overrides` to `_fetch`.
  - API keys are scrubbed from every exception string that reaches
    `fetch_message` or the logs via `textutils.scrub_query()` — any new
    client-side error embedding must use it.
  - `ScanDialog.reject()` routes through `_on_close` (re-entrancy flag
    `self._closing`); Escape/title-bar X must never bypass the cancel guard.
  - `RefetchWorker` skips records deleted mid-run and re-reads overrides right
    before the upsert.
  - Detail-panel Save re-resolves the source row by `folder_path`
    (`GamesTableModel.row_by_folder_path`) — model rows go stale across resets.
  - Env-sourced API keys are never written to `config.ini` by Settings.
  - `v_excel` is DROP+CREATE on every `init()` and orders `COLLATE NOCASE`.
  - Backup import skips rows with non-scalar column values; Restore catches
    `(OSError, ValueError, TypeError, json.JSONDecodeError)`.
  - `GameRecord.disk` is a `cached_property` — computed once per record.
  - Still open (deferred deliberately): the startup QuotaWorker and a scan
    started in the first seconds share one TGDB client/session; conflict
    "new" doesn't seed IDs from the replaced twin row; `_squash` vs
    `_norm_key` normalization is unimplemented; grapheme-cluster-safe
    `truncate()`; `create_shortcut.bat` duplicates `scripts/make_shortcut.py`.
- **Code audit pass (2026-08-16)** — a full audit fixed 30+ bugs and improvements:
  - **Search query** no longer strips ASCII hyphens inside words (was breaking
    "Half-Life", "Counter-Strike"). Only colon/en-dash/spaced-hyphen subtitles
    are stripped. 4-digit years are preserved (was breaking "Cyberpunk 2077").
  - **GOG setup name** uses `capwords` instead of `.title()` (was producing
    "Assassin'S Creed" from apostrophes).
  - **Symlink/junction cycle protection** in the scanner (NTFS junctions could
    cause infinite recursion). Steam manifest lookups are now cached per
    steamapps dir (was O(N²) re-reading every manifest per game).
  - **Cataloger** preserves manual overrides on conflict-replace (was data
    loss), wraps each game in try/except (single-game failure no longer aborts
    the whole scan), and removed the unused `existing_same_path` parameter.
  - **Table edits** now persist to the DB via a `fieldEdited` signal (was only
    updating in-memory — edits were lost on next refresh).
  - **Scan dialog** "Descend into grouping folders" checkbox is now wired up
    (was a dead control). Thread-destroy-on-close crash fixed (detaches worker
    if it doesn't stop within 3s).
  - **Image cache** validates before caching (corrupt data no longer poisons
    the cache forever), cancels in-flight requests on `clear()`, tolerates
    disk write failures, deduplicates in-flight requests, and adds a 15s
    transfer timeout.
  - **Duplicates** safety check uses fuzzy group keys (was exact-name, which
    could wrongly block removal). Substring heuristic tightened to avoid
    "Doom"/"Doom Eternal" false positives.
  - **Settings** uses atomic write (temp file + replace) and only mutates the
    in-memory config after the file write succeeds (was leaving config
    inconsistent on write failure). Uses the actual config path from
    `Config.config_path` instead of CWD.
  - **Main window** guards against concurrent refetch workers, guards against
    swapping API clients during a running scan, cleans up workers via
    `deleteLater`, and shows a progress dialog during `_add_game` fetches.
  - **API clients** honor `Retry-After` on 429, don't retry 4xx (saves quota),
    don't cache genre load failures permanently, expose `close()` for session
    cleanup, validate `game_id` types, and fix `_platform_label` ("PC Engine"
    no longer misclassified as "PC").
  - **Release date** zero-pads day/month (was passing through unpadded values).
  - **DB schema** makes `esrb_rating NOT NULL DEFAULT ''` (was nullable in new
    DBs, contradicting migrations). `by_disk` query simplified, `by_year`
    validates digits, `_volume_label` resolved via `os.path.splitdrive`.
  - **Config** `to_int`/`to_float` no longer silently override `0` values with
    defaults.
  - **Exporter** adds Excel auto-filter and friendly `PermissionError` message
    (was raw traceback when file was open in Excel).
  - **Cross-platform tests** — `test_stats_distributions` now mocks
    `os.path.splitdrive` to simulate Windows drive letters on Linux CI;
    `export_backup` catches `OSError` (not just `PermissionError`) so
    `IsADirectoryError` on Linux also gets the friendly "may be open in
    another program" message.
  - **`run.py`** now configures logging (was dropping all diagnostics).
  - **`run.pyw`** removes redundant import and falls back to stderr when Qt is
    unavailable.
- **Deleted-QThread references (2026-09-03)** — workers wired as
  `finished -> deleteLater` have their C++ object destroyed shortly after the
  scan/refetch finishes, but the Python attribute (`ScanDialog._worker`,
  `MainWindow._refetch_worker`) kept referencing the dead wrapper. Any later
  access (dialog Close button, `_refetch_selected`, `_open_settings`,
  `closeEvent`) raised `RuntimeError: Internal C++ object already deleted`,
  which aborted the slot before `reject()` / `event.accept()` — so windows
  stopped closing after a scan. Fix: workers are now connected to a cleanup
  handler that clears the reference before `deleteLater()`, and every
  `isRunning()` guard uses `playcache/gui/qtutils.py::worker_is_running()`,
  which tolerates destroyed wrappers. Never call `isRunning()` on a worker
  reference directly — always go through `worker_is_running()`.
- **PE metadata is Windows-only** — `_read_pe_metadata` (folder_scanner.py)
  uses `ctypes.windll.version` guarded by `sys.platform == "win32"` and
  returns `{}` elsewhere; never call it from code paths that assume a result.
  Its dict keys are `product_name` / `file_description` — the evidence scorer
  and tests must use the same keys (a `fieldname`-style key mismatch makes
  the feature silently dead). Tests monkeypatch `_read_pe_metadata` so CI
  (Linux) never touches the ctypes path.
- **Post-scan purge is exact-name only** — `purge_exact_duplicates()` groups
  by `lower(game_name)` + platform (empty platform = `PC`) and never touches
  fuzzy lookalikes ("Doom" vs "Doom Eternal" stay) or other-platform copies.
  Fuzzy duplicates remain manual (Find Duplicates…, same platform only).
- **Archive titles are filename-only** — `.zip`/`.7z`/`.rar`/`.iso`/`.tar*`
  files are catalogued as games from their filename alone (only zip member
  names and disc headers are read, for the platform). Manuals, soundtracks,
  artbooks, avatars, wallpapers, cracks, patches and saves are never
  entries (`_EXTRAS_FILE_TOKENS`). Junk stems (readme/data/saves/…) are filtered by
  `_ARCHIVE_JUNK_NAMES` in `folder_scanner.py`; an archive whose parsed name
  is empty is skipped silently. When a folder holds archives and no game
  executables, resolution follows three rules: archive-name ≈ folder-name
   (squash compare) → folder wins (tagged releases); one multi-part volume
  set → folder wins, side archives skipped; else archives are yielded and
  subfolders are also descended. Archives inside a folder that also contains
  game executables are ignored (the folder is the game); multi-part RAR
  continuation volumes (`.part2+`, `.r00`) are skipped so only
  `Game.part1.rar` yields an entry. An installed game and its archived copy
  end up as two rows with the same name — the post-scan exact-name purge
  keeps the most complete copy.
- **Source-group tags are a denylist** — `NOISE_TOKENS` in
  `folder_scanner.py` merges the encoded `SOURCE_TAGS` set (stored
  base64-encoded so the repository does not advertise download-source
  names). A new tag that slips through is fixed by adding one token to the
  encoded blob. Since v1.9.0 a standalone tag word is stripped only at the
  end of a name (or when hyphen-attached / bracketed), so a title that
  contains such a word in the middle keeps it.
- **Installer name cleaning strips hyphens** — installer filenames are
  treated as search queries: `half-life-setup.exe` → `Half Life` (hyphen
  dropped). The API fuzzy match tolerates this; don't reuse
  `_clean_installer_name` for display strings.
- **Dark theme is not user-toggleable** — the app is dark-only. A light theme
  would require a parallel palette in `theme.py` and a settings toggle; not
  planned for v1.x.
- **Status column rendering is custom** — `GamesItemDelegate` paints the Status
  cell as a colored badge (bypassing the default delegate). If a new column is
  inserted before Status (col 9) or Source (col 8) in `COLUMNS`, the
  `_STATUS_COL` / `_SOURCE_COL` constants in `item_delegate.py` must be updated
  to match.
- **PySide6 6.x enum scoping** — `QStyleOptionViewItem.State_Selected` and
  `State_Alternate` were removed in PySide6 6.x (they were Qt5-era shortcuts).
  The delegate now uses `QStyle.State_Selected` (via `option.state`) and
  `QStyleOptionViewItem.ViewItemFeature.Alternate` (via `option.features`).
  Before this fix, `paint()` raised `AttributeError` on every Status/Source
  cell; the swallowed exceptions prevented the viewport from repainting after
  deletes/edits, making it look like the table never updated.
- **Default sort is alphabetical by Game** — `sortByColumn(0, AscendingOrder)`
  is applied after `setSortingEnabled(True)`. The proxy's `lessThan` for the
  Game column is case-insensitive with a stable tiebreak by source row. If the
  user clicks another column header, that sort takes over until the next
  model reset (which reverts to the default).
- **Cross-platform support** — Windows and Linux. The scanner detects Linux
  system folders (`/etc`, `/var`, `/usr`, `/proc`, `/sys`, `/dev`, etc.) and
  skips them. Linux executables (ELF binaries, `.AppImage`, `.sh`, `.bin`)
  are detected alongside `.exe` files (Wine/Proton games). GOG `.sh`
  installers are recognized. Volume labels on Linux are resolved via
  `/proc/mounts` and `/dev/disk/by-label/`. The `disk` property uses
  mount-point resolution (walking `st_dev` changes) instead of drive letters.
  A `.desktop` file is generated on Linux by `scripts/make_shortcut.py`.
  macOS is not yet tested but the GUI (Qt) is cross-platform.
- **RAWG is the primary source** — as of 2026-08-18 RAWG's API is active
  again and serves as the primary metadata source. TheGamesDB is now the
  fallback, and its merge step fills in `esrb_rating` and `thegamesdb_id`
  after RAWG succeeds. If RAWG becomes unreachable again, TGDB takes over
  as the fallback and `user_rating`/`metacritic_score`/`website` stay empty
  until RAWG recovers. A rescan picks them up automatically.
- **TheGamesDB null fields** — TGDB returns `null` (not `[]`) for
  `developers` / `publishers` / `genres` when a game has none. All `.get()`
  calls on list fields use the `(value or [])` pattern; new code touching TGDB
  JSON must maintain this.
- **TheGamesDB `include` param** — only supports `boxart` and `platform`. Genres,
  developers, and publishers come back as IDs only; the client caches genres via
  `/v1/Genres` and resolves dev/pub names via batch `/Developers/ByDeveloperID`
  and `/Publishers/ByPublisherID` lookups. Boxart front cover is extracted from
  the `include.boxart` block and stored in `cover_url`.
- **TheGamesDB quota** — public-tier limit is 1000 requests/month. The client
  captures `remaining_monthly_allowance` from each response; the status bar
  shows it after the first API call (triggered on startup via a background
  `/Genres` fetch). There's no UI warning when the quota is low yet.
- **Manual games** — added via "Add Game…" with a synthetic `folder_path` of
  `/manual/<name>`. These have no folder on disk, so "Open folder in Explorer"
  is hidden from their context menu. Re-fetching works normally.
- **Duplicate detection is fuzzy** — "Find Duplicates…" (Ctrl+D) uses three
  complementary signals (substring containment, character similarity ≥ 0.85,
  token-set Jaccard ≥ 0.70) with stop-word removal and Roman→Arabic numeral
  conversion. It catches typos, reordered words, and edition suffixes, but may
  produce false positives for games with very similar names (e.g. "Star Wars
  Jedi" vs "Star Wars Battlefront" are correctly rejected, but edge cases
  exist). The user always confirms removals in the dialog. Groups are built via
  union-find so transitive matches (A~B, B~C) cluster together.
- **Single-user, single-process** — SQLite is fine for one user, but the DB
  should not be opened by two GUI instances simultaneously (SQLite will block,
  not corrupt, but the UX is poor).
- **Image cache grows unbounded** — `covers/` directory is never auto-pruned.
  `ImageCache.clear()` exists but isn't wired to the UI yet.
- **Folder name cleaning is heuristic** — some release-group tags may slip
  through; the `NOISE_TOKENS` / `NOISE_REGEX` lists in `folder_scanner.py` are
  the place to extend if a pattern is missed.
- **Rescan refetches all rows** — `_run_refetch_all` in `main_window.py`
  re-fetches every record sequentially; for 135 games at 0.3s delay + network
  latency, a full rescan takes ~1–2 minutes. There's no per-row throttle UI yet.
- **Platform is Windows + Linux** — the scanner skips both Windows system
  folders and Linux system directories. macOS is not yet tested. The GUI
  itself is cross-platform via Qt.

## 10. Source of truth files

| File | Purpose |
|------|---------|
| `config.example.ini` | Template for all configurable settings. |
| `README.md` | User-facing documentation. |
| `PROJECT_CONTEXT.md` | This file — architectural and conventions reference. |
| `ROADMAP.md` | Planned features and priorities. |
| `tests/test_cataloger_integration.py` | Canned RAWG/TheGamesDB response shapes — the authoritative examples of what the API clients expect. |
| `playcache/backup.py` | Backup file format spec (`FORMAT_VERSION`, envelope schema). The authoritative reference for `.json.gz` backup structure. |
