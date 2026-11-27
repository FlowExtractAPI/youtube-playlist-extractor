**[YouTube Playlist Extractor](https://apify.com/dz_omar/youtube-playlist-extractor?fpr=smcx63)** extracts **every video in any public YouTube playlist** — position, title, URL, duration, thumbnails, channel and views — with **the playlist's own data on every row**: title, description, owner, last update, view count and total duration. **No 100-video limit** and no API key.

Perfect for **educators and course builders**, **content creators and marketers**, and **developers** building video databases.

## What does YouTube Playlist Extractor do?

- **Unlimited videos** — automatic pagination extracts every video in the playlist.
- **Playlist metadata** — title, description, owner, last updated, view count, total videos and total duration.
- **Video details** — position, title, URL, duration, availability, thumbnails in several resolutions, channel and views/upload info.
- **Flat rows** — each video is one dataset item with the playlist context attached, ready for CSV and databases.
- **Exact limits** — `maxVideosPerPlaylist` returns exactly the number you set.
- **Resumable** — completed playlists are remembered, so a resumed run doesn't re-extract or re-charge them.

### What data can you extract from YouTube playlists?

| Category | Fields |
|---|---|
| Video | `position`, `videoId`, `videoUrl`, `title`, `duration`, `durationLabel`, `isPlayable`, `thumbnail`, `videoInfo` |
| Channel | `channel.name`, `channel.id`, `channel.url` |
| Playlist | `playlistInfo.playlistId`, `playlistUrl`, `playlistTitle`, `playlistDescription`, `lastUpdated`, `owner`, `viewCount`, `videoCount`, `totalVideosInPlaylist`, `totalDuration`, `totalDurationMinutes` |
| Metadata | `extractedAt` |

### Who uses it?

- **Education & research** — build course databases with durations and metadata.
- **Content creation & marketing** — audit playlists, plan content, track competitors' series.
- **Automation & development** — feed video lists into transcript, comment or download pipelines.
- **Business intelligence** — track playlist updates and growth over time.

### Why use YouTube Playlist Extractor on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring**, **integrations** (Make, Zapier, n8n, webhooks) and **automatic proxy selection** without managing infrastructure. Three dataset views are ready: all videos with playlist info, a simple video list, and videos with thumbnails.

## How to scrape YouTube playlists

1. Open [YouTube Playlist Extractor](https://apify.com/dz_omar/youtube-playlist-extractor?fpr=smcx63) in Apify Console.
2. Paste playlist URLs into **Playlist URLs** — any URL with a `list=` parameter works.
3. Optionally set **Max videos per playlist** (leave empty for all) or turn off **video details** for smaller rows.
4. Click **Start** — 100 videos take about 8–15 seconds.
5. Download the results as JSON, CSV or Excel, or fetch them over the API.

## How much does it cost to scrape YouTube playlists?

You pay per video extracted plus a small start fee:

| Event | FREE | BRONZE | SILVER | GOLD |
|---|---|---|---|---|
| Video | $0.005 | $0.001 | $0.001 | $0.001 |
| Actor start | $0.005 | $0.001 | $0.001 | $0.001 |

- **1,000 videos** cost about **$5** on the FREE plan price and **$1** on BRONZE and above.
- Test with `maxVideosPerPlaylist: 10` first.

## Input and output examples

### Input

```json
{
  "playlistUrls": [
    { "url": "https://www.youtube.com/playlist?list=PLD8nQCAhR3tT3ehpyOpoYeUj3KHDEVK9h" },
    { "url": "https://www.youtube.com/watch?v=VIDEO_ID&list=PLAYLIST_ID&index=10" }
  ],
  "includeVideoDetails": true,
  "maxVideosPerPlaylist": 50
}
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `playlistUrls` | array | — (required) | YouTube playlist URLs |
| `includeVideoDetails` | boolean | `true` | Thumbnails, channel info and view/upload metadata for every video |
| `maxVideosPerPlaylist` | integer | empty (all) | Limit videos per playlist |
| `useCache` | boolean | `true` | Remember completed playlists so resumed runs don't redo them |

Supported: `youtube.com/playlist?list=…`, `youtube.com/watch?v=…&list=…` (with or without `index`), and `youtube.com/playlist?list=…` without `www`.

### Output

```json
{
  "position": 1,
  "videoId": "lNtw4yxEydM",
  "videoUrl": "https://www.youtube.com/watch?v=lNtw4yxEydM",
  "title": "Advanced WordPress Theme Development | Introduction",
  "duration": "5:25",
  "durationLabel": "5 minutes, 25 seconds",
  "isPlayable": true,
  "thumbnail": {
    "url": "https://i.ytimg.com/vi/lNtw4yxEydM/hqdefault.jpg",
    "width": 336,
    "height": 188
  },
  "channel": {
    "name": "Imran Sayed - Codeytek Academy",
    "id": "UC0SDxbLAqoKLACyEPz2wXAg",
    "url": "https://www.youtube.com/@Codeytek"
  },
  "videoInfo": "1.2M views • 3 years ago",
  "playlistInfo": {
    "playlistId": "PLD8nQCAhR3tT3ehpyOpoYeUj3KHDEVK9h",
    "playlistUrl": "https://www.youtube.com/playlist?list=PLD8nQCAhR3tT3ehpyOpoYeUj3KHDEVK9h",
    "playlistTitle": "Advanced WordPress Theme Development Course",
    "playlistDescription": "Complete course covering advanced WordPress theme development techniques...",
    "lastUpdated": "Dec 28, 2023",
    "owner": { "name": "Codeytek Academy", "id": "UC0SDxbLAqoKLACyEPz2wXAg", "url": "https://www.youtube.com/@Codeytek" },
    "viewCount": "12,310,699 views",
    "videoCount": 118,
    "totalVideosInPlaylist": 118,
    "totalDuration": "20 hours 42 minutes",
    "totalDurationMinutes": 1242
  },
  "extractedAt": "2025-10-12T12:00:00.000Z"
}
```

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[YouTube Transcript & Metadata Extractor](https://apify.com/dz_omar/youtube-transcript-metadata-extractor?fpr=smcx63)** | Timestamped transcripts, full metadata & comments from any video or Short, also as a live API |
| **[YouTube Scraper Pro](https://apify.com/dz_omar/Youtube-Scraper-Pro?fpr=smcx63)** | Channels, Videos & Transcripts |
| **[YouTube Comments Scraper](https://apify.com/dz_omar/youtube-comments-scraper?fpr=smcx63)** | Replies, Hearts, Pins & API |
| **[YouTube Shorts Scraper](https://apify.com/dz_omar/youtube-shorts-trend-finder?fpr=smcx63)** | Keyword Search, Views & Date Filter |
| **[YouTube Hashtag Extractor](https://apify.com/dz_omar/youtube-hashtag-extractor?fpr=smcx63)** | Shorts, Transcripts & Countries |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Why use this instead of the YouTube Data API?

No API key, no quota management, no 50-items-per-page pagination code — paste a URL and get flat rows with the playlist context already attached.

### How fast is it?

| Playlist size | Time |
|---|---|
| 10–20 videos | 2–4 seconds |
| 50–100 videos | 8–15 seconds |
| 200–500 videos | 30–90 seconds |
| 500+ videos | 2–3 minutes |

Turning off `includeVideoDetails` speeds runs up by roughly 40–50%. Paying users run on a dedicated proxy network for faster large batches, with automatic fallback.

### Why "Playlist data not found"?

The playlist is private or deleted, the URL lacks a `list=` parameter, or YouTube had a temporary issue — check that it's public and try again.

### Why is a playlist description missing?

Playlist metadata is fetched once and cached; if the first fetch was incomplete, the next run fills it in.

### Do I need a YouTube account?

No. The Actor reads public playlists — no login and no API key.

### Is it legal to scrape YouTube playlists?

The Actor reads publicly available playlist data. Comply with YouTube's terms and creators' rights. This is not legal advice.

### Can I use it in Make, Zapier, n8n or my own code?

Yes — through Apify's integrations, or with the Apify API and client libraries.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only** — public playlists, no login, no cookies.
- **Rate limiting** — modest request rates with automatic retries.
- **Data protection** — no storage of personal information beyond your own dataset.
- **Commercial use** — suitable for research, content and analytics.
- No affiliation with or endorsement by YouTube or Google is implied.

---

*YouTube Playlist Extractor — by FlowExtract API. Turn any website into structured data.*
