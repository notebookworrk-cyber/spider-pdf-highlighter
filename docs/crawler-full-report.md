# Crawler App — Full Report

**App:** Crawler — https://crawlerapp.up.railway.app/app
**Checked live:** Dec 11, 2026, ~02:33 IST (read-only, no signup/payment)
**Reel:** "The Official Crawler Video" by Brock Gorzelanczyk (@brockgorzelanczyk) — NVIDIA 10-K demo

---

## 1. What Crawler does

Crawler tracks US public companies through their **SEC filings** (10-K annual reports, 10-Q quarterly reports, 8-K event filings, Form 4 insider trades) and turns them into **plain-English facts, each with the exact filing page it came from**.

Its own line: *"Not investment advice. Facts from SEC filings, with the page."*

It is for people who own or follow stocks but don't want to read 100-page reports themselves.

### The 5 sections (bottom navigation)

| Section | What it does |
|---|---|
| **Home** | "What changed" feed for a followed company. Demo: NVIDIA, Nov 19, 2025 — revenue up 62% YoY to $57.0B, record $51.2B data-center revenue, gross profit down $8.6B (21%) after a $4.5B H20 inventory charge. Cards have "Tell me more", "Read the pages", "Why did it fall?", "Show me another". |
| **Crawler** | Ask a question about a filing — e.g. "What did Nvidia say about AI demand?" or "Did guidance change?" — and get an answer **with the page it's from**. |
| **Alerts** | Get notified when a followed company files a new 10-K / 10-Q / 8-K, and what changed in it. Form 4 insider buys/sells are a paid preview. |
| **Brain ("My Brain")** | Save facts from filings with filing name, page number and quote. Add your own note. Tick "watch this fact" — get notified when a newer filing changes it. Demo saved fact: "Data center revenue: $51.2B", page 24, with quote. |
| **Settings** | Plan, account, email/push alerts, display colour. |

### Plans (verified on the plans page, Stripe payments)

| Plan | Price | Limits |
|---|---|---|
| Free | $0 forever | 1 company, newest change only, last 3 months of filings/insider trades, **3 Crawler reads/month**, 10 Brain saves, 3 watched facts, filing alerts |
| Plus | $9/month | 10 companies, full change history, all insider trades/filings with prices, **25 reads/month**, unlimited Brain saves, 25 watched facts, export for your AI |
| Pro | $19/month | Unlimited companies, **50 reads/month**, all watched facts, insider-trade alerts for every Form 4, usually within minutes |

No account is needed to view the demo ("Skip for now"), but most features need a free account. The demo feed is NVIDIA only.

### Why the read limits exist

Every question costs the company an LLM API call. That is exactly why reads are capped (3 → 25 → 50). The whole business is: **free public data + paid AI processing**.

---

## 2. How it works under the hood

The pipeline is simple — that is the point. Five steps:

1. **Fetch** — SEC EDGAR (the US filings database) is free and public, no API key needed. Filings come as HTML/TXT.
2. **Parse** — Strip the HTML, split the filing into chunks (by section/page), keep page numbers attached to every chunk.
3. **Retrieve** — Turn chunks into embeddings (vectors) and store them. A question searches for the most relevant chunks.
4. **Answer** — A frontier LLM reads the retrieved chunks and answers in plain English, **citing the page number**. This is RAG (retrieval-augmented generation).
5. **Track** — A scheduled job re-checks EDGAR for new filings, diffs the new filing against the old one ("what changed"), and sends alerts. Saved facts are re-checked the same way.

The **hard part is not the AI — it is trust**: if the AI invents a number, the product is worthless. So every number in an answer must be checked against the source text before it is shown. That verification step is the real product.

---

## 3. Can we vibe code this? — YES

This is one of the most vibe-codeable real products out there. Reasons:

