# DTX Community Index (`dtx-index`)

An open, automatically updated metadata index of **14,500+ community DTXMania / GITADORA drum charts** powering [DTX Web Player](https://syncopatch.github.io/dtx-web-player/) — with a standalone web browser and public CORS-enabled JSON feeds usable by any desktop or web DTX tool.

- **Browse Online:** [https://syncopatch.github.io/dtx-index/](https://syncopatch.github.io/dtx-index/)
- **Play in Browser:** [https://syncopatch.github.io/dtx-web-player/](https://syncopatch.github.io/dtx-web-player/)
- **Source & Workflows:** [SyncoPatch/dtx-web-player](https://github.com/SyncoPatch/dtx-web-player)

> **No chart or audio files are hosted in this repository.** Every entry links directly to the charter's original public share (Google Drive, OneDrive, MEGA, archive.org, Backblaze B2, MediaFire, YouTube, etc.).

---

## Public JSON Endpoints

All files are served over HTTPS with GitHub Pages CORS headers (`Access-Control-Allow-Origin: *`) from the `gh-pages` branch:

| Endpoint | Contents | Update Cadence |
|---|---|---|
| [`community.json`](https://syncopatch.github.io/dtx-index/community.json) | Full catalog (`songs[]` + `sourceStatus[]`) aggregated across ~69 public community sources, with pack/folder metadata and verified download links | Twice weekly (`sync-catalog.yml`) |
| [`quality.json`](https://syncopatch.github.io/dtx-index/quality.json) | Precomputed offline acoustic quality ratings (`ratings`) + `.dtx` header metadata harvested directly from packages (`meta`: `#ARTIST`, `#GENRE`, `#BPM`, `#DLEVEL`s, `noAudio`) | Every 3 hours, 150 charts/run (`rate-index.yml`) |
| [`search-index.json`](https://syncopatch.github.io/dtx-index/search-index.json) | Multilingual search readings (`rm` romaji, `py` pinyin, `jy` Jyutping), MusicBrainz artist aliases, iTunes albums/genres, and 30 s studio AAC preview URLs (`pv`) | Every 4 hours, 400 lookups/run (`enrich-index.yml`) |

*(Internal incremental cache files `enrich-cache.json` and `quality-cache.json` also live on `gh-pages` for CI continuity and are not intended for client consumption.)*

---

## Data Schemas

### `community.json`
```json
{
  "version": 1,
  "generatedAt": "2026-12-30T05:57:02Z",
  "sourceStatus": [
    { "id": "furukon", "name": "Furukon Simfiles", "ok": true, "count": 603 }
  ],
  "songs": [
    {
      "uid": "furukon:1wPXGRWz4Q85BpEETPlVCq_IkNdP4MLrF",
      "id": "furukon:1wPXGRWz4Q85BpEETPlVCq_IkNdP4MLrF",
      "sourceId": "furukon",
      "sourceName": "Furukon Simfiles",
      "title": "Daybreak",
      "artist": "Yohei Kimura",
      "charter": "Furukon",
      "bpm": 140,
      "levels": { "bsc": 2.3, "adv": 5.2, "ext": 7.4, "mas": 9.1 },
      "genre": "Anime",
      "pack": "...",
      "packKind": "game | album | folder | pack",
      "url": "https://drive.google.com/file/d/...",
      "previewUrl": "https://...",
      "youtube": "dQw4w9WgXcQ",
      "size": 12345678,
      "noAudio": false
    }
  ]
}
```

### `quality.json`
```json
{
  "version": 1,
  "algoVersion": 1,
  "generatedAt": "2026-12-30T06:15:33Z",
  "ratings": {
    "furukon:1wPXGRWz4Q85BpEETPlVCq_IkNdP4MLrF": {
      "m": "fm",
      "s": 86,
      "st": 4.3,
      "fi": 68,
      "cr": 100,
      "sy": 100,
      "in": 100,
      "lv": 9.1
    },
    "approved-gw:1V3A-k2EEG9U_XjoY9uGbAXz4CdY8yio2": {
      "m": "sm",
      "cr": 100,
      "in": 100,
      "lv": 8.7
    }
  },
  "meta": {
    "approved-gw:1V3A-k2EEG9U_XjoY9uGbAXz4CdY8yio2": {
      "ar": "dj TAKA feat.good-cool",
      "bpm": 144,
      "lv": { "bsc": 2.7, "adv": 4, "ext": 6.5, "mas": 8.7 }
    }
  }
}
```

- **`m` (audio mode)**:
  - `"fm"` — **Full-mix chart** (single BGM containing drums): receives a `0–100` composite score (`s`) mapped to `★ 0.5–5.0` (`st`), built from **Drum Fidelity (`fi`, 45%)**, **Chart Craft / Human Playability (`cr`, 30%)**, **Sync (`sy`, 15%)**, and **File Integrity (`in`, 10%)**.
  - `"sm"` — **Stem / keysound chart** (official GITADORA, Rock Band, or multi-stem drumless-BGM charts): **not** star-graded so drumless BGMs are never falsely penalized; includes symbolic Craft (`cr`) and File Integrity (`in`).
  - `"no"` — **Chart-only package** (`音源なし`, missing BGM): not star-graded; includes symbolic `cr` and `in`.
- Every song is evaluated on its **hardest playable `.dtx` chart** (`lv`), since lower difficulties intentionally omit drum hits.
- Full DSP specification: [`docs/AUDIO_CONTRACT.md`](https://github.com/SyncoPatch/dtx-web-player) & [`js/quality-core.js`](https://github.com/SyncoPatch/dtx-web-player/blob/main/js/quality-core.js).

### `search-index.json`
```json
{
  "version": 1,
  "generatedAt": "2026-12-30T06:05:19Z",
  "artists": {
    "yoasobi": { "al": ["ヨアソビ"], "rm": ["yoasobi"] }
  },
  "songs": {
    "furukon:...": {
      "ab": "Album Name",
      "ar": "Backfilled Artist",
      "gn": "Genre",
      "pv": "https://audio-ssl.itunes.apple.com/...m4a",
      "al": ["Alternate Title"],
      "rm": ["romaji reading"],
      "py": ["pinyin"],
      "jy": ["jyutping"]
    }
  }
}
```

---

## Branch Layout

- **`main`** — Repository documentation (`README.md`).
- **`gh-pages`** — GitHub Pages site (`index.html`) + automated JSON feeds published via `keep_files: true` from `SyncoPatch/dtx-web-player`.

---

## Charter Attribution & Takedowns

All linked drum charts, metadata, and audio remain the property of their respective charters and artists. If you are a charter and would like a source added, updated, or removed from this index, please open an issue on [SyncoPatch/dtx-web-player](https://github.com/SyncoPatch/dtx-web-player/issues).
