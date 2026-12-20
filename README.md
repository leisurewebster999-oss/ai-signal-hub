# Signal AI — Curated AI News Aggregator

A Next.js full-stack AI news aggregator that consolidates updates from curated, legitimate AI publications, newsletters, research blogs, and video briefings.

## Curated Sources
- **The Rundown AI** (`therundown.ai`) — 5-minute daily digest covering model releases, business shifts, and practical workflows.
- **TLDR AI** (`tldr.tech/ai`) — Ultra-concise bulleted summaries of research papers, developer tools, and industry news.
- **The AI Daily Brief** (`youtube.com/@aidailybrief`) — Daily AI strategy and industry video briefing.
- **Ben's Bites**, **Import AI**, **Hugging Face Blog**, **TechCrunch AI**, **MIT Technology Review**, **OpenAI News**, and **Google DeepMind**.

## Features
- **Live RSS / Atom / YouTube Aggregation** (`src/lib/aggregator.ts`) with URL & title deduplication, topic classification, and bulleted takeaway extraction.
- **Manual Refresh** (`/api/feeds?refresh=1`) to pull the latest items on demand, plus fallback caching when upstream feeds are unavailable.
- **5-Min Digest View** grouping core briefings, model releases, industry news, and developer tools.
- **Slide-Over Reader & Embedded Video Drawer** for reading summaries or watching YouTube briefings in-app.
- **Custom Source Manager & Bookmarks** persisted locally (ready to migrate to Supabase).

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.
