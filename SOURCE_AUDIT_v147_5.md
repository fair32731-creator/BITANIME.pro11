# SOURCE AUDIT — BitAnime Pro v147.5

Date: 2026-12-05

## Targeted franchise fixes
- Bunny Girl Senpai: 6 records, exact AniList IDs [101291, 104157, 154967, 161474, 171046, 199340]
- Horimiya: 3 records, exact AniList IDs [124080, 14753, 163132]; Hori-san to Miyamura-kun marked optional OVA
- Every target season row has `posterLock: exact-anilist-id`, `lockedAnilistId == anilistId`, unique ID and a cover URL from `s4.anilist.co`.
- Old ID-less generic season manifests are not considered fully identity-locked by the app migration.
- Watch-order cache/schema moved to v147.5 / 353; poster identity cache moved to v1475.

## Automated checks
- Embedded manifest equals `posters.manifest.json`: PASS
- Targeted franchise checks (`node tools/verify-v1475-franchise.mjs`): PASS
- 11 inline JavaScript blocks: syntax checked
- 5 `.mjs` scripts in tools: syntax checked
- ZIP archive integrity: checked after packaging

## Scope and limitations
- This release explicitly fixes the two screenshot examples and the generic ID-less manifest migration path. It does not claim that every anime in the full 220-title catalogue has already been manually verified.
- Exact AniList-hosted cover image URLs are present, but image binaries could not be downloaded in this environment; no offline image bundle is claimed.
- Live AniList GraphQL/CDN behavior and Android WebView rendering must still be tested on a connected device.
\n- Exact manifest root ID is used ahead of stale root IDs from legacy localStorage records.\n