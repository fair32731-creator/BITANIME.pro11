# BitAnime Pro v147.2 — Quick Start (বাংলা)

## Catalogue
- 220 franchise entries
- 321 season/movie/OVA/ONA/special rows
- Demon Slayer: 12 entries, including 2 Mugen Train alternatives and optional specials
- Kaguya-sama: 8 entries, including OVA, ONA, TV seasons, Special and Final Chapter movie
- Exact AniList ID row count: 159/321; 162 legacy rows still need ID review

## Import
1. WebIntoApp project-এ v147.2 source ZIP import করুন।
2. Android WebView-এ Internet / remote image access চালু রাখুন।
3. Watched progress বাঁচাতে App data clear করবেন না।
4. Settings-এ “Scan for New Seasons” action চালান।

## কী ঠিক হয়েছে
- Exact-ID manifest URL এখন strict mode-এ বাদ পড়ে না।
- AniList ID + exact MAL-ID cross-check ব্যবহার হয়।
- Kaguya final-movie detail থেকে পুরো franchise chain খুলবে।
- Active season index নয়, ID দিয়ে migrate হবে।
- Movie / TV / OVA / ONA / Special / Upcoming badge।
- Mugen Train Movie vs TV cut-এ PICK ONE notice।
- No matching poster = honest text placeholder, অন্য season-এর art নয়।

## Poster binary limitation
এই ZIP-এ local `.webp` image নেই। Internet থাকলে exact AniList ID থেকে cover fetch হবে। Offline poster package বানাতে Node.js 22, internet এবং `sharp` দরকার:
```bash
node tools/build-canon.mjs
npm install --no-save sharp
node tools/build-posters.mjs
node tools/verify-posters.mjs
```
Builder current manifest row count (321) মিললেই replace করে; mismatch হলে old manifest অক্ষত রাখে।

এই ZIP APK নয়; WebIntoApp/Android build pipeline-এ import করে APK তৈরি করতে হবে।
