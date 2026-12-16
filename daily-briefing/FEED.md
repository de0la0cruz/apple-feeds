# VIDEO FEED — "Daily Briefing" (slug: daily-briefing)

Built Dec 16, 2026 (Vivienne Ashby, posting + podcast lane) under Edgar's restart order (Dec 16, 2026, ~7:22 AM ET): the daily series go back on, as video and as podcasts — "turn them into podcasts as well."

## The feed

- **Feed URL:** https://de0la0cruz.github.io/apple-feeds/daily-briefing/feed.xml
- **Show:** "Daily Briefing" — Edgar de la Cruz's daily briefing, Edgar-fronted, live action from the parks of Novi, Michigan · artist/author **AntiGod NotGod** · owner Edgar de la Cruz · language en · category Society & Culture / Philosophy · episodic · explicit false.
- **Tool:** the Dec 15, 2026 video feed tool (see ../edgar-as-a-person/VIDEO-FEED.md): an episode is an RSS `<item>` whose `<enclosure>` is the VIDEO file itself (`type="video/mp4"`, `length` = exact bytes), served from this same GitHub Pages tree (repo `de0la0cruz/apple-feeds`, branch `gh-pages`). Deploy route: GitHub Git Data API via the `gh` CLI session.
- **Stands beside** the series' audio feed, "The Teddy Bear Briefing" (slug: teddy-bear-briefing, muse.ai enclosures) — neither feed replaces the other.
- **Artwork:** cover-square.jpg — **1600×1600**, the series' established square cover, shared with the audio feed; inside Apple's 1400×1400–3000×3000 spec.

## Episodes

- **Episode 8 (Revised) — December 15, 2026** — enclosure episode-8.mp4 is a feed encode (720×1280, 426.3 s, **26,739,858 B**) of the revised web-small encode; the masters stay in ~/workspace/teddy-bear-series/ as the archival files (the Git Data API deploy route rejects oversize blobs; a 59 MB blob was rejected Dec 15, 2026). Description = the episode's caption-ep8r-full.txt verbatim. Seeded Dec 16, 2026 so the show stands with a real video episode; new daily episodes append as they are produced and posted. This closes the Dec 15, 2026 podcast GAP for the revised briefing (the mp3 was never published audio-only, per the video-RSS ruling).
- **Episode 9 — December 16, 2026** — enclosure episode-9.mp4 = the produced web-small encode itself (720×1280, 340.0 s, **26,604,382 B**). Description = the episode's complete text (header + full script verbatim). Appended Dec 16, 2026 (commit d4dc0ed1); live-validated (feed byte-identical; enclosure HTTP 200, video/mp4, Content-Length 26604382 = declared = real).

## Deploy record — Dec 16, 2026 (Vivienne Ashby)

- Commit **b30d8b54edbd0836ef861e57f67e782e18b88925** on gh-pages (parent a5c67a29). Blobs: feed.xml 5c968c49 (20,287 B), cover-square.jpg 5babafb3 (419,861 B), episode-8.mp4 0ab6f2eb (26,739,858 B).
- **Live validation, all passing:** Pages build "built"; live feed byte-identical to local (20,287 B), well-formed; enclosure HEAD → HTTP 200, `Content-Type: video/mp4`, `Content-Length: 26739858` = declared length = real size.
- Episode 8 (Revised) is **in the feed**.

## Platform staging — honest state

- **Apple Podcasts Connect:** NOT submitted. Submission rides **Edgar's own sign-in** (he signs in; this lane never touches his credentials). Steps when his session is open: Podcasts Connect → Add a show with an RSS feed → paste the feed URL above → submit for review. The square-cover requirement is already met.
- **Spotify:** NOT submitted. Spotify for Podcasters accepts shows by RSS feed URL, but Spotify ingesting an externally hosted VIDEO enclosure through RSS is **not verified** (its video path has historically run through its own hosting). Staged action: submit the feed URL under Edgar's sign-in and observe what Spotify actually pulls; report as-is — never substitute audio.
- **YouTube Podcasts:** YouTube takes the video upload directly and designates it a podcast there; it does not consume this RSS feed. The series' episodes post to YouTube (@Daidalos_Zeus) in the social lane.