- **Data is free.** SEC EDGAR has a public API — no key, no payment, just a User-Agent header and a 10 requests/second limit. Company filings, financial statements (companyfacts API), and full-text search are all free.
- **No training needed.** You don't build or train a model — you call an existing frontier model through its API.
- **Small surface.** The app is basically: search box + feed of cards + Q&A box + saved list + alerts. A weekend MVP is realistic.

### Honest difficulty breakdown

| Part | Difficulty | Notes |
|---|---|---|
| Fetch filings from EDGAR | Easy | Public API, well documented |
| Parse 10-K HTML/tables | Medium | Filings are messy HTML; tables break naively — needs a real parser, not vibes alone |
| Q&A with page citations | Medium | RAG is standard, but citations must be exact or trust dies |
| "What changed" diff | Medium | Comparing two filings section-by-section; a small model can do it |
| Filing alerts (new 10-K/8-K) | Easy–Medium | A cron job polling EDGAR every few minutes |
| Number verification (anti-hallucination) | Hard | The core trust feature — every number must be traced to source text |
| Payments + accounts | Easy | Stripe Checkout is a solved problem |
| Making it fast + reliable at scale | Hard | Caching, rate limits, cost control — this is where "vibe coded" breaks |

**Verdict:** MVP in a focused weekend. Production-quality (accurate numbers, real-time alerts, paying users) takes weeks of careful work after the vibe-coded start.

---

## 4. What model do we need?

No single model — three roles, three different models. This is also how the costs stay low.

### Role 1 — The Brain (Q&A + fact extraction)
Needs: long context (filings are 100+ pages), strong reasoning, structured output (JSON), and it must follow "only use the given text" instructions.
- Pick: any **frontier model** — Claude (Opus/Sonnet class), GPT (5-class), or Gemini (frontier class). All three can do this job. Choose by price and free tier on the day you build, not by brand.
- This is the expensive call — which is why Crawler limits reads per month.

### Role 2 — The Worker (summaries, "what changed" cards, diffs)
Needs: fast, cheap, good enough. Summarising a section or diffing two filings does not need the biggest model.
- Pick: a **small/fast model** from the same provider (the "mini/flash/haiku" class). Roughly 10–20x cheaper per call than the Brain.

### Role 3 — The Librarian (embeddings + search)
Needs: turn text chunks into vectors so questions find the right pages.
- Pick: any **cheap embedding model** (or a small local one). Embeddings cost almost nothing — a full 10-K embeds for a few paise.

### Free-tier route (for a student budget)
- Start on a provider's **free tier** (Gemini's API free tier is the most generous for this kind of project; check current limits when you start).
- Embeddings: free/cheap everywhere.
- Keep a hard cap: e.g. 10 free questions per user per month, then stop — exactly like Crawler's 3/month. That cap IS the business model.

### The one non-negotiable rule
**Never let the Brain answer from memory.** The prompt must force it to answer only from the retrieved filing text, and a verification step must check that every number in the answer actually appears in the source chunk. No verification = a hallucination machine = dead product.

---

## 5. What unique can WE do? (things Crawler doesn't)

Ranked by value:

1. **India-first.** Crawler is US-only. Indian companies (NSE/BSE filings, annual reports — Reliance, TCS, HDFC Bank...) have NO clean equivalent. This is the biggest gap.
2. **Explain-like-I'm-15 mode.** Crawler talks to investors. A student/beginner mode that explains "revenue vs profit" inside the answer opens a much bigger audience.
3. **Red-flag detector.** Auto-flag the scary lines: auditor warnings, debt spikes, related-party deals, promoter selling. Crawler shows facts; we show *warnings*.
4. **Compare mode.** Company vs competitor, side by side, from their filings — "TCS vs Infosys: who spends more on employees?"
5. **Ask across ALL filings at once.** "What has this company said about AI demand across the last 4 quarters?" — one answer, four sources.
6. **Watch a number, not just a fact.** "Alert me if debt crosses ₹10,000 Cr" — threshold alerts.
7. **Auto-charts.** Every extracted number becomes a chart automatically — revenue trend, margins, debt — no manual work.
8. **Voice + WhatsApp alerts.** Filings alerts where people actually read them.
9. **Free for students.** No read cap for students; earn later from pro users. Crawler's 3 reads/month is stingy — beating it is easy.
10. **"Prove it" as the centerpiece.** Every number is a clickable link to the exact page AND line. Make trust the brand, not a feature.

