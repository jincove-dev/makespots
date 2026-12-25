# 2026 Vertical & Portrait Ad Safe-Zone Specs

Open, machine-readable pixel clearance specs for **TikTok**, **Instagram Reels**, **YouTube Shorts**, and **Meta Feed (4:5)** ads—maintained alongside the free browser tools at [makespots](https://makespots.com/).

## Interactive Browser Checker (No Upload, No Login)

Preview your MP4, WebM, MOV, PNG, or JPG locally against every overlay and download a transparent 1080×1920 PNG guide for CapCut, Premiere Pro, Figma, or After Effects:

- **[Ad Safe Zone Checker](https://makespots.com/tools/ad-safe-zone-checker)** — 100% client-side verification with paid ad CTA band toggles, aspect-ratio warnings, and PNG guide export.

## Reference Table ([`safe-zones-2026.json`](./safe-zones-2026.json))

| Placement | Canvas | Top | Bottom | Left | Right | Inner Safe Box |
| --- | --- | --- | --- | --- | --- | --- |
| TikTok Organic | 1080 × 1920 | 150 px | 320 px | 60 px | 140 px | 880 × 1450 px |
| TikTok Paid / Spark Ad | 1080 × 1920 | 180 px | 520 px | 60 px | 140 px | 880 × 1220 px |
| Instagram Reels Organic | 1080 × 1920 | 220 px | 420 px | 60 px | 130 px | 890 × 1280 px |
| Instagram Reels Paid Ad | 1080 × 1920 | 220 px | 540 px | 60 px | 130 px | 890 × 1160 px |
| YouTube Shorts | 1080 × 1920 | 190 px | 460 px (540 paid) | 60 px | 140 px | 880 × 1270 px |
| Meta Feed (4:5) | 1080 × 1350 | 80 px | 100 px (140 paid) | 60 px | 60 px | 960 × 1170 px |

### Universal 9:16 Cross-Platform Safe Box

To export a single vertical master covering TikTok, Instagram Reels, and YouTube Shorts paid placements safely, keep critical headlines, pricing badges, and captions inside the **880 × 1160 px** central rectangle: clear **top 220 px**, **bottom 540 px**, **left 60 px**, and **right 140 px**.

## Companion Free Short-Form Ad Tools

- [AI Ad Script Generator](https://makespots.com/tools/ad-script-generator) — Stopwatch-paced 15s, 30s, and 45s scripts (PAS, Hook-Story-Offer, Demo-First, Objection Flip) with spoken lines, B-roll directions, and overlays.
- [Video & TikTok Slideshow Maker](https://makespots.com/tools/slideshow-maker) — Turn a product brief into swipeable 4:5 carousel videos with MP4 and slide ZIP exports.
- [AI Video & TikTok Hook Generator](https://makespots.com/tools/video-hook-generator) — Pair skeptical reaction openers with your real product demo recording.
- [All Free Ad Creative Tools](https://makespots.com/tools) — Including wall-of-text video maker, green screen meme maker, TikTok video ideas generator, and AI UGC video prompt generator.

## License & Contributions

The JSON specifications in this repository are published for teams building editing templates, QA checks, and creative automation. If you spot a UI margin shift on a newer mobile client, open an issue or pull request with your device resolution and screenshot.
