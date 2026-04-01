# Parsing Pipeline

The core value prop. Takes an email body or extracted PDF text and returns structured `ParsedSegment[]`.

---

## Pipeline Overview

```
Input (email text or PDF text)
        │
        ▼
1. Pre-process
   └─ Strip HTML, normalize whitespace, truncate to 8k tokens
        │
        ▼
2. Identify sender (email only)
   └─ Match From: header against known-sender registry
        │
        ├─ Known sender → run regex extractor
        │  └─ Returns ParsedSegment[] or null (if extraction fails)
        │
        └─ Unknown sender / regex miss → GPT-4o
           └─ Returns ParsedSegment[]
        │
        ▼
3. Validate with Zod
   └─ Drop invalid segments, flag warnings
        │
        ▼
4. Geocode (async, non-blocking)
   └─ City + country → lat/lng via Nominatim (free, no key needed)
        │
        ▼
5. Write to import_jobs (status: 'pending_review')
        │
        ▼
6. Notify user (email or in-app)
```

---

## Step 1 — Pre-processing

```typescript
function preprocessEmailText(raw: string): string {
  // Prefer text/plain part over HTML
  // Strip reply chains (everything after "On ... wrote:")
  // Normalize Unicode spaces, zero-width chars
  // Collapse whitespace runs
  // Truncate at 8,000 chars (GPT-4o input limit we enforce)
  return cleaned;
}
```

For PDFs:
- Use `pdf-parse` (Node) first — handles born-digital PDFs
- If extracted text < 100 meaningful chars → scanned document → route to Google Document AI
- Document AI returns text blocks with spatial layout — join in reading order

---

## Step 2 — Known-Sender Regex Extractors

These handle the highest-volume senders cheaply and instantly. No AI token cost.

### Sender registry

```typescript
const KNOWN_SENDERS: Record<string, RegexExtractor> = {
  'booking.com':          extractBookingDotCom,
  'expedia.com':          extractExpedia,
  'airbnb.com':           extractAirbnb,
  'kayak.com':            extractKayak,
  'qatarairways.com':     extractQatarAirways,
  'emirates.com':         extractEmirates,
  'britishairways.com':   extractBA,
  'united.com':           extractUnited,
  'delta.com':            extractDelta,
  'aa.com':               extractAmerican,
  'singaporeair.com':     extractSIA,
  'thaiairways.com':      extractThai,
  'marriott.com':         extractMarriott,
  'hilton.com':           extractHilton,
  'ihg.com':              extractIHG,
  'hyatt.com':            extractHyatt,
};
```

### Example — Booking.com regex extractor

Booking.com confirmation emails are highly templated. Key patterns:

```typescript
function extractBookingDotCom(text: string): ParsedSegment[] {
  const segments: ParsedSegment[] = [];

  // Confirmation number
  const ref = text.match(/Booking\.com confirmation number[:\s]+([A-Z0-9]{8,})/i)?.[1];

  // Property name — always on its own line after "Your booking at"
  const name = text.match(/Your booking at\s+(.+)/i)?.[1]?.trim();

  // Check-in / check-out
  const checkin  = text.match(/Check-in[:\s]+(\w+ \d+, \d{4})/i)?.[1];
  const checkout = text.match(/Check-out[:\s]+(\w+ \d+, \d{4})/i)?.[1];

  // Price
  const price = text.match(/Total price[:\s]+([A-Z]{3})\s*([\d,\.]+)/i);

  if (name && checkin) {
    segments.push({
      type: 'hotel',
      day_date: parseDate(checkin),       // "2026-04-18"
      title: name,
      confirmation_ref: ref,
      cost_local: price ? parseFloat(price[2].replace(',','')) : undefined,
      cost_currency: price?.[1],
      notes: `Check-out: ${checkout}`,
    });
  }

  return segments.length ? segments : null; // null = fall through to GPT
}
```

### Fallthrough rule
If regex returns `null` or throws, **always fall through to GPT**. Never silently fail.

---

## Step 3 — GPT-4o Structured Output

Used when no regex extractor matches, or regex returns null.

### System prompt

