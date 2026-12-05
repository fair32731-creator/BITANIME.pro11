# BitAnime.pro — GitHub Pages upload

এই ZIP-টি GitHub repository-এর root থেকে GitHub Pages website publish করার জন্য সাজানো।

## Upload

1. ZIP-টি নিজের কম্পিউটারে **Extract** করুন।
2. GitHub-এ একটি নতুন repository তৈরি করুন।
3. Extract করা folder-এর **ভেতরের সব file ও folder** repository-এর root-এ upload করুন। `index.html` অবশ্যই root-এ থাকবে।
4. Commit করুন।

> শুধু ZIP ফাইলটিকে repository-তে upload করলে website publish হবে না—আগে Extract করে ভেতরের contents upload করতে হবে।

## Publish with GitHub Pages

1. Repository খুলে **Settings → Pages** এ যান।
2. **Build and deployment**-এ **Deploy from a branch** বেছে নিন।
3. Branch হিসেবে `main` এবং folder হিসেবে `/(root)` বেছে **Save** চাপুন।
4. Pages deployment complete হলে GitHub ওই একই Settings → Pages জায়গায় website URL দেখাবে।

## Included

- `index.html` — website entry point
- `manifest.json`, `icon.png`, `icons/`, `favicon.svg` — installable web app metadata and icons
- `posters.manifest.json`, `posters/` — poster manifest and poster folder
- `tools/` — catalogue/poster verification and build scripts
- `poster_report.html` and Bangla documentation

## Notes

- এটি static website source; Android APK নয়।
- App-এর live catalogue, poster ও related anime তথ্যের কিছু অংশ AniList/Jikan/Kitsu-এর online API/CDN থেকে আসে। Website-এর জন্য Internet connection প্রয়োজন।
- ZIP-এ সব anime poster image offline copy হিসেবে নেই; manifest-এ URL থাকা মানেই image file ZIP-এর ভেতরে আছে—এমন নয়।
- API বা image host rate limit / CORS / outage থাকলে কিছু data বা image সাময়িকভাবে না-ও আসতে পারে।
- GitHub Pages publish করার পর website খুলে home screen, poster loading, search, season/watch-order ও mobile layout পরীক্ষা করুন।

## Files at repository root

`index.html` যেন repository root-এ থাকে, যেমন:

```text
repository/
├── index.html
├── manifest.json
├── icon.png
├── favicon.svg
├── posters.manifest.json
├── posters/
├── icons/
├── tools/
└── README.md
```
