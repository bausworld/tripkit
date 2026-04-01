# External APIs

## Email Inbound — Postmark

**Purpose:** Receive forwarded booking confirmation emails from users.

**Setup:**
1. Create Postmark account → Inbound domain
2. Set MX record: `import.tripkit.app` → `inbound.postmarkapp.com`
3. Configure webhook URL: `https://tripkit.app/api/import/email`
4. Validate inbound signature header in route handler

**Webhook payload (relevant fields):**
```json
{
  "From": "no-reply@booking.com",
  "To": "import@tripkit.app",
  "Subject": "Booking confirmation #1234567890",
  "TextBody": "...",
  "HtmlBody": "...",
  "Attachments": []
}
```

**Pricing:** $15/mo (includes 10k sends). First 100 inbound free.

**Alternative:** SendGrid Inbound Parse — free tier but webhook is less reliable.

---

## PDF / OCR — Google Document AI

**Purpose:** Extract text from scanned PDFs and screenshots (born-digital PDFs handled by `pdf-parse` first).

**Processor to use:** `FORM_PARSER_PROCESSOR` — handles tables and structured layouts well for itinerary PDFs.

**Setup:**
1. Google Cloud project → enable Document AI API
2. Create processor in `us` or `eu` region
3. Service account with `documentai.apiCaller` role
4. Store credentials in `GOOGLE_APPLICATION_CREDENTIALS` env var

**API call:**
```typescript
import { DocumentProcessorServiceClient } from '@google-cloud/documentai';

const client = new DocumentProcessorServiceClient();
const [result] = await client.processDocument({
  name: `projects/${PROJECT}/locations/us/processors/${PROCESSOR_ID}`,
  rawDocument: {
    content: Buffer.from(pdfBytes).toString('base64'),
    mimeType: 'application/pdf',  // or 'image/jpeg', 'image/png'
  },
});
const text = result.document?.text ?? '';
```

**Pricing:** $1.50 per 1,000 pages. A typical itinerary PDF is 1–3 pages → **$0.002–$0.005 per import**.

**Alternative:** AWS Textract — same price, slightly different API. Pick based on existing cloud vendor.

---

## AI Parsing — OpenAI GPT-4o

**Purpose:** Parse raw text (email or PDF) into structured `ParsedSegment[]`.

**Model:** `gpt-4o` (not `gpt-4o-mini` — accuracy matters here)

**Key settings:**
```typescript
{
  model: 'gpt-4o',
  response_format: { type: 'json_object' },
  temperature: 0,        // must be deterministic
  max_tokens: 2000,
}
```

**Pricing:** $2.50/1M input tokens + $10/1M output tokens.
- Avg email: ~1,200 tokens → **$0.003–$0.006 per parse**
- 1,000 imports/month → **~$5**

**Rate limits:** 10,000 RPM on Tier 1. Not a concern at launch.

**Fallback:** If OpenAI is down, queue the job and retry in 5 minutes. Never drop an import silently.

---

## Flight Status — AeroDataBox (RapidAPI)

**Purpose:** Real-time flight status — delays, gate changes, cancellations.

**When to call:**
- When a flight's `day_date` is within 48 hours of `now()`
- Cached in `flight_status_cache` for 10 minutes
- Polled by client via `/api/flight-status?flight=QR007&date=2026-04-18`

**API endpoint:**
```
GET https://aerodatabox.p.rapidapi.com/flights/number/{flightNumber}/{date}
```

**Response fields used:**
```typescript
{
  departure: {
    scheduledTime: { local: "2026-04-18 14:30" },
    revisedTime: { local: "2026-04-18 15:10" },   // actual/estimated
    gate: "C22",
    terminal: "3",
  },
  arrival: {
    scheduledTime: { local: "2026-04-18 22:15" },
    revisedTime: { local: "2026-04-18 22:55" },
    gate: "A14",
    baggageBelt: "7",
  },
  status: "Delayed",    // "Scheduled" | "Delayed" | "Cancelled" | "Landed"
  location: { pressureAlt: 35000 }  // in-flight
}
```

**Route handler (cached proxy):**
```typescript
// /api/flight-status/route.ts
export async function GET(req: Request) {
  const { flight, date } = parseParams(req);

  // Check cache first
  const cached = await supabase
    .from('flight_status_cache')
    .select('*')
    .eq('flight_number', flight)
    .eq('flight_date', date)
    .gte('fetched_at', new Date(Date.now() - 10 * 60 * 1000).toISOString())
    .single();

  if (cached.data) return Response.json(cached.data);

  // Fetch fresh
  const res = await fetch(
    `https://aerodatabox.p.rapidapi.com/flights/number/${flight}/${date}`,
    { headers: { 'X-RapidAPI-Key': process.env.AERODATABOX_API_KEY! } }
  );
  const data = await res.json();

  // Cache it
  await supabase.from('flight_status_cache').upsert({
    flight_number: flight,
    flight_date: date,
    status: data[0]?.status,
    departure_gate: data[0]?.departure?.gate,
    delay_mins: calculateDelayMins(data[0]),
    raw_response: data,
  });

  return Response.json(data);
}
```

**Pricing:** Free tier: 500 calls/mo. Basic: $0.0007/call (~$7 per 10,000).
- Most users fly 10–15 flights per trip. Status only fetched within 48h window.
- 100 active users × 12 flights × 4 polls per flight = ~4,800 calls/mo → **free tier covers early launch**

**Alternative:** FlightAware AeroAPI — more reliable, $0.01/call, better for airlines with complex codeshares.

---

## Geocoding — Nominatim (OpenStreetMap)

**Purpose:** City name → lat/lng for map pins.

**Free, no API key.** Rate limit: 1 request/second.

```
GET https://nominatim.openstreetmap.org/search?q=Bangkok,Thailand&format=json&limit=1
User-Agent: TripKit/1.0 (contact@tripkit.app)  ← required by ToS
```

**Usage notes:**
- Run geocoding async after import, not in the critical path
- Cache results in `trip_segments.lat/lng` permanently — no need to re-geocode
- Must include a descriptive User-Agent header per Nominatim ToS

---

## Currency Rates — Open Exchange Rates

**Purpose:** Live exchange rates for the currency converter and USD normalization.

**Free tier:** 1,000 requests/month, hourly updates.

```
GET https://openexchangerates.org/api/latest.json?app_id={KEY}&symbols=THB,EUR,GBP,ZAR,MZN,AED,QAR
```

**Current approach** (from `here-you-go.html`): hardcoded rates. Replace with a 6-hour cached fetch.

**Alternative:** Frankfurter.app — completely free, no key, ECB rates (EUR-based only).

---

## Summary Table

| Service | Purpose | Free Tier | Est. Monthly Cost (100 users) |
|---|---|---|---|
| Postmark Inbound | Email receiving | 100 emails free | $15/mo flat |
| OpenAI GPT-4o | Booking parsing | None | ~$5 |
| Google Document AI | PDF/scan OCR | $300 credit | ~$1 |
| AeroDataBox | Flight status | 500 calls | Free at launch |
| Nominatim | Geocoding | Unlimited | Free |
| Open Exchange Rates | Currency | 1k/mo | Free |
| Supabase | DB + Auth + Storage | 500MB / 50k MAU | Free |
| Vercel | Hosting | 100GB bandwidth | Free |
| **Total** | | | **~$21/mo** |
