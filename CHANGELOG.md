# v147.2 — Poster rendering & franchise watch-order repair (2026-12-05)

- Expanded the locked manifest from 308 to 321 rows: Kaguya-sama 8-entry chain and Demon Slayer 12-entry release sequence; also added an exact AniList ID to Kaguya season 1.
- Added exact AniList IDs, per-item formats, years, episode counts, optional/alternative/upcoming state.
- Fixed strict PosterService to load a poster URL pinned to that exact manifest ID row.
- Fixed image mounting so its allow-list matches the same row-scoped manifest URLs.
- Exact MAL ID can now act as a secondary identity cross-check; unrelated IDs still fail closed.
- Exact full-title match maps standalone franchise movie/special records to their parent season chain.
- Preserves selected season and watch progress by AniList/MAL ID when rows are inserted/reordered.
- Adds visible PICK ONE / OPTIONAL / UPCOMING labels and an explicit non-misleading poster fallback.
- Updated poster builder count guard to use the manifest target instead of a stale constant.
- No local poster binaries were generated; online exact-ID retrieval is still required. This is source, not APK.

# v147.1 — 308-row strict season & poster lock (2026-12-05)

- Expanded manifest from 275 to 308 season rows (+33 distinct AniList-ID rows) across 220 title entries.
- Added 33 sequel/season/movie records with per-row exact-ID poster and identity locks.
- Strict PosterService ignores stale remote manifest URLs, old cache/custom images and cross-season fallback; mismatched or unresolved IDs show placeholders.
- Strict Watch Order now hides unverified manual lists; only a generated, exact-ID verified and chronologically validated PREQUEL/SEQUEL graph can be marked verified.
- Added all-library season scan rather than scanning only a restricted subset.
- Added Ranma ½ (2024) and Wistoria watch-order groups; added aliases for Ranma ½.
- Set Azure midnight-blue/cyan theme as default.
- Updated build-canon validation to mark only generated, fully verified franchise graphs as enabled.
- No poster binaries were present in the input ZIP; online AniList ID lookup is required until a local WebP build is generated.

# v146.0 — Global season poster + special watch-order repair

- Fixed season poster identity verification for every anime: franchise title + exact season/part/cour number can validate a season-specific AniList record.
- Exact season-name rows override conflicting stale IDs from older saved season records.
- Global poster repair now scans the full user catalog, not only missing root posters, and flags duplicate posters across seasons.
- Added verified My Happy Marriage TV/OVA/TV/Special IDs and distinct AniList cover URLs.
- Added The Apothecary Diaries Season 3 (AniList 195516) and explicit relation-linked OVA/SPECIAL handling in live and offline watch-order builders.
- Bumped poster/watch-order cache namespaces to discard stale v145.1 data.
- No poster binaries were present in the supplied ZIP; local poster assets remain unbuilt and runtime uses the exact AniList/manifest URLs.

# BitAnime Pro — v137.1 Poster / Watch-Order Identity Guard (2026-12-05)

- Removed cross-season Season-1 poster fallback. A missing season-specific cover now becomes a labelled placeholder; no stale Blob/IndexedDB poster can bypass the exact-ID check.
- AniList poster ID is checked against exact title/romaji/synonym; app-owned stale IDs with mismatched titles are blocked. Root season selection no longer inherits chronological manifest row zero.
- Watch-order cache version bumped; release-order merge no longer collapses unrelated series by matching year/format. Ambiguous exact AniList search matches and unverified relation graphs now return no guessed order; the single-item Jikan pseudo-order fallback was removed.
- Legacy unsafe offline baker disabled. Strict build requires `sharp`, ID validation, real local WebP files, and a passing verifier.
- Full Android WebView poster asset folder is synchronized by the build script. GitHub ZIP packaging copies all actual poster files, not only `.gitkeep`.
- Added Bengali repair guide and copy-paste developer brief. Build now requires Sharp, exact title/ID proof, real local WebP, unique season art, and a passing 308-entry verifier.
- Important: this supplied source still contains 220 seed entries and no prebuilt poster WebPs. A full 308-entry app backup is required to complete a 308-title build; this ZIP is a fail-closed source repair, not a prebuilt 308-poster release.

# BitAnime Pro v134.0 — ID-LOCK (exact poster per season + full watch order)

