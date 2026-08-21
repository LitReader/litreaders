<img width="720" height="649" alt="1000319392" src="https://github.com/user-attachments/assets/ade09f26-fc5b-4bb0-b04d-95efaa0eee22" />
<img width="720" height="750" alt="1000319491" src="https://github.com/user-attachments/assets/9d20edd3-13f7-44de-aa7c-12933b2d8ef9" />
<img width="720" height="960" alt="1000319494" src="https://github.com/user-attachments/assets/20a06851-eeab-464b-93f0-eaf9a4dc9d67" />
<img width="720" height="1065" alt="1000319496" src="https://github.com/user-attachments/assets/e9b53886-efcd-405b-9cc5-7c60e4f6353f" />
# 📚 LitReader

> Read light novels and web novels from across the web — all in one place.

**Version 2.2.0** — a mobile-first web novel reader that pulls books, catalogs and chapters from 12+ novel sources and puts them behind one clean, dark reading experience. Runs in any browser (and as a standalone APK build).

---

## ✨ Features

- **12+ sources, one app** — Webnovel, Royal Road, NovelArrow, FanMTL, WTR Lab, FreeWebNovel, NovelFull, NovGo, NovelCool, Scribble Hub, NovelLive and LightNovelPub.
- **Browse feeds per source** — popular, trending, completed and genre feeds for every source, growing as you scroll.
- **Global search** — search across all sources at once, results grouped by source, plus per-source search and "see other works by this author".
- **Star ratings everywhere** — ratings pulled from each source's own data, shown on browse/feed cards, book catalogs and your library (toggle in Settings → Reading → Ratings).
- **Real catalogs** — full chapter lists with background loading for long series and per-chapter reading progress.
- **Customizable reader** — 7 app backgrounds, 8 accent colors, 14 fonts, theme/font-size/line-spacing controls, justified text, scroll-to-top/bottom, chapter search, search within a chapter, and read-aloud (text-to-speech) with a floating player.
- **Your library & history** — add novels, sort (A–Z / chapters / recent), bulk-select, save/backup/restore your data to a file.
- **Updates feed** — real chapter updates with dates and times.
- **Source health at a glance** — every source shows Connected / Captcha wait / Unavailable within a couple of seconds, with an automatic captcha workaround flow.
- **Migrate novels** — move any library novel to the same story on another source, keeping your progress.
- **Update notifications** — checks for new versions on launch and links the latest release.

## 🚀 Getting started

1. Open the app (web or APK).
2. Go to **Browse** and pick a source.
3. Tap a novel → **Start Reading**.
4. Use the floating read-aloud icon, chapter search and reader settings from the reader screen.

Everything is saved locally on your device — library, history and per-chapter progress survive reloads and app restarts.

## 🗂 Repository layout

```
├── index.html              # The full app (HTML/CSS/JS in one file)
├── main.pjs                # Perchance wrapper / metadata / plugin import
├── src/
│   └── standalone/
│       └── index.html      # Standalone build used to produce the APK
└── latest.json             # Update manifest for the in-app update check
```

The app is deliberately a **single self-contained file** — no build step, no dependencies beyond the runtime fetch fallback chain (direct → bridge → proxy). The standalone build is a byte-identical copy of `index.html` wrapped for offline/APK use.

## 🧩 How it works

- Content is fetched **at runtime** from each source site's own pages/APIs through a proxy-fallback chain, so no content is stored or bundled.
- Each source has its own adapter (search, catalog, chapter text, ratings) — see the `SRC` registry inside `index.html`.
- The **Perchance version** (`main.pjs` + `index.html`) is the same code the standalone runs.

## 🔄 Updating

- The app checks `latest.json` on the `main` branch for new versions and shows a banner with the changelog + download link when one is out.
- Releases are tagged (e.g. `v2.2.0`) and ship the standalone APK.
- To publish an update: bump the version in `index.html` (`APP_VERSION` + the `UPDATES` changelog), rebuild `src/standalone/index.html`, update `latest.json`, and tag a release.

## 📜 Changelog (recent)

- **2.2.0** — Sources: NovelLive + LightNovelPub; star ratings across all sources; parallel source health checks with sticky captcha-wait; more reliable online readers count.
- **2.1.9** — Global search across sources; NovelCool manga filtering; captcha auto-recovery; reliable Scribble Hub loading.
- **2.1.8** — Scribble Hub source; 14 fonts; per-chapter progress; source migration; history day groups; settings hub.
- **2.1.0** — Source search, About screen, update log.

Full history lives in the app's **Update Log**.

## ⚠️ Disclaimer

LitReader is a **reader/aggregator**: all novel content is fetched from the listed third-party sites at runtime and remains the property of its respective authors and hosts. This project is for personal reading convenience only. Support the authors and official publishers where you can.
