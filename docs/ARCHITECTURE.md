# Architecture Overview

## System Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                          CLIENT                                  │
│                                                                  │
│   Next.js App (App Router)                                       │
│   ├── /app/(auth)/login                                          │
│   ├── /app/dashboard         ← list of user's trips             │
│   ├── /app/trips/[id]        ← the full trip UI (this app)      │
│   │   ├── itinerary tab                                          │
│   │   ├── checklist tab                                          │
│   │   ├── tracker tab                                            │
│   │   ├── places tab                                             │
│   │   ├── souvenirs tab                                          │
│   │   └── ...                                                    │
│   └── /app/trips/[id]/import ← upload PDF / forward email       │
└──────────────────────────┬──────────────────────────────────────┘
                           │ HTTPS
┌──────────────────────────▼──────────────────────────────────────┐
│                       NEXT.JS API ROUTES                         │
│                                                                  │
│   /api/import/email      ← Postmark inbound webhook              │
│   /api/import/file       ← PDF / image upload handler           │
│   /api/flight-status     ← AeroDataBox proxy (cached)           │
│   /api/trips             ← CRUD for trips                       │
└──────────────────────────┬──────────────────────────────────────┘
                           │
           ┌───────────────┼───────────────┐
           ▼               ▼               ▼
    ┌──────────┐   ┌──────────────┐  ┌───────────────┐
    │ Supabase │   │   OpenAI     │  │  AeroDataBox  │
    │ Postgres │   │   GPT-4o     │  │ Flight Status │
    │ Auth     │   │ (parsing)    │  │               │
    │ Storage  │   └──────────────┘  └───────────────┘
    └──────────┘
```

## Data Flow — Import

```
User forwards email to import@tripkit.app
         │
         ▼
Postmark Inbound → POST /api/import/email
         │
         ├─ Extract: sender, subject, text body, HTML body
         │
         ├─ Try known-sender regex extractors
         │   ├── booking.com  → regex (very consistent)
         │   ├── expedia.com  → regex
         │   ├── airbnb.com   → regex
         │   ├── qatarairways → regex
         │   └── ... ~20 major senders covered
         │
         ├─ If no regex match → GPT-4o (structured output)
         │   Input:  raw email text
         │   Output: BookingSchema[] (typed JSON)
         │
         ├─ Validate schema (Zod)
         │
         ├─ Write to import_jobs (status: 'pending_review')
         │
         └─ Email user: "We found X flights + Y hotels — review here →"
```

```
User uploads PDF / screenshot
         │
         ▼
POST /api/import/file (multipart)
         │
         ├─ Store raw file in Supabase Storage
         │
         ├─ Try pdf-parse (fast, free, works on native PDFs)
         │   └─ If text < 100 chars → assume scanned → Google Document AI
         │
         ├─ Same GPT-4o parse step as email
         │
         └─ Same review flow
```

## Data Flow — Rendering

```
GET /app/trips/[id]
         │
         ▼
fetch trip_segments WHERE trip_id = X, ordered by day_date, start_time
         │
         ▼
Group by day_date → city sections
         │
         ▼
renderSegment(seg) → switch(seg.type) →
    'flight'   → <FlightCard />
    'hotel'    → <HotelCard />
    'activity' → <ActivityCard />
    'transfer' → <TransferCard />
         │
         ▼
Hydrate with real-time flight status (AeroDataBox) for flights
within 48 hours of now — polled every 10 mins via SWR
```

## Auth & Multi-tenancy

- Supabase Auth handles login (Google OAuth + magic link)
- Every table has `user_id` + Row Level Security
- Trips can be shared via a `share_token` (UUID) — read-only public URL
- The existing `here-you-go.html` auth hash approach is replaced by real Supabase Auth

## Caching Strategy

| Data | Cache | TTL |
|---|---|---|
| trip_segments | SWR stale-while-revalidate | 60s |
| Flight status | Supabase (via API route) | 10 min |
| Currency rates | localStorage | 6 hours |
| Places/maps | No cache (Leaflet tiles cached by browser) | — |

## Deployment

- **App**: Vercel (auto-deploy from `main` branch)
- **Database**: Supabase hosted (existing project or new)
- **Email inbound**: Postmark → `https://tripkit.app/api/import/email`
- **Domain MX record**: `import@tripkit.app` → Postmark
- **Storage**: Supabase Storage bucket `trip-imports` (private, signed URLs)
