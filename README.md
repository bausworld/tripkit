# TripKit

> Upload your travel bookings. Get a live, beautiful trip dashboard — itinerary, expense tracker, packing list, places, souvenirs, and real-time flight status. No manual data entry.

## What It Does

Users forward booking confirmation emails or upload PDF itineraries. TripKit parses them automatically, builds a structured trip dashboard, and keeps everything synced across devices.

Built on the itinerary UI from a real round-the-world trip (Amsterdam → London → Bangkok → Koh Yao Yai → Cape Town → Maputo, Apr–May 2026).

## Features

- **Smart Import** — Forward booking emails or upload PDFs/screenshots; AI extracts all flight, hotel, and activity details
- **Live Itinerary** — Day-by-day cards with directions, costs, maps, and real-time flight status
- **Expense Tracker** — Natural-language input, multi-currency, charts and pace forecast
- **Souvenir Tracker** — Log gifts by recipient, location, and price; synced to budget
- **Packing List** — Customizable per-trip with category grouping
- **Places** — Curated venue pins on Leaflet maps per city
- **Departure Countdown** — Live banner tracking days until departure
- **Currency Converter** — Quick conversions for trip currencies
- **PWA** — Installable, works offline (critical for remote destinations)

## Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Framework | Next.js 14 (App Router) | SSR for SEO, easy API routes, Vercel deploy |
| Database | Supabase (Postgres) | Already in use, RLS, realtime, storage |
| Auth | Supabase Auth | Google OAuth + email, built-in |
| Parsing | GPT-4o structured outputs | Handles any booking format |
| PDF extraction | pdf-parse + Google Document AI | Native PDFs free; scans via AI |
| Email inbound | Postmark Inbound | Webhook fires on forward, reliable |
| Flight status | AeroDataBox (RapidAPI) | Pay-per-call, 90%+ global coverage |
| Hosting | Vercel | Free tier, edge functions, DX |
| Styling | Tailwind CSS | Utility-first, matches existing dark-mode aesthetic |

## Docs

- [Architecture Overview](docs/ARCHITECTURE.md)
- [Database Schema](docs/DATABASE_SCHEMA.md)
- [Parsing Pipeline](docs/PARSING_PIPELINE.md)
- [External APIs](docs/APIS.md)
- [Roadmap](docs/ROADMAP.md)

## Getting Started (dev)

```bash
git clone https://github.com/yourhandle/tripkit
cd tripkit
npm install
cp .env.example .env.local   # fill in Supabase + OpenAI keys
npm run dev
```

## Environment Variables

```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
OPENAI_API_KEY=
POSTMARK_INBOUND_SECRET=
AERODATABOX_API_KEY=
GOOGLE_DOCUMENT_AI_PROJECT=
```
