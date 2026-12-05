# BitAnime Pro v147.2 — Poster Lock ও Watch Order Repair

## এই রিলিজে যাচাইকৃত franchise correction

### Demon Slayer — 12 entries
Release-order catalogue-এ TV season, movie, ONA এবং special অন্তর্ভুক্ত:
1. Season 1 — AniList 101922
2. Kimetsu Academy: Kimetsu no Utage Special — 154541
3. Mugen Train Movie — 112151
4. Kimetsu Academy: Valentine Edition — 129627
5. Mugen Train Arc (TV alternative) — 129874
6. Entertainment District — 142329
7. Swordsmith Village — 145139
8. Hashira Training — 166240
9. MLB Tokyo Series ONA — 187383
10. Infinity Castle Part 1 — 178788
11. Infinity Castle Part 2 — 195200 (Not Yet Released)
12. Infinity Castle Part 3 — 195201 (Not Yet Released)

Mugen Train movie ও TV version বিকল্প কাট—দুটোই ধারাবাহিকভাবে দেখা বাধ্যতামূলক নয়। Special/ONA entries optional. Future movie parts-এ official cover record না থাকলে placeholder থাকবে; Part 1 art ধার করা হবে না।

### Kaguya-sama: Love Is War — 8 entries
1. Season 1 — AniList 101921
2. Season 2 — 112641
3. OVA — 125368
4. Ultra Romantic teaser ONA — 165557
5. Ultra Romantic / Season 3 — 125367
6. The First Kiss That Never Ends — 151384 (4-episode TV record; theatrical release noted separately)
7. Stairway to Adulthood Special — 194884
8. Kanketsu-hen Final Chapter Movie — 205081 (Not Yet Released in AniList record)

The exact full title of Kanketsu-hen resolves to the Kaguya franchise manifest. The detail view shows the full 8-item chain while selecting the exact final-movie row.

## Poster identity and locking
- `strictPosterLock` accepts a manifest image URL only when that exact season row explicitly declares `posterLock: exact-anilist-id` and `lockedAnilistId` matches the selected season's AniList ID. Other rows must fetch the cover from that exact AniList record after identity validation.
- A manifest URL is no longer ignored when it belongs to an explicitly exact-ID-locked row; unverified legacy URL fields remain blocked.
- Exact MyAnimeList ID is accepted as a secondary identity cross-check. A mismatched MAL ID cannot unlock a cover.
- No fuzzy search result or adjacent season art is used as a fallback.
- If an ID cannot be verified or a cover is unavailable, a styled “OFFICIAL ART NOT VERIFIED” fallback is shown.

## Watch-order state
- Active selection is migrated by AniList ID / MAL ID, not array index.
- Optional special and ONA rows carry their optional flag.
- Alternative Mugen Train cuts carry a common `choiceGroup` and “PICK ONE” notice.
- Upcoming movies are labelled Upcoming and use only their own exact ID.

## Whole catalogue status
- 220 franchise entries / 321 season, movie, OVA, ONA and special rows.
- 159/321 rows have an AniList ID.
- 162 legacy rows remain without an exact AniList ID.
- Local poster files: 0. Runtime uses online ID lookup / explicit manifest URLs.
- This is not a claim that all 321 rows have downloaded, press-kit-provenance-verified poster binaries.

## Sources
- AniList Kaguya franchise relations: https://anilist.co/anime/101921/
- AniList Kaguya season 2: https://anilist.co/anime/112641/
- AniList Kaguya OVA: https://anilist.co/anime/125368/
- AniList Kaguya teaser ONA: https://anilist.co/anime/165557/
- AniList Kaguya Ultra Romantic: https://anilist.co/anime/125367/
- AniList Kaguya First Kiss: https://anilist.co/anime/151384/
- AniList Demon Slayer root: https://anilist.co/anime/101922/
- AniList Mugen Train TV alternative: https://anilist.co/anime/129874/
- AniList Kimetsu Academy Valentine special: https://anilist.co/anime/129627/
- AniList Kimetsu Academy Utage special: https://anilist.co/anime/154541/
- AniList MLB short: https://anilist.co/anime/187383/
- AniList Infinity Castle Parts 1–3: https://anilist.co/anime/178788/ ; https://anilist.co/anime/195200/ ; https://anilist.co/anime/195201/

## Asset note
No local WebP posters were downloaded into this ZIP. Online poster fetch requires internet in the app. The poster builder requires Node.js 22, internet, and `sharp` to create local assets.