## Root causes found
1. Season posters were picked by **guessing** (title search, year/format/word scoring, "first unused node") and hand-typed MAL URLs → wrong posters.
2. When a season had no poster yet, Season 2+ **cloned the Season 1 poster** → the same poster on all 4 seasons.
3. A season poster resolved for Season N could be written onto the main-card / other-season `<img>` (DOM leak).
4. Blob cache was keyed by MAL id; duplicate/wrong MAL ids made two seasons share one cached image. Old wrong images stayed cached for 30 days and were saved into your list.
5. Live watch order walked only 2 waves / 16 nodes from a title-search root → missing first/last seasons and broken order on long franchises.

## What changed
- `PosterService`: **ID-LOCK**. Poster = AniList cover of the season's own `anilistId` (`id_in` batch, verified by ID, cross-checked with MAL id). While loading → labelled placeholder (never a guessed image, never Season 1). Hand-typed URL is only used if AniList is unreachable.
- Cache key is now `al_<anilistId>`. One-time v134 migration wipes old poster blobs / URL caches / saved wrong season posters (your custom uploaded posters are kept) and re-syncs seasons once.
- Season↔node matching is **ID / MAL-ID / exact-name only** (removed fuzzy scoring and "first unused" fallback).
- Watch order: full PREQUEL/SEQUEL chain walk (up to 40 nodes, 12 waves), up to 30 entries, sorted by real start date; cache key bumped. Timeline thumbnails use the exact ID poster.
- New `tools/build-canon.mjs` (run once on PC): bakes verified watch orders + official posters for ALL titles into `index.html` (offline, instant, zero guessing). Anything it cannot prove goes to `canon_review.txt`.
- `PosterService.health().idConflicts` lists seasons whose app MAL id disagrees with AniList (bad data).

# BitAnime Pro v122.0 — Deterministic Poster Pipeline

## 1. What Was Removed (Dead & Competing Poster Layers Eliminated)
To break the recurring bug loop where stacked patches fought over `img.src`, the following legacy poster engines and duplicate sources of truth were **completely deleted** from `index.html`:
- Deleted `KNOWN_POSTERS` (migrated to `posters.manifest.json`, fixed 2 duplicate keys & removed broken MAL URLs for *Soul Land* and *Fog Hill of Five Elements*).
- Deleted `OFFICIAL_LOGO_REPAIRS` (migrated to `posters.manifest.json`, fixed duplicate *Shangri-La Frontier* / *The Boy and the Heron* URL collision).
- Deleted `CURATED_SEASON_POSTERS`, `CURATED_SEASON_KEYWORD_POSTERS`, and `matchSmartCuratedSeasonPoster` (migrated to `posters.manifest.json` per-season entries).
- Deleted old `updatePosterInDom`, `fetchPosterBatchAniList`, `fetchKitsuOriginalArt`, `fetchAniListSinglePoster`, `fetchJikanSinglePoster`, `fetchShikimoriOfficialPoster`, `fetchSinglePosterFast`, `missedPosterFallbackQueue`, `pumpPosterQueue`, `queuePostersForList`, `posterViewportObserver`, `observeVisiblePosters`, `_handleBrokenPoster`, `_handleBrokenSeasonPoster`, and `autoFixPosters`.
- Deleted `initV76` poster recovery (`__v76RecoverPoster`, `fetchVerifiedPosterMultiSource`, `__v76FixDetailPoster`, duplicate `__v74AutoEnrichAnime` wrapper).
- Deleted `initV79BulletproofPosterWatchdog`.
- Deleted `bitanimeV114PremiumEngine` pending season spinner/fetcher (`fetchExactSeasonPoster`, `resolvePendingSeasonLoaders`, `data-v114-pending` infinite spinner).
- Deleted entire `<script id="bitanimeV1181DetailPosterLock">`.
- Deleted poster purge, `fetchExactOfficialPoster`, click-copy hack, and global `error` listener from `bitanimeV1182ExactOfficialEngine` (preserved Hero Banner Random vs My 10 switcher intact).
- Deleted entire `<script id="bitanimeV121PermanentPosterAndApiEngine">`.

## 2. What Was Added (Single Source of Truth + One Module)
- **`posters.manifest.json` (Schema v1) + Inlined Copy**: Single source of truth for anime & per-season posters, colors, LQIPs, and IDs.
- **`window.PosterService` (Single Runtime Module)**:
  - Public API: `PosterService.get(animeId, seasonIdx)`, `PosterService.mount(imgEl, animeId, seasonIdx)`, `PosterService.repair({ scope })`, `PosterService.health()`, `PosterService.setCustomPoster(animeId, src)`.
  - Strict 6-step resolution chain: `customPoster` → local `posters/<id>.webp` → persistent IndexedDB Blob store (30-day TTL) → manifest `urls[]` (6s timeout per URL) → ID-batched live lookup (AniList `id_in` up to 50) → deterministic gradient SVG fallback (0 blank boxes, 0 infinite spinners; Season 2+ without unique art shows S1 poster + `"S2"` corner badge).
