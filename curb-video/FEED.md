# VIDEO FEED — "Curb, My New Celsius" (slug: curb-video)

Built Dec 16, 2026 (Vivienne Ashby, posting + podcast lane) under Edgar's restart order (Dec 16, 2026, ~7:22 AM ET): the daily series go back on, as video and as podcasts — "turn them into podcasts as well."

## The feed

- **Feed URL:** https://de0la0cruz.github.io/apple-feeds/curb-video/feed.xml
- **Show:** "Curb, My New Celsius" — the podcast edition of Edgar de la Cruz's Paris Comedy series (Edgar's Dec 1, 2026 separation order: the series' podcast edition carries this title, with its own feed and its own show) · artist/author **AntiGod NotGod** · owner Edgar de la Cruz · language en · category Comedy · episodic · explicit false.
- **Tool:** the Dec 15, 2026 video feed tool (see ../edgar-as-a-person/VIDEO-FEED.md): an episode is an RSS `<item>` whose `<enclosure>` is the VIDEO file itself (`type="video/mp4"`, `length` = exact bytes), served from this same GitHub Pages tree (repo `de0la0cruz/apple-feeds`, branch `gh-pages`). Deploy route: GitHub Git Data API via the `gh` CLI session.
- **Stands beside** the series' audio feed (slug: curb, muse.ai enclosures) — neither feed replaces the other.
- **Artwork:** cover-square.jpg — **1400×1400**, center-cropped square from the Episode 12 cover frame (1080×1920) and upscaled to Apple's minimum 1400×1400 (Apple requires square 1400×1400–3000×3000). The episode covers in ~/workspace/comedy-series/ stand untouched.

## Episodes

- **Episode 12 — "The Wedding Van"** (produced Dec 15, 2026) — enclosure episode-12.mp4 is a feed encode (720×1280, 180.0 s, **16,704,652 B**) of the 1080×1920 master (64,847,361 B, kept in ~/workspace/comedy-series/ as the archival file — the Git Data API deploy route rejects blobs of the master's size; a 59 MB blob was rejected Dec 15, 2026). Description = the episode's caption-full.txt verbatim. Seeded Dec 16, 2026 so the show stands with a real video episode; new daily episodes append as they are produced and posted.
- **Episode 13 — "The Doors Open"** (produced and posted Dec 16, 2026) — enclosure episode-13.mp4 is a feed encode (720×1280, 180.0 s, **24,642,461 B**) of the 1080×1920 master (92,828,717 B). Description = the episode's caption-full.txt verbatim. Appended Dec 16, 2026 (commit f8452b22); live-validated (feed byte-identical; enclosure HTTP 200, video/mp4, Content-Length 24642461 = declared = real).

## Deploy record — Dec 16, 2026 (Vivienne Ashby)

- Commit **068aa0ff6613426ba180132d2e2331f6d4e29fe1** on gh-pages (parent 7f04e8e6). Blobs: feed.xml 64338fc9 (9,772 B), cover-square.jpg 41b27b52 (159,145 B), episode-12.mp4 456b2cd9 (16,704,652 B).
- **Live validation, all passing:** Pages build "built"; live feed byte-identical to local (9,772 B), well-formed; enclosure HEAD → HTTP 200, `Content-Type: video/mp4`, `Content-Length: 16704652` = declared length = real size.
- Episode 12 is **in the feed**.

## Platform staging — honest state

- **Apple Podcasts Connect:** NOT submitted. Submission rides **Edgar's own sign-in** (he signs in; this lane never touches his credentials). Steps when his session is open: Podcasts Connect → Add a show with an RSS feed → paste the feed URL above → submit for review. The square-cover requirement is already met. (The portrait show "Edgar as a Person" was accepted as a draft on this same route Dec 15, 2026.)
- **Spotify:** NOT submitted. Spotify for Podcasters accepts shows by RSS feed URL, but Spotify ingesting an externally hosted VIDEO enclosure through RSS is **not verified** (its video path has historically run through its own hosting). The series' audio edition already has a Spotify show (4vcwnnG2V3TXvu6zE9MAsC) under the same title; the video edition's Spotify step is Edgar's, in his sign-in, observed and reported as-is — never substitute audio.
- **YouTube Podcasts:** YouTube takes the video upload directly and designates it a podcast there; it does not consume this RSS feed. The series' episodes post to YouTube (@Daidalos_Zeus) in the social lane.