```
You are a travel booking parser. Extract all flights, hotels, activities, 
and transfers from the provided booking confirmation text.

Return a JSON array of booking objects. Each object must match this schema:
{
  "type": "flight" | "hotel" | "activity" | "transfer" | "train" | "ferry",
  "day_date": "YYYY-MM-DD",
  "title": "concise display title (e.g. 'QR 007 · DOH → BKK')",
  "subtitle": "optional detail line",
  "city": "destination city name",
  "country": "country name",
  "start_time": "HH:MM (24h, optional)",
  "end_time": "HH:MM (optional)",
  "confirmation_ref": "booking reference if present",
  "carrier": "airline or hotel chain name",
  "flight_number": "e.g. QR 007 — required for flights",
  "cost_usd": number or null,
  "cost_local": number or null,
  "cost_currency": "ISO 4217 code or null",
  "notes": "any important details, baggage policy, cancellation, etc."
}

Rules:
- Return [] if no bookings found
- Prefer exact values from the text over inference
- Do not invent confirmation numbers or prices
- If cost is listed in local currency only, set cost_local and cost_currency; leave cost_usd null
- For multi-night hotels, return ONE segment for check-in day only; put checkout date in notes
- Use 24-hour time format
```

### API call

```typescript
const response = await openai.chat.completions.create({
  model: 'gpt-4o',
  response_format: { type: 'json_object' },
  messages: [
    { role: 'system', content: SYSTEM_PROMPT },
    { role: 'user', content: `Parse this booking confirmation:\n\n${cleanedText}` }
  ],
  max_tokens: 2000,
  temperature: 0,         // deterministic — critical for parsing
});

const parsed = JSON.parse(response.choices[0].message.content);
```

### Cost
- ~800 input tokens + ~400 output tokens per email = ~1,200 tokens
- GPT-4o: $0.0025/1k input + $0.01/1k output = **~$0.006 per email**
- 1,000 imports/month = **~$6**

---

## Step 4 — Geocoding

Run async after saving `import_jobs`. Don't block the UX on this.

```typescript
async function geocodeSegments(segments: ParsedSegment[]) {
  for (const seg of segments) {
    if (!seg.city) continue;
    const query = [seg.city, seg.country].filter(Boolean).join(', ');
    const res = await fetch(
      `https://nominatim.openstreetmap.org/search?q=${encodeURIComponent(query)}&format=json&limit=1`,
      { headers: { 'User-Agent': 'TripKit/1.0 (contact@tripkit.app)' } }
    );
    const data = await res.json();
    if (data[0]) {
      seg.lat = parseFloat(data[0].lat);
      seg.lng = parseFloat(data[0].lon);
    }
    await sleep(1100); // Nominatim rate limit: 1 req/sec
  }
}
```

---

## Step 5 — User Review UI

**Never auto-commit parsed segments to the itinerary without user confirmation.**

The review screen shows:
- Each parsed segment as a card (same visual style as the itinerary)
- Fields highlighted yellow where confidence is lower
- Edit buttons on every field
- "Accept All" button → writes to `trip_segments`, marks `import_job` as `accepted`
- "Reject" → marks job as `failed`, notifies us for manual review

This is the trust layer. One bad auto-import destroys a user's trip.

---

## Error Handling

| Scenario | Handling |
|---|---|
| Email from unknown sender, GPT parses 0 segments | Notify user: "We couldn't read this one — try uploading as PDF or enter manually" |
| GPT returns invalid JSON | Retry once, then mark job failed |
| PDF is password-protected | Reject with message: "Remove password protection and re-upload" |
| Image too blurry for Document AI | Reject with message asking for higher quality scan |
| Duplicate import (same confirmation_ref) | Detect and warn before inserting |

---

## Testing

Maintain a fixture library of real booking emails (anonymized):
```
/tests/fixtures/emails/
  booking.com-hotel-amsterdam.txt
  qatar-airways-doh-bkk.txt
  expedia-multi-city.txt
  unknown-small-airline.txt    ← GPT-only path
  airbnb-koh-yao-yai.txt
```

Run parsing tests on every deploy. Target: ≥95% field accuracy on fixture set.
