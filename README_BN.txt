BitAnime Pro v147.2 — Strict Poster / Watch-Order Repair

এই source ZIP-এ:
- 220টি anime/franchise entry এবং 321টি season/movie/OVA/ONA/special row।
- আগের 308-row catalogue-এ Demon Slayer-এর 6টি item ছিল; এখন যাচাইকৃত release list 12টি item।
- Kaguya-sama-র 1টি row-এর বদলে 8টি title/OVA/ONA/Special/Movie chain যোগ হয়েছে।
- Manifest-এর মোট AniList-ID row 159/321; এখনও 162টি legacy row-তে exact AniList ID নেই—সেগুলোর poster strict mode-এ placeholder-ই থাকবে।
- 25টি row-তে manifest image URL explicit `posterLock` + `lockedAnilistId` দিয়ে lock করা; অন্য ID-যুক্ত row-গুলো exact AniList record lookup ও title/season identity validation ছাড়া manifest-এর পুরোনো URL ব্যবহার করবে না।
- Strict Poster Lock: selected season-এর exact AniList ID এবং তার own manifest URL একই row-তে lock না থাকলে অন্য season-এর poster দেখাবে না।
- Exact MAL ID এখন secondary identity cross-check হিসেবে গ্রহণযোগ্য; title mismatch থাকলেও unrelated ID গ্রহণ করা হয় না।
- Kaguya final-movie title সরাসরি খুললেও exact full-title match দিয়ে পুরো franchise watch-order attach হবে এবং active item final movie-তেই থাকবে।
- Mugen Train Movie এবং Mugen Train TV cut একই story-এর alternative; card-এ “PICK ONE” label থাকবে।
- Specials/ONA/OVA optional; future Infinity Castle parts Upcoming হিসেবে দেখানো হবে।
- Season reorder/extra row যোগ করার সময় current active season AniList/MAL ID দিয়ে migrate হবে, তাই watch-progress index-shift-এ ভুল season-এ যাবে না।
- Design: compact, text-led “OFFICIAL ART NOT VERIFIED” fallback; broken image-icon placeholder বাদ। Hallmark/Unslop design guidance applied.

গুরুত্বপূর্ণ সীমাবদ্ধতা:
- ZIP-এ এখনো local .webp poster binaries নেই (`builtLocalAssets: false`)। Online app exact AniList ID থেকে corresponding cover আনতে চেষ্টা করবে। Offline mode-এ missing row-এর poster পাওয়া যাবে না।
- Kaguya chain-এর 8টি row exact AniList record IDs-এ lock করা আছে; Demon Slayer chain-এর 12টি row exact AniList IDs-এ lock করা আছে। তবে AniList cover image হল ওই title record-এ যুক্ত cover; সব art studio press-kit থেকে independently provenance-verified নয়।
- Catalogue-এ 321 row আছে; এর মধ্যে 162টি legacy row exact AniList ID ছাড়া আছে। সেগুলোতে ভুল poster দেখানোর বদলে fallback থাকবে।
- তাই সম্পূর্ণ catalogue-কে “100% poster downloaded and verified” বলা যাচ্ছে না। 321 row count মানে 321টি manifest item, 321টি local verified poster নয়।

ব্যবহার:
1) WebIntoApp project-এ ZIP import করুন।
2) Android WebView-এ Internet / remote image access চালু রাখুন।
3) Watched episode/progress অক্ষত রাখার জন্য App data clear করবেন না।
4) Settings-এর “Scan for New Seasons” action ব্যবহার করুন।

Offline poster build (Node.js 22 + Internet প্রয়োজন):
1) node tools/build-canon.mjs
2) npm install --no-save sharp
3) node tools/build-posters.mjs
4) node tools/verify-posters.mjs

Builder exact AniList ID, title identity ও release chronology যাচাই করে। Generated season-row count বর্তমান manifest target (321) না মিললে existing manifest overwrite করবে না; review/report দেখে সিদ্ধান্ত নিতে হবে।

এই ZIP source/WebIntoApp package; APK নয়। APK তৈরি করতে WebIntoApp/Android build pipeline-এ import করে build করতে হবে।


v147.3 Android Hero update:
- AniList bannerImage থাকলে mobile hero landscape 16:9 হবে।
- bannerImage না থাকলে matching title-এর cover পুরোটা দেখাবে; crop/stretch করে fake banner করা হবে না।
- Banner load fail হলে same-title cover fallback হবে।
- 320/360/390/430px layout checks-এ horizontal overflow ধরা পড়েনি।
- এই release source ZIP; APK নয়। External image CDN load-এর জন্য Internet লাগবে।
বিস্তারিত: V147_3_ANDROID_HERO_BN.md
Design references and credits: DESIGN_CREDITS.md


v147.4 Franchise Fix:
- পুরোনো ID-হীন season row আর watch order lock করে রাখবে না।
- Exact sequel movie popularity কম হলেও বাদ যাবে না।
- AniList SIDE_STORY relation থেকে eligible full series/movie entries আলাদা করে দেখাবে।
- পুরোনো persisted partial watch-order cache ব্যবহার হবে না।
বিস্তারিত: V147_4_FRANCHISE_FIX_BN.md


v147.5: Bunny Girl Senpai ও Horimiya-র পুরোনো ID-হীন generic Season 1 rows সরিয়ে exact AniList ID-locked franchise list দেওয়া হয়েছে। Cache/sync version 147.5/353 করা হয়েছে। Poster exact AniList cover URL থেকে আসে; local image bundle build করতে build-posters.mjs চালাতে হবে।


v147.5: Bunny Girl Senpai (৬টি) ও Horimiya (৩টি) franchise-এর exact AniList ID, season type/episode/year এবং record-specific AniList cover URL lock করা হয়েছে। পুরোনো ID-হীন এক-row cache আর hard lock হবে না। বিস্তারিত: V147_5_BUNNY_HORIMIYA_FIX_BN.md।