- **Upgraded `BitAnimeNetGateway`**: Per-host concurrency=1 queues (AniList ≥ 700ms, Jikan ≥ 400ms, Shikimori ≥ 400ms), `Retry-After` + exponential backoff + jitter, 3-failure 60s circuit breaker, 30-day IndexedDB response cache + 1h negative cache, strict offline guard.
- **Settings → Poster Health Diagnostics**: Live counts (`Total / Local / Cached / Remote / Fallback / Missing`), list of `⚠/✗` titles with per-title **Repair** and **Replace** (URL or gallery picker), plus **Repair All** and **Replace Poster** directly inside the Anime Detail modal.
- **Safe Schema v122 Migration**: Preserves all watch progress, My List, weekly pins, themes, TMDB key, and local video vault; imports valid URLs from the old v121 vault once and cleans legacy keys.
- **Build & CI Tools**: `tools/build-posters.mjs`, `tools/verify-posters.mjs`, `tools/poster_overrides.json`, and `poster_report.html`.

## 3. How to Build Local Verified Posters on Your PC
Because the sandbox has no external internet access, run these 3 commands on your PC inside the extracted project folder:
```bash
npm install sharp
node tools/build-posters.mjs
node tools/verify-posters.mjs
```
Optional full 10-test Playwright browser verification (412×915 mobile viewport + screenshots):
```bash
npm install -D playwright
npx playwright install chromium
node tools/verify-posters.mjs --browser
```

## 4. How to Add a New Anime in Future
- **Permanent bundled way:** Add the title to `CURATED_SEED` (or `posters.manifest.json`), then run `node tools/build-posters.mjs && node tools/verify-posters.mjs`.
- **In-app way:** Add the anime via `+ Add` or Search — `PosterService` resolves it by AniList ID (`id_in`) and caches the Blob permanently in IndexedDB.

## 5. How to Fix Any Single Wrong Poster
- **Permanent build fix:** Open `tools/poster_overrides.json`, set `anilistId`, `malId`, `preferredUrl`, or `rejectUrls` for that title, and re-run `node tools/build-posters.mjs`.
- **Instant in-app fix:** Open the anime's Detail page (or **Settings → Poster Health**) → tap **Replace Poster** → paste an official image URL or pick an image from your phone gallery (saved permanently as `customPoster`).


## v145.2 — Exact Poster Match + Live Watch Order
- Restored manifest-first season poster rendering and strict no-cross-season poster guard.
- Exact AniList IDs added for 23 catalog titles.
- Exact title/alias-only poster search; fuzzy title collisions rejected.
- Live AniList relation graph now precedes curated watch-order fallback.
- Curated fallback no longer overwrites saved season records.


## v146.0 — Global season-poster identity repair + Special watch order (2026-12-05)

- Applied season identity matching across the entire current catalog: exact ID/MAL ID first, then exact season title, then a unique franchise-root + explicit season/part/cour descriptor. No release-year or array-position guessing.
- Repaired stale season IDs when a uniquely named manifest season provides the verified ID.
- Added an exact AniList CDN cover URL for The Apothecary Diaries Season 3 (AniList ID 195516).
- Rebuilt My Happy Marriage ordering with distinct records: Season 1 (147103), OVA (167486), Season 2 (169441), and Special Episodes (190054; 3 episodes).
- OVA/SPECIAL entries are admitted to Watch Order only when explicitly linked by AniList PREQUEL/SEQUEL relations and released; recap/chibi/short filler filters remain active.
- Full-catalog Repair All checks every season for missing, placeholder, and duplicate poster URLs; it will not lock an anime with unresolved or duplicate season art.
- Old poster and watch-order caches are invalidated on first v146.0 launch. The placeholder no longer says “SYNCING POSTER…” forever when no verified artwork can be loaded.
- Current repository seed is 220 anime / 275 season rows. A full 308-entry poster bake still requires the user's complete 308-title backup JSON; the repository does not contain those extra 88 records.
- Poster binary files have not been downloaded in this environment; live URLs are used when online. Offline-local WebP build remains subject to the supplied network/encoder build pipeline.


