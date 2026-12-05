# BitAnime Pro v147.4 — Franchise & Poster Repair (বাংলা)

## এই আপডেটে কী ঠিক হয়েছে

### 1. পুরোনো incomplete lock-এর bug
আগের catalog-এ অনেক anime-এর `Season 1` row-তে AniList ID না থাকলেও app সেটিকে complete/locked ধরে নিত। ফলে live watch-order sync চলত না এবং detail page-এ একটিই season থেকে যেত।

এখন manifest lock হবে কেবল তখনই, যখন **প্রতিটি row-এর নিজস্ব AniList ID আছে** এবং `lockedAnilistId` একই ID-এর সঙ্গে মেলে। title-only/ID-হীন legacy row live sync-এ যাবে।

### 2. Relation-linked movie বাদ যাওয়া
আগে sequel movie-এর popularity কম হলে exact AniList PREQUEL/SEQUEL relation থাকা সত্ত্বেও সেটি বাদ পড়তে পারত। এখন exact relation পাওয়া গেলে popularity দিয়ে movie বাদ দেওয়া হবে না।

### 3. Side-story entry
AniList যদি কোনো একই franchise-এর পূর্ণাঙ্গ TV/movie/OVA record-কে `SIDE_STORY` হিসেবে link করে, সেটি আলাদা entry হিসেবে আসবে। তবে সেই side-story node থেকে নতুন franchise graph traverse হবে না—এতে unrelated spin-off chain ঢুকে পড়ার ঝুঁকি কমে।

### 4. নির্দিষ্ট উদাহরণ
- **Rascal Does Not Dream:** 2018 TV → Dreaming Girl → Sister Venturing Out → Knapsack Kid → Santa Claus (2025 TV) → Dear Friend (2026 movie), AniList franchise graph অনুযায়ী।
- **Horimiya:** Horimiya (2021, 13 EP) → Horimiya: The Missing Pieces (2023, 13 EP); second title `SIDE_STORY` relation হিসেবে এলে আলাদা season/part হবে। AniList franchise-এ আরও একটি পুরোনো OVA আছে; সেটি কেবল exact supported relation type ও identity পাওয়া গেলে দেখানো হবে।

## Poster lock নিয়ম
কোনো season-এর image অন্য season থেকে ধার করা হবে না। exact AniList ID ও title identity verify না হলে placeholder থাকবে। Official cover URL runtime-এ AniList থেকে ID অনুযায়ী resolve হয়; এই ZIP-এ সব remote poster image offline bundle করা হয়নি।

## কীভাবে ব্যবহার করবে
1. v147.4 ZIP extract করে WebIntoApp project-এর আগের source replace করো।
2. Internet-enabled WebView-তে app চালাও।
3. পুরোনো library record খোলার পর `Sync` চাপো অথবা detail page খুলে online sync শেষ হতে দাও।
4. `Rascal Does Not Dream of Bunny Girl Senpai` খুললে 6-entry franchise chain পাওয়া উচিত; `Horimiya` খুললে 2021 TV এবং 2023 Missing Pieces দেখা উচিত।
5. AniList unavailable বা identity ambiguous হলে app placeholder/order-not-verified দেখাবে; অনুমানভিত্তিক poster/order দেখাবে না।

## QA status
- Inline JavaScript syntax checks: required.
- Build helper syntax checks: required.
- Static migration checks: required.
- Live AniList API/CDN and real Android WebView tests: এই build environment-এ সম্পন্ন হয়নি; Internet-enabled Android/WebIntoApp run-এ যাচাই করতে হবে।


## v147.5 update
This patch adds exact AniList franchise IDs and exact cover image URLs for Bunny Girl Senpai (6 entries) and Horimiya (3 entries). The Horimiya OVA is marked optional. The app's cache/schema key is bumped so the previous one-row cache is invalidated. The AniList franchise page lists the release/title structure; the app does not invent related works.
