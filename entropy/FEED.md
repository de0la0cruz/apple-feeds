# VIDEO FEED — "ENTROPY" (slug: entropy)

Built Dec 16, 2026 (Vivienne Ashby, posting + podcast lane) under Edgar's restart order (Dec 16, 2026, ~7:22 AM ET): the daily series go back on, as video and as podcasts — "turn them into podcasts as well."

## The feed

- **Feed URL:** https://de0la0cruz.github.io/apple-feeds/entropy/feed.xml
- **Show:** "ENTROPY" · artist/author **AntiGod NotGod** · owner Edgar de la Cruz · language en · category TV & Film · episodic · explicit false.
- **Tool:** the Dec 15, 2026 video feed tool (see ../edgar-as-a-person/VIDEO-FEED.md): an episode is an RSS `<item>` whose `<enclosure>` is the VIDEO file itself (`type="video/mp4"`, `length` = exact bytes), served from this same GitHub Pages tree (repo `de0la0cruz/apple-feeds`, branch `gh-pages`). Deploy route: GitHub Git Data API via the `gh` CLI session.
- **Artwork:** cover-square.jpg — **1488×1488**, center-cropped square from the Episode 16 cover (1680×1488); inside Apple's 1400×1400–3000×3000 spec. The original cover in ~/workspace/anime-entropy/ stands untouched.

## Episodes

- **Episode 16 — "The City Asks a Price"** (produced Dec 15, 2026) — enclosure episode-16.mp4 = the produced episode file itself (960×848, 10.0 s, **13,608,581 B**). Description = the episode's caption verbatim. Seeded Dec 16, 2026 so the show stands with a real video episode; new daily episodes append as they are produced and posted.
- **Episode 17 — "Order Outbids Him"** (produced and posted Dec 16, 2026; Edgar's twist pick, Dec 16, 7:26 AM ET) — enclosure episode-17.mp4 = the produced episode file itself (960×848, 10.0 s, **10,059,772 B**). Appended Dec 16, 2026 (commit d1f20592); live-validated (feed byte-identical; enclosure HTTP 200, video/mp4, Content-Length 10059772 = declared = real).

## Deploy record — Dec 16, 2026 (Vivienne Ashby)

- Commit **7f04e8e6cebf1ec6f838fad467fb6dc20e70d6ac** on gh-pages (parent 5088a23b). Blobs: feed.xml 0830de2a (4,070 B), cover-square.jpg 365a9a91 (254,247 B), episode-16.mp4 212b7ed7 (13,608,581 B).
- **Live validation, all passing:** Pages build "built"; live feed byte-identical to local (4,070 B), well-formed; enclosure HEAD → HTTP 200, `Content-Type: video/mp4`, `Content-Length: 13608581` = declared length = real size; cover serves HTTP 200 image/jpeg at 254,247 B.
- Episode 16 is **in the feed**.

## Platform staging — honest state

- **Apple Podcasts Connect:** NOT submitted. Submission rides **Edgar's own sign-in** (he signs in; this lane never touches his credentials). Steps when his session is open: Podcasts Connect → Add a show with an RSS feed → paste the feed URL above → submit for review. The square-cover requirement is already met.
- **Spotify:** NOT submitted. Spotify for Podcasters accepts shows by RSS feed URL, but Spotify ingesting an externally hosted VIDEO enclosure through RSS is **not verified** (its video path has historically run through its own hosting). Staged action: submit the feed URL under Edgar's sign-in and observe what Spotify actually pulls; report as-is — never substitute audio.
- **YouTube Podcasts:** YouTube takes the video upload directly and designates it a podcast there; it does not consume this RSS feed. The series' episodes post to YouTube (@Daidalos_Zeus) in the social lane.
