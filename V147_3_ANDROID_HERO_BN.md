# BitAnime Pro v147.3 — Android Premium Cinema Hero

## এই release-এ কী বদলেছে

- Android-first hero composition: artwork → title → rating/genre → short synopsis → primary watch action.
- Hero random-pool query now requests AniList `bannerImage` in addition to `coverImage { extraLarge large }`.
- A separate wide banner is used only when the exact slide record has a usable HTTPS banner URL.
- Wide artwork uses a 16:9 mobile stage with `object-fit: cover`.
- If no banner exists, the matching title's full portrait cover is shown with `object-fit: contain`; it is not stretched or cropped to fake a landscape image.
- The cover poster and hero banner are kept as separate fields; desktop's portrait poster card continues to use the cover.
- Poster fallback now prefers the poster URL attached to the same slide record (the AniList `extraLarge` cover) before a legacy same-title lookup.
- If a wide banner fails to load, the same anime's cover poster is used. No unrelated anime image is substituted.
- New pool cache key prevents an old poster-only cache from suppressing new banner requests.
- Mobile typography, button sizes, thumb rail, safe-area spacing, visible keyboard focus, active/disabled states and reduced-motion handling have been refined.
- The document declares English as its UI language and includes a concise description meta tag.

## Image source and behaviour

This release reads image fields from AniList's Media API:
- `bannerImage`: wide hero artwork, when present.
- `coverImage.extraLarge` / `coverImage.large`: exact anime cover fallback and thumbnail source.

AniList documents `bannerImage` as a `Media` field. Requests use the public GraphQL endpoint `https://graphql.anilist.co`.

**Important:** AniList-linked images are record-linked artwork; this release does not claim each file is an original studio press-kit asset. Images are fetched at runtime, not bundled locally. The app/WebView needs Internet access. If the record has no wide banner, the exact portrait cover is shown rather than an invented/cropped banner.

## Android preview checks

- Chromium layout checks at 320, 360, 390 and 430 CSS px.
- Document/body width matched viewport at all four sizes; no horizontal overflow detected.
- CTA label stayed within its button at all four sizes.
- Portrait fallback uses `contain`.
- Simulated banner mode measures 16:9 (`1.78`) and uses `cover`.
- 11 inline JavaScript blocks passed `node --check`.
- Hallmark hero-component lint: 0 floor failures, 0 warnings; 2 reflex notices remain (safe-area inset calc and compact 6px dot spacing).
- Page errors during local preview: 0.

## Known limitations

- This is a source/WebIntoApp package, not a compiled APK.
- This local preview runtime could not fetch remote AniList CDN images; therefore live image delivery and the exact appearance of external artwork were not verified here.
- A real Android/WebIntoApp build and network test are still required.
- Existing poster/watch-order manifest limitations from v147.2 remain unchanged: 321 rows are listed, 159 currently have AniList IDs and 162 legacy rows still need ID review. This hero-only release does not silently mark those unresolved rows as verified.

## Import

1. Import this ZIP into the existing WebIntoApp project.
2. Keep Internet/remote image access enabled in Android WebView.
3. Test both an anime with an AniList banner and one without a banner.
4. Do not clear app data while testing, to preserve watch progress.