---

## 6. Same engine, other fields

The core engine is: **long document → verified facts + Q&A + change alerts**. Swap the document source and you have a new product:

| Field | Documents | What it becomes | Why it's good |
|---|---|---|---|
| **Education** | NCERT textbooks, CBSE papers, notes | Ask any question, answer with the exact page + diagram reference | You live this problem daily; huge student audience in India |
| **Research papers** | arXiv papers | Track a field, "what changed in v2 of this paper?", new-result alerts | Directly useful for Project Synapse-style work |
| **Legal** | Court judgments, contracts | Clause finder, "what changed in this version of the contract?" | Lawyers pay a lot for this |
| **Medical** | Drug labels, trial results | Plain-English summaries with sources | High trust value |
| **Government** | Budgets, policies, laws | "What does the new budget say about education?" with the page | Citizens + journalists |
| **Jobs / placements** | Company annual reports | "What does this company's report say about hiring/growth?" | Placement prep |
| **Personal** | Your own PDFs/notes | Your private Brain — ask questions over your own documents | Simplest first build |

**Best first pick for you:** Education (NCERT/CBSE) or research papers (arXiv). Both use documents you already understand, both have zero good Indian competition, and both are free data.

---

## 7. Recommended first build (MVP)

**Goal:** one working demo, not a company. One weekend of focused work.

**Scope (cut everything else):**
- 1 source: US SEC filings (free EDGAR data) OR 1 NCERT textbook chapter (even simpler, no parsing pain)
- Features: upload/pick a document → ask questions → answers with page citations → "what changed" vs previous version
- No accounts, no payments, no alerts in v1

**Stack (simplest that works):**
- Frontend: Next.js (or plain HTML + JS if you want fastest)
- Backend: Python (FastAPI) — parsing + EDGAR fetching is easier in Python
- Storage: SQLite (facts, chunks) — no database server needed
- AI: frontier model API for answers + cheap embeddings; free tier to start
- Hosting: Railway/Render free tier (same host Crawler uses) or Vercel

**Order of work:**
1. Fetch + parse ONE filing (or one textbook chapter)
2. Chunk + embed + store
3. Ask a question → retrieve → answer with page citation
4. Add the number-verification check
5. Add "what changed" vs the previous filing
6. Only then: accounts, follow list, alerts, payments

**Cost to run the MVP:** ~₹0 on free tiers. Costs only start when real users ask real questions — and that is a good problem.

---

## 8. Risks — honest limits

- **Hallucinated numbers** are the #1 killer. Without the verification step, the app lies confidently. Budget most of your effort here.
- **US-only data is easy; Indian data is messy.** NSE/BSE filings are PDFs, not clean EDGAR data. India-first is the biggest opportunity AND the hardest parsing job.
- **LLM costs scale with users.** Every question costs money — that is why Crawler caps reads. Your pricing must cover it.
- **"Not investment advice" matters.** If you show stock facts, you need the same disclaimer Crawler has, and you must never recommend buying/selling.
- **Vibe coding gets you to demo, not to trust.** The demo is 20% of the work. Verification, freshness, and reliability are the other 80%.

---

*Sources: Crawler app reviewed live at crawlerapp.up.railway.app/app (Dec 11, 2026); official Crawler reel (NVIDIA 10-K demo); SEC EDGAR public API (free, no key). Model/pricing notes are capability-based — check current free tiers and prices on the day you build.*