## v147.0 — Locked poster fallbacks + full special watch-order cards (2026-12-05)

- Added per-AniList-ID exact poster locks and remote fallback chains for My Happy Marriage Season 1 (147103), OVA (167486), Season 2 (169441), and Special Episodes (190054). The image URLs are unique to each entry; Season 1 art is blocked from all later parts.
- Added an alternate vertical poster source for The Apothecary Diaries Season 3 (AniList ID 195516), plus the exact AniList CDN URL as secondary fallback.
- Curated Watch Order cards now use the same season-specific fallback posters. Verified OVA/SPECIAL records merge into a live graph only by exact AniList ID, preserving the My Happy Marriage sequence Season 1 → OVA → Season 2 → Special Episodes (3 episodes).
- Expanded the exact HTTPS image-host allow-list for the four verified poster mirror hosts in both PosterService and Watch Order renderer. Broken Watch Order thumbnails now show a named fallback rather than disappearing.
- Bumped IndexedDB poster storage and ID/watch-order cache namespaces; old v146 poster cache is cleared once, while watched/progress data and user data-URI uploads are preserved.
- Global poster resolver behavior remains ID-first, exact-row fallback, no Season 1 cloning, no fuzzy-title substitution, and finite terminal placeholder on failure.
- Current source catalog still contains 220 anime / 275 season rows, not 308; 88 absent titles cannot be safely invented from this source.
- No poster files were downloaded into `posters/` in this environment; these are live remote URLs. Internet is required.


## v147.3 — Premium Android Cinema Hero (2026-12-05)

- Android-first cinema hero with a distinct wide-banner path and uncropped portrait-cover fallback.
- Random-pool AniList query requests `bannerImage` and keeps it separate from `coverImage`.
- Exact slide poster now takes priority over a legacy same-title lookup to preserve high-resolution cover quality.
- If a banner fails, fallback is the same record's cover; never a random title image.
- New hero cache namespace prevents poster-only cache entries from masking banner data.
- Refined mobile spacing, CTA, thumb rail, focus-visible, active/disabled and reduced-motion states.
- Added app language and page description metadata.
- No new offline image binaries are claimed; remote artwork requires an online WebView.


## v147.4 — Franchise Graph & Identity-Lock Repair (2026-12-05)

- Fixed a hard-lock migration bug: legacy rows with no exact AniList season ID no longer count as completed/verified watch-order manifests.
- Old v147.1 partial locks are reset and sent through live AniList relation sync; episode progress is preserved by ID/name matching.
- Added explicit `SIDE_STORY` leaf support for linked franchise entries such as Horimiya: The Missing Pieces. Side-story nodes are included but are never used as graph traversal bridges.
- Removed popularity-based suppression of exact relation-linked feature films. Direct PREQUEL/SEQUEL/SIDE_STORY identity now determines inclusion; popularity alone cannot hide a canon movie.
- Bumped the persistent watch-order cache key and sync schema to invalidate previously cached one-row/partial results.
- Added franchise aliases for Rascal Does Not Dream / AoButa and Horimiya to reduce detached duplicate library entries.
- Updated the offline canon builder to include directly linked SIDE_STORY leaves while traversing only PREQUEL/SEQUEL edges.
- Strict poster safety remains: each season image must be resolved from that season's exact AniList ID; unresolved identities show a labeled placeholder, never a borrowed poster.


## v147.5 — Bunny Girl Senpai + Horimiya franchise lock (2026-12-05)
- Replaced the two incomplete generic one-season rows with exact AniList-ID locked franchise orders.
- Bunny Girl Senpai: 6 entries (4 films + 2 TV series) in AniList franchise order.
- Horimiya: 3 entries (main TV, optional OVA, Missing Pieces) with exact cover URLs per record.
- Bumped sync/cache schema to 147.5/353 to invalidate stale one-season data; preserve episode progress by ID/name migration.
- No guessed records: only directly listed AniList franchise entries are added.


## v147.5 — Bunny Girl Senpai + Horimiya exact franchise lock (2026-12-05)
- Bunny Girl Senpai: exact AniList IDs for 6 franchise entries (2 TV + 4 movies) and page-linked AniList cover URLs.
- Horimiya: exact IDs for the 2021 TV series, optional 6-episode OVA, and 2023 Missing Pieces (13 episodes), with each own cover URL.
- Migrated title-only single-row manifests to verified identity locks; sync/cache schema bumped to 353 and poster caches to v1475.
- Local poster binaries are not included because the AniList CDN could not be downloaded in this environment.
