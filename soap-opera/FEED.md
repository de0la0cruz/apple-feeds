# VIDEO FEED — "Soap Opera" (slug: soap-opera)

Built Dec 16, 2026 (Vivienne Ashby, posting + podcast lane) under Edgar's restart order (Dec 16, 2026, ~7:22 AM ET): the daily series go back on, as video and as podcasts — "turn them into podcasts as well."

## The feed

- **Feed URL:** https://de0la0cruz.github.io/apple-feeds/soap-opera/feed.xml
- **Show:** "Soap Opera" · artist/author **AntiGod NotGod** · owner Edgar de la Cruz · language en · category TV & Film · episodic · explicit false.
- **Tool:** the Dec 15, 2026 video feed tool (see ../edgar-as-a-person/VIDEO-FEED.md): an episode is an RSS `<item>` whose `<enclosure>` is the VIDEO file itself (`type="video/mp4"`, `length` = exact bytes), served from this same GitHub Pages tree (repo `de0la0cruz/apple-feeds`, branch `gh-pages`). Deploy route: GitHub Git Data API via the `gh` CLI session.
- **Artwork:** cover-square.jpg — **1400×1400**, center-cropped square from the Episode 15 cover frame (1280×720) and upscaled to Apple's minimum 1400×1400 (Apple requires square 1400×1400–3000×3000). The episode covers in ~/workspace/soap-opera/ stand untouched.

## Episodes

- **Episode 15** (produced Dec 15, 2026) — enclosure episode-15.mp4 = the produced episode file itself (1280×720, 10.0 s, **4,082,688 B**). Description = the episode's caption verbatim. Seeded Dec 16, 2026 so the show stands with a real video episode; new daily episodes append as they are produced and posted.
- **Episode 16** (produced and posted Dec 16, 2026) — enclosure episode-16.mp4 = the produced episode file itself (1280×720, 10.0 s, **4,407,070 B**). Appended Dec 16, 2026 (commit a5c67a29); live-validated (feed byte-identical; enclosure HTTP 200, video/mp4, Content-Length 4407070 = declared = real).

## Deploy record — Dec 16, 2026 (Vivienne Ashby)

- Commit **5088a23ba2a7323a7aaffa78efe96c8c270e594e** on gh-pages (parent c25a93d4). Blobs: feed.xml 1d613a35 (3,477 B), cover-square.jpg ae384b01 (83,747 B), episode-15.mp4 b2af506c (4,082,688 B).
- **Live validation, all passing:** Pages build "built"; live feed byte-identical to local (3,477 B), well-formed; enclosure HEAD → HTTP 200, `Content-Type: video/mp4`, `Content-Length: 4082688` = declared length = real size; cover serves HTTP 200 image/jpeg at 83,747 B.
- Episode 15 is **in the feed**.

## Platform staging — honest state

- **Apple Podcasts Connect:** NOT submitted. Submission rides **Edgar's own sign-in** (he signs in; this lane never touches his credentials). Steps when his session is open: Podcasts Connect → Add a show with an RSS feed → paste the feed URL above → submit for review. The square-cover requirement is already met.
- **Spotify:** NOT submitted. Spotify for Podcasters accepts shows by RSS feed URL, but Spotify ingesting an externally hosted VIDEO enclosure through RSS is **not verified** (its video path has historically run through its own hosting). Staged action: submit the feed URL under Edgar's sign-in and observe what Spotify actually pulls; report as-is — never substitute audio.
- **YouTube Podcasts:** YouTube takes the video upload directly and designates it a podcast there; it does not consume this RSS feed. The series' episodes post to YouTube (@Daidalos_Zeus) in the social lane.
