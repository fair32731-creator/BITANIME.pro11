# Source Audit — BitAnime Pro v147.2

## Structural totals
- Catalog/franchise entries: **220**
- Season/movie/OVA/ONA/special rows: **321**
- Previous row count: 308
- Additional exact-ID entries in this patch: **13**
  - Kaguya-sama: 1 -> 8 (**+7**)
  - Demon Slayer: 6 -> 12 (**+6**)
- Rows with AniList ID: **159/321**
- Legacy rows without AniList ID: **162/321**
- Explicit manifest poster URL rows: **169** (remote URLs only; not local assets)
- Rows with explicit `posterLock` + matching `lockedAnilistId`: **25**
- The remaining AniList-ID rows use exact-ID lookup plus identity validation; their unverified legacy URL fields are not accepted in strict mode.
- `builtLocalAssets`: `false`
- Local `.webp` files bundled: **0**
- `strictPosterLock`: `true`
- `identityLock`: `exact-anilist-id-or-exact-mal-id-crosscheck`
- `seasonOrderLock`: `true`

## Functional fixes
1. PosterService accepts manifest URLs only when the selected row explicitly carries an exact AniList ID lock; unverified legacy URLs remain blocked.
2. Image mounting uses the same row-scoped allow-list; exact ID cover fetch and same-row manifest URLs can both load.
3. Exact MAL ID is a valid secondary cross-check, fixing false rejections when the exact MAL ID matched but title text differed.
4. Exact AniList `fullLabel` matching attaches Kaguya's full watch-order chain when its final movie is opened as a separate library item.
5. Active season is migrated by AniList/MAL ID rather than old array index.
6. Kaguya and Demon Slayer include format, year, episode count, optional/alternative/upcoming metadata.
7. Missing art uses a designed, text-led “OFFICIAL ART NOT VERIFIED” placeholder rather than a broken-image icon.
8. The card sublabel surfaces OPTIONAL, PICK ONE and UPCOMING states.

## Verification notes
- New Kaguya and Demon Slayer records each carry a distinct AniList ID and matching `lockedAnilistId`.
- Demon Slayer Mugen Train movie/TV records are separate IDs and are marked as alternatives.
- Infinity Castle Parts 2/3 are unreleased according to AniList records; no Part 1 poster is copied to them.
- Kaguya First Kiss is an AniList TV record with 4 episodes (the title is also known as the movie); the record is not falsely presented as a single 1-episode movie.
- The final Kaguya Kanketsu-hen title is a not-yet-released movie record.
- No claims are made that the other 162 legacy rows have been resolved.

## Build limitation
This is a source/WebIntoApp ZIP, not an APK. No local poster image binaries could be generated in this environment. Runtime requires internet for AniList cover fetch; offline poster packaging needs Node.js 22, network access and `sharp`.
