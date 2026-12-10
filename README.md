# Spider PDF Highlighter 🕷️

A small demo of the **Crawler app's spider feature**: open a PDF and every number in it lights up — money figures in pink, percentages in cyan, plain numbers in amber. Tap any number and a spider crawls over to it, with thin web lines tracing it back to its summary card, Crawler-style.

Inspired by [Crawler](https://crawlerapp.up.railway.app/app) — the app that reads SEC filings (10-K, 10-Q, 8-K, Form 4) and turns them into plain-English facts, each with the exact filing page it came from.

## Try it

Open **`index.html`** in a browser (or enable GitHub Pages on this repo — the demo is a single static file).

- A fictional sample annual report loads on open — tap any highlighted number and watch the spider walk to it.
- **Spider tour** walks the spider through every number, one by one.
- **Upload your own PDF** — numbers are extracted in your browser with PDF.js. Nothing is uploaded anywhere.
- Filter chips (Money / Percent / Number), Prev/Next stepping, and a Spider On/Off toggle.

## What's in this repo

| Path | What it is |
|---|---|
| `index.html` | The full demo — single self-contained static page (needs internet for the PDF.js CDN) |
| `docs/crawler-full-report.md` | Full report on the Crawler app: what it does, pricing, whether it can be vibe-coded, which AI models it needs, unique ideas, and how the same engine works for other fields |
| `reference/reels/` | The "No insider is safe" Crawler reel video + notes and links for the other reference reels |

## Reference reels

The demo's look comes from three promo reels by **Brock Gorzelanczyk / Crawler** (see `reference/reels/README.md` for links and descriptions). Videos belong to their creator and are included as Release assets for design reference only.

## The idea behind it

The core engine is: **long document → verified facts + Q&A + change alerts**. The same engine works for NCERT textbooks, research papers (arXiv), legal contracts, medical labels, and government budgets. See `docs/crawler-full-report.md` for the full breakdown.

## Tech

- Pure client-side HTML/CSS/JS — no backend, no build step
- PDF.js (CDN) for PDF rendering and text extraction
- All highlighting, spider animation, and web lines run in the browser

*Not investment advice. Demo only — sample report is fictional.*
