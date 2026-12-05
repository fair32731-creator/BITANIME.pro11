# BitAnime Pro v147.5 — Bunny Girl Senpai ও Horimiya Fix

## কেন আগের build-এ ভুল হচ্ছিল
দুই anime-র পুরোনো manifest row-তে AniList ID ছিল না। app ওই incomplete এক-row catalogue-কে locked ধরে ফেলায় online franchise relation sync চালাত না। ফলে detail page-এ শুধু generic `Season 1` দেখা যাচ্ছিল।

## v147.5-এ ঠিক করা তালিকা

### Rascal Does Not Dream / Bunny Girl Senpai — ৬টি verified record
1. Rascal Does Not Dream of Bunny Girl Senpai — TV, 13 EP, 2018 — AniList ID 101291
2. Rascal Does Not Dream of a Dreaming Girl — Movie, 2019 — ID 104157
3. Rascal Does Not Dream of a Sister Venturing Out — Movie, 2023 — ID 154967
4. Rascal Does Not Dream of a Knapsack Kid — Movie, 2023 — ID 161474
5. Rascal Does Not Dream of Santa Claus — TV, 13 EP, 2025 — ID 171046
6. Rascal Does Not Dream of a Dear Friend — Movie, 2026 — ID 199340

### Horimiya — ৩টি verified record
1. Horimiya — TV, 13 EP, 2021 — AniList ID 124080
2. Hori-san to Miyamura-kun — OVA, 6 EP, optional — ID 14753
3. Horimiya: The Missing Pieces — TV, 13 EP, 2023 — ID 163132

## Poster protection
প্রতিটি row-তে `anilistId`, `lockedAnilistId`, `posterLock: exact-anilist-id` ও সেই exact AniList media page-এর cover URL দেওয়া আছে। PosterService কেবল একই AniList ID-এর cover গ্রহণ করবে; অন্য season-এর poster ধার করবে না। যে record-এর identity যাচাই হবে না, সেটি placeholder থাকবে।

## Cache migration
- watch-order schema: 353
- watch-order cache key: `bitanime_v1475_wo_franchise_verified_cache`
- poster and ID-poster caches: v1475 keys
আগের one-season result বা ভুল poster cache নতুন verified record-কে override করতে পারবে না। Watched episode progress ID/title match করে preserve করা হবে।

## Build
1. ZIP extract করে WebIntoApp project-এর পুরোনো source replace করুন।
2. `index.html` ও `posters.manifest.json` দুটোই একই build থেকে নিন।
3. Internet-enabled WebView-তে প্রথমবার app খুলুন, তারপর anime detail থেকে Sync চালান।
4. Offline poster files build করতে internet-সহ Node.js-তে `node tools/build-posters.mjs` চালান।

## সীমাবদ্ধতা
এই পরিবেশ থেকে AniList CDN-এ image binary download করা যায়নি। তাই exact AniList-hosted cover URLs যুক্ত হয়েছে, কিন্তু 9টি cover offline WebP file হিসেবে ZIP-এ bundle করা হয়নি। Android WebView-তে live API/CDN পরীক্ষা এখনও করা হয়নি।
