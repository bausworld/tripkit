# Database Schema

All tables live in Supabase (Postgres). Every user-owned table has RLS enabled.

## Core Tables

### `users` (managed by Supabase Auth)
Built-in. Extended via `profiles` if needed.

---

### `trips`
One row per trip. Top-level container for everything.

```sql
create table trips (
  id            uuid primary key default gen_random_uuid(),
  user_id       uuid references auth.users(id) on delete cascade,
  name          text not null,                    -- "Around the World 2026"
  start_date    date not null,
  end_date      date not null,
  budget_usd    numeric(10,2),
  home_city     text,                             -- departure city
  share_token   uuid default gen_random_uuid(),   -- public read-only URL token
  cover_emoji   text default '✈️',
  created_at    timestamptz default now()
);

alter table trips enable row level security;
create policy "owner access" on trips
  using (auth.uid() = user_id);
create policy "public share read" on trips
  for select using (share_token is not null);   -- token validated in app layer
```

---

### `trip_segments`
Every flight, hotel, activity, transfer — the heart of the itinerary.

```sql
create type segment_type as enum (
  'flight', 'hotel', 'activity', 'transfer', 'ferry', 'train', 'note'
);

create table trip_segments (
  id               uuid primary key default gen_random_uuid(),
  trip_id          uuid references trips(id) on delete cascade,
  type             segment_type not null,
  day_date         date not null,
  sort_order       int default 0,               -- within day, if times unknown

  -- Display
  title            text not null,               -- "QR 007 · DOH → BKK"
  subtitle         text,                        -- "Economy · 7h 45m"
  city             text,
  country          text,
  icon             text,                        -- emoji override

  -- Times
  start_time       time,
  end_time         time,
  timezone         text,                        -- "Asia/Bangkok"
  duration_mins    int,

  -- Confirmation
  confirmation_ref text,                        -- "XYC6MV"
  carrier          text,                        -- "Qatar Airways"
  flight_number    text,                        -- "QR 007" — used for status lookup

  -- Cost
  cost_usd         numeric(10,2),
  cost_local       numeric(10,2),
  cost_currency    char(3),                     -- "THB"
  cost_note        text,                        -- "included in Airlink ticket"

  -- Rich content
  notes            text,
  directions       text,
  address          text,
  lat              numeric(10,7),
  lng              numeric(10,7),

  -- Meta
  metadata         jsonb,                       -- anything else: seat, meal, loyalty#
  raw_source       text,                        -- original email/PDF text for debugging
  parsed_by        text,                        -- 'regex:booking.com' | 'gpt-4o' | 'manual'
  confirmed        boolean default false,       -- user confirmed parsed data
  created_at       timestamptz default now()
);

create index on trip_segments (trip_id, day_date, sort_order);
alter table trip_segments enable row level security;
create policy "trip owner access" on trip_segments
  using (trip_id in (select id from trips where user_id = auth.uid()));
```

---

### `import_jobs`
Tracks every import attempt — email forward or file upload.

```sql
create type import_status as enum (
  'pending', 'processing', 'pending_review', 'accepted', 'failed'
);

create type import_source as enum ('email', 'pdf', 'image');

create table import_jobs (
  id             uuid primary key default gen_random_uuid(),
  user_id        uuid references auth.users(id) on delete cascade,
  trip_id        uuid references trips(id) on delete set null,
  status         import_status default 'pending',
  source_type    import_source not null,

  -- Raw input
  raw_input      text,                    -- email body or extracted PDF text
  file_path      text,                    -- Supabase Storage path if file upload
  sender_email   text,                    -- for email imports
  subject        text,

  -- Parsed output (before user confirms)
  parsed_result  jsonb,                   -- array of BookingSegment objects
  segments_count int,
  parsed_by      text,

  -- Errors
  error_message  text,

  created_at     timestamptz default now(),
  updated_at     timestamptz default now()
);

alter table import_jobs enable row level security;
create policy "owner access" on import_jobs
  using (auth.uid() = user_id);
```

---

### `trip_transactions` (existing — minor additions)
Already in production. Add `trip_id` foreign key.

```sql
alter table trip_transactions add column trip_id uuid references trips(id);
create index on trip_transactions (trip_id);
```

---

### `trip_souvenirs` (existing — minor additions)

```sql
alter table trip_souvenirs add column trip_id uuid references trips(id);
create index on trip_souvenirs (trip_id);
```

---

### `flight_status_cache`
Avoid hammering AeroDataBox. Cache per flight per day.

```sql
create table flight_status_cache (
  id              uuid primary key default gen_random_uuid(),
  flight_number   text not null,
  flight_date     date not null,
  status          text,                   -- 'on_time' | 'delayed' | 'cancelled'
  departure_gate  text,
  arrival_gate    text,
  delay_mins      int,
  raw_response    jsonb,
  fetched_at      timestamptz default now(),
  unique (flight_number, flight_date)
);

-- No RLS — read by service role only via API route
```

---

## Parsed Segment Schema (Zod / TypeScript)

The shape GPT-4o is instructed to return, and what gets written to `parsed_result` in `import_jobs`:

```typescript
type ParsedSegment = {
  type: 'flight' | 'hotel' | 'activity' | 'transfer' | 'train' | 'ferry';
  day_date: string;           // ISO: "2026-04-18"
  title: string;
  subtitle?: string;
  city?: string;
  country?: string;
  start_time?: string;        // "14:30"
  end_time?: string;
  confirmation_ref?: string;
  carrier?: string;
  flight_number?: string;
  cost_usd?: number;
  cost_local?: number;
  cost_currency?: string;
  notes?: string;
  address?: string;
};
```

---

## Migration Notes

- Run migrations in order via Supabase Dashboard > SQL Editor
- All new tables: enable RLS immediately
- `trip_transactions` and `trip_souvenirs` already exist — use `alter table` to add `trip_id`, then backfill with a default/first trip for existing data
