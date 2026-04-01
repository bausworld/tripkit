# Roadmap

## Guiding Principles

- Ship working software at the end of every phase
- Never auto-commit parsed data — always go through user review
- The existing `here-you-go.html` UI is the design target; match it or exceed it
- Mobile-first throughout

---

## Phase 0 — Foundation (Week 1)
*Goal: authenticated Next.js app that renders a dynamic itinerary from DB*

- [ ] `npx create-next-app@latest tripkit --typescript --tailwind --app`
- [ ] Connect Supabase (existing project or new)
- [ ] Supabase Auth — Google OAuth + magic link email
- [ ] Database migrations: `trips`, `trip_segments`, `import_jobs`, `flight_status_cache`
- [ ] Seed one trip manually (port current Chad trip data to DB as SQL fixtures)
- [ ] Dynamic itinerary render — fetch `trip_segments`, group by day, render cards
  - Port existing card CSS/HTML to React components (`FlightCard`, `HotelCard`, `ActivityCard`)
  - Match visual design of `here-you-go.html` exactly
- [ ] Tab navigation working (Itinerary, Checklist, Tracker, Places, Souvenirs)
- [ ] Deploy to Vercel

**Exit criteria:** The Chad trip renders identically from DB instead of hardcoded HTML.

---

## Phase 1 — Email Import (Weeks 2–3)
*Goal: forward a booking email, see it in your itinerary after review*

- [ ] Postmark account + domain MX setup (`import.tripkit.app`)
- [ ] `/api/import/email` route — Postmark webhook handler
  - Verify Postmark signature
  - Associate email to user via `To:` address format (`{userId}@import.tripkit.app`)
  - Pre-process text
- [ ] Known-sender regex extractors (start with top 5):
  - `booking.com`
  - `expedia.com`
  - `qatarairways.com`
  - `emirates.com`
  - `airbnb.com`
- [ ] GPT-4o fallback parser
- [ ] Zod validation of parsed output
- [ ] Write to `import_jobs` (status: `pending_review`)
- [ ] In-app notification badge on "Imports" page
- [ ] **Review UI** — show parsed segments as preview cards, editable fields, Accept/Reject
- [ ] On Accept → write to `trip_segments`
- [ ] Email confirmation to user: "We found X items — review here →"
- [ ] Test with 20+ real booking confirmation emails (fixtures)

**Exit criteria:** Forward a Qatar Airways confirmation email. Review, confirm. See the flight in the itinerary.

---

## Phase 2 — PDF / Image Import (Week 4)
*Goal: drag-drop a PDF or screenshot and get the same flow as email*

- [ ] Supabase Storage bucket `trip-imports` (private)
- [ ] `/api/import/file` route — multipart upload handler
- [ ] `pdf-parse` integration for born-digital PDFs
- [ ] Google Document AI integration for scanned PDFs + images
- [ ] Detect scanned vs native (text length heuristic)
- [ ] Feed extracted text into same `parse-booking` logic as email
- [ ] Upload UI — drag-and-drop zone on `/trips/[id]/import`
- [ ] Show file processing status (polling `import_jobs`)
- [ ] Handle password-protected PDFs gracefully (reject with clear message)

**Exit criteria:** Upload a hotel booking PDF. Review, confirm. See the hotel in the itinerary.

---

## Phase 3 — Flight Status (Week 5)
*Goal: live gate/delay info on flight cards within 48 hours of departure*

- [ ] AeroDataBox RapidAPI account + key
- [ ] `/api/flight-status` route with `flight_status_cache` layer
- [ ] Client-side polling: SWR with 10-minute revalidation for near-future flights only
- [ ] Flight card UI update — show delay badge, gate, terminal
- [ ] Push notification (Web Push API) when status changes by > 15 mins
  - Service worker already in place from PWA work
  - Subscribe on first flight status view
- [ ] Alert logic: delay > 30min → yellow notification; cancellation → red

**Exit criteria:** A flight within 24 hours shows real-time gate and delay info. Status change triggers a browser notification.

---

## Phase 4 — Multi-Trip Dashboard (Week 6)
*Goal: users can create multiple trips and manage them*

- [ ] `/app/dashboard` — list of user's trips
- [ ] "New trip" flow — name, dates, budget, destination cities
- [ ] Trip settings — edit budget, trip name, cover emoji
- [ ] Share link (`/trips/[shareToken]`) — read-only public view
- [ ] Trip deletion with confirmation
- [ ] Migrate `trip_transactions` and `trip_souvenirs` to be `trip_id`-scoped

**Exit criteria:** A new user can sign up, create a trip, import bookings, and share a read-only link.

---

## Phase 5 — Polish & Scale (Week 7–8)
*Goal: product-quality UX, ready for beta users*

- [ ] Onboarding flow — empty state with "Forward your first booking →" CTA
- [ ] Regex extractors expanded to 15+ senders (cover top airlines + booking sites)
- [ ] Duplicate detection (same `confirmation_ref` already in DB → warn user)
- [ ] Dark/light mode toggle
- [ ] Mobile PWA polish — install prompt, offline handling
- [ ] Error states everywhere (network errors, parse failures, empty trips)
- [ ] Analytics (Plausible or PostHog) — track import success rate, error types
- [ ] Invite / waitlist page at `tripkit.app`

---

## Deferred (Post-Launch)

- Apple Wallet / Google Wallet pass generation for flights
- Calendar sync (ICS export)
- AI trip suggestions ("You have a free day in Bangkok — here are 5 activities")
- Group trips (multiple travelers, split expenses)
- Native mobile app (Capacitor wrapping the PWA)
- WhatsApp bot interface ("Forward your booking to +1-xxx")

---

## Known Risks

| Risk | Mitigation |
|---|---|
| GPT-4o parsing accuracy < 95% | Fixture test suite; user review step required |
| Postmark email routing reliability | Monitor with alerts; fallback file upload always available |
| AeroDataBox rate limits | Cache aggressively; only poll within 48h window |
| OpenAI API downtime | Queue import jobs; retry on next request; never block UX |
| Users forwarding non-booking emails | GPT returns `[]`; show "nothing found" message gracefully |
| GDPR / email content privacy | Store only extracted structured data; delete raw email text after 30 days |
