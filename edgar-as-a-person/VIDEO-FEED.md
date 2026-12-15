# VIDEO FEED — "Edgar as a Person" (slug: edgar-as-a-person)

Built Dec 15, 2026 (Ingrid Solberg, feed lane) under Edgar's Dec 15, 2026 order (~5:11 PM ET): **"Change the tool."**

## Why this feed exists

Edgar's standing ruling: podcast posting is **VIDEO** — RSS-feed video into Apple Podcasts and Spotify, and YouTube Podcasts. The muse.ai feed route our lanes used carries **audio enclosures only**; three lanes hit that gap on Dec 15, 2026. Edgar's correction, stated twice on the call: RSS itself can carry video — so the fix is ours. This feed is that fix, built on the route we control: our own GitHub Pages RSS (repo `de0la0cruz/apple-feeds`, branch `gh-pages`). It stands **beside** the audio feeds in this repo — no existing feed was changed or overwritten.

## The tool, in one paragraph

A video episode is an ordinary RSS `<item>` whose `<enclosure>` points at the **video file itself**: `url` = the media URL in this same Pages tree, `length` = the file's exact size in bytes, `type="video/mp4"`. Channel and item carry the full iTunes tag set (author, owner, category, image, type, explicit, duration, summary). Any lane can add an episode: put the MP4 in this folder, append an `<item>` with the enclosure filled from the real file (`stat` for length, `ffprobe` for duration), redeploy the folder, and re-validate the live feed (below). **Never** substitute an audio file for the video, and never claim a platform has ingested an episode until the platform itself shows it.

## Episode 1 — the test case

- **Episode:** "Edgar as a Person" (the Portrait video), produced Nov 28, 2026.
- **Served media:** `edgar-as-a-person.mp4` in this folder — the **light encode** (720×1280, H.264 + AAC, 164.1 s, **12,311,270 B**), copied from `~/workspace/portrait-video/edgar-as-a-person-light.mp4`.
- **Why not the master:** the master (`edgar-as-a-person-2026-11-28.mp4`, 1080×1920) is **85,000,596 B**. It stays in `~/workspace/portrait-video/` as the archival file. The light encode is the servable copy on this route: it keeps the Pages tree lean and the deploy (Git Data API blobs from the VM) reliable, and it is the same encode the social lanes already post. If Edgar wants the 1080×1920 master served, that is a hosting decision for him — say the word and the enclosure is repointed.
- **Description:** `~/workspace/portrait-video/caption.txt`, verbatim (channel item description + iTunes summary).
- **Artwork:** `cover.jpg` (221,823 B), copied unchanged from the portrait-video package; used as both channel image and episode image.
- **⚠️ Artwork spec gap (named, not hidden):** the cover is **1080×1920 (portrait)**. Apple Podcasts requires show artwork **square, 1400×1400 to 3000×3000 px**. This file does not meet that spec, so an Apple submission may be rejected on artwork until a square 1400×1400+ cover is cut. The art itself is Edgar's; this lane did not crop or alter it. The feed XML and the video enclosure are unaffected by this gap.

## Feed facts

- **Feed URL:** https://de0la0cruz.github.io/apple-feeds/edgar-as-a-person/feed.xml
- **Enclosure URL:** https://de0la0cruz.github.io/apple-feeds/edgar-as-a-person/edgar-as-a-person.mp4
- **Show:** "Edgar as a Person" · artist/author **AntiGod NotGod** · owner Edgar de la Cruz · language en · category Society & Culture · episodic · explicit false.
- **Deploy route:** GitHub Git Data API via the `gh` CLI session (same route as the Dioses feed; the connector credential 401s and a full clone hangs through the VM egress — do not retry either).

## Platform staging — honest state

- **Apple Podcasts Connect:** NOT submitted. Submission rides **Edgar's own sign-in** (standing plan: he signs in on Chrome; this lane never touches his credentials). Steps when his session is open: Podcasts Connect → add show by RSS feed → paste the feed URL above → resolve the artwork spec gap above if Apple flags it → submit for review. Nothing is on Apple until Connect shows it.
- **Spotify:** NOT submitted, and no ingestion is claimed. What the evidence supports: Spotify for Podcasters accepts shows by RSS feed URL, and Spotify's own video-podcast path has historically run through Spotify's own hosting/upload rather than by ingesting video enclosures from an external RSS feed — audio episodes sync from RSS; an externally hosted **video** enclosure is **not verified** to carry through. Staged action: submit the feed URL in Spotify for Podcasters under Edgar's sign-in and observe what Spotify actually pulls; if Spotify serves the episode as audio-only or rejects the video enclosure, that result is reported as-is — never papered over, and the video is never silently replaced.
- **YouTube Podcasts:** out of this lane's scope — handled in a separate browser lane already running (YouTube takes the video upload directly and designates it a podcast there; it does not consume this RSS feed).

## Validation (rerun after every deploy)

1. `curl -s <feed URL>` — well-formed XML, byte-identical to the local feed.xml.
2. `curl -sI <enclosure URL>` — HTTP 200, `content-type: video/mp4`, `content-length` = the enclosure `length` in the feed = the served file's real byte size.
3. Only then is the episode "in the feed." Platform availability is a separate, later claim, made only from the platform's own screens.

## Deploy record — Dec 15, 2026, ~5:14 PM ET (Ingrid Solberg)

- Deployed via GitHub Git Data API (gh CLI session) to `de0la0cruz/apple-feeds` gh-pages: commit **cb51297537bd3e610f96b825d18ee4e327e9250e** (parent 75965d3f, the Dioses pass-3 commit — chain intact, nothing overwritten). Blobs: feed.xml 9360ad05 (4,241 B), cover.jpg f01933f0 (221,823 B), edgar-as-a-person.mp4 fe4e38f8 (12,311,270 B), VIDEO-FEED.md 482e9cd9.
- **Live validation, all passing:** feed URL returns HTTP 200, 4,241 B, **byte-identical** to the local feed.xml, well-formed. Enclosure HEAD: HTTP 200, `Content-Type: video/mp4`, `Content-Length: 12311270` — exactly the feed's declared length and the file's real size. Byte-range serving works (HTTP 206) and the first 1 KB served is byte-identical to the local media file. Cover serves at 221,823 B, image/jpeg.
- Episode 1 is **in the feed**. Apple Podcasts Connect and Spotify states remain as staged above — nothing submitted, nothing claimed ingested.
