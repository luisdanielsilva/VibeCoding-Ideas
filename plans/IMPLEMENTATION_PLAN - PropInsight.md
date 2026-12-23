# Braga Housing Tracker — Build Plan

Personal analysis tool that collects **idealista.pt sale and rental listings for Braga city**, stores them with full history in SQLite, links relisted or duplicate homes, and reports **price drops** and **time on market**. It only gathers data: rental yield and other derived calculations belong to a separate project that reads this database.

> **Compliance/risk note:** idealista's terms require written authorisation for automated collection, and an API access request has already been sent. The tool stores no personal data (no agent names, phones or descriptions) to stay clear of GDPR issues.

---

## 1. Scope

| Item | Decision |
|---|---|
| Source | idealista.pt search result pages (source adapter is swappable: idealista API, another portal, or agency feeds plug into the same interface) |
| Area | Braga city (concelho de Braga), all parishes **exactly as idealista names them** — no grouping |
| Deal types | Sale and rent |
| Property types | Apartments **and** houses — collected together, **never mixed in one statistic** |
| Use | Personal analysis only; not published |
| Host | Existing small Linux VPS (on a private network) |
| Stack | TypeScript (Node 20+), `undici`, `cheerio`, `better-sqlite3`, `sharp` + pHash/dHash, `@modelcontextprotocol/sdk` (MCP server = the query interface), cron/systemd timer. **No website or dashboard required**; optional Next.js photo-review page only if wanted later (section 8). No headless browser, no Docker |
| Network | Webshare.io rotating residential proxies (section 4) |
| Pacing | Randomised, human-like timing (section 5) |
| Out of scope | Rental yield, valuations, publishing, any personal data |

### Volume estimate

| Metric | Value |
|---|---|
| Listings | ~2,000 sales + ~300 rentals |
| Listings per result page | ~30 |
| Result pages per run | ~77 |
| HTML per run | ~12 MB (≈150 KB/page) |
| Photos | max **5 per listing**, thumbnails ~600 px wide, ~50 KB each |
| First photo backfill | ~575 MB (2,300 × 5 × 50 KB) |
| Ongoing photos | ~150 new listings/week ≈ 38 MB/week |
| Run duration | ~10–20 min with randomised pacing |

---

## 2. Architecture

```
cron (randomised start) → fetch → save raw → parse → validate → match → SQLite → statistics
                                                                    ↓
                                      MCP server (Grok Bot / Claude) = the only required interface
                                      (optional later: photo-review page on a private network)
```

Modules (`src/`):

| Module | Responsibility |
|---|---|
| `source/` | Source adapter interface + idealista HTML adapter. Returns normalised `RawListing` objects. Nothing downstream knows the source |
| `net/` | HTTP client: Webshare proxy dispatcher, session/header management, jitter, retry/backoff, block detection |
| `raw/` | Saves every response gzip-compressed (`data/raw/<run_id>/<page>.html.gz`) so old runs can be re-parsed after a parser fix |
| `parse/` | Prefer embedded JSON (`__NEXT_DATA__`, JSON-LD, inline state); fall back to `cheerio` selectors |
| `validate/` | Rejects a run that looks broken (see 2.1) |
| `photos/` | Downloads first ≤5 photos per **new** listing, stores 600 px WebP thumbnail + 64-bit pHash/dHash |
| `match/` | Price-change detection + relisting/duplicate linking (section 7) |
| `stats/` | Daily aggregates (section 9) |
| `mcp/` | MCP server for Grok Bot / Claude — the primary way to query and inspect everything in the DB, incl. reviewing match pairs (section 10) |
| `web/` *(optional, deferred)* | Minimal side-by-side photo-review page, only if fast keyboard batch review is wanted (section 8) |

### 2.1 Run validation

Mark a run `rejected` (data kept but not used for stats or "gone" detection) if:
- listing count drops > 30% vs the last successful run, or
- > 10% of listings lack price, area, type or parish, or
- any search slice returned 0 results that previously had > 20.

A broken run must never look like a market crash.

### 2.2 Search slicing

Split searches so no single search hits idealista's result cap:
- deal (`venda` / `arrendamento`) × kind (apartments / houses), and further by price band if a slice exceeds ~1,800 results.
- Results sorted by most recent where available.

---

## 3. Schedule

| Setting | Value |
|---|---|
| Default frequency | **Daily** (exact price-drop dates). Weekly is the minimum workable option |
| Start window | Random start between 07:00 and 23:00 Lisbon time (section 5) |
| Gone rule | Listing counted as gone after **2 consecutive missed successful runs** ("gone" ≠ sold) |
| Results timeline | Price snapshot after run 1; price cuts in 4–6 weeks; reliable time on market after ~3 months |

---

## 4. Webshare.io proxy integration

### 4.1 Plan options

| Option | IP source | Billing | Notes |
|---|---|---|---|
| **Rotating Residential** (chosen) | Real home connections, pool 80M+ | Per GB (from ~$3.50/month for 1 GB) | Looks like ordinary home visitors; slower/less consistent |
| Static Residential | ISP-registered, fixed | Per IP | Middle ground; good for sticky sessions |
| Proxy Server (datacenter) | Datacenter ranges | Per proxy ($2.99/month for 100) | Fast, easily recognised as servers; use for dev/testing |
| Free | 10 shared datacenter proxies, 1 GB/month | Free | Development only |

Chaining proxies doesn't help: the site only sees the **last hop**, so the residential exit is what matters.

### 4.2 Bandwidth sizing (residential is billed per GB)

| Item | Per run | Daily runs / month | Weekly runs / month |
|---|---|---|---|
| Result pages (~77 × 150 KB) | ~12 MB | ~360 MB | ~50 MB |
| New-listing photos (~20/day × 5 × 50 KB) | ~5 MB | ~150 MB | ~40 MB |
| Retries / overhead (+20%) | — | ~100 MB | ~20 MB |
| **Total ongoing** | | **~0.6 GB** | **~0.1 GB** |
| One-off photo backfill | | +575 MB | +575 MB |

**Recommendation:** 1 GB residential plan for ongoing use; buy a 2–3 GB month (or fetch photos via a datacenter/direct route) for the initial backfill. Block images/fonts/CSS — only fetch HTML and the specific photo URLs. Request `Accept-Encoding: gzip, br` to cut transfer.

### 4.3 Configuration (env vars, `.env` — never committed)

```bash
WEBSHARE_MODE=residential           # residential | datacenter | none
WEBSHARE_HOST=p.webshare.io
WEBSHARE_PORT=80
WEBSHARE_USER=xxxxxx-rotate          # "-rotate" suffix = new IP per request
WEBSHARE_PASS=xxxxxx
WEBSHARE_COUNTRY=PT                  # geo-target Portuguese exits if plan allows
WEBSHARE_STICKY_SESSION_MIN=10       # keep one IP for a "browsing session" (0 = rotate every request)
WEBSHARE_API_KEY=xxxxxx              # optional: usage/bandwidth monitoring via Webshare API
PROXY_MAX_GB_PER_MONTH=0.9           # hard budget guard
```

### 4.4 Client

```ts
import { fetch, ProxyAgent } from "undici";

function proxyUrl(sessionId?: string) {
  const { WEBSHARE_USER: u, WEBSHARE_PASS: p, WEBSHARE_HOST: h, WEBSHARE_PORT: port } = process.env;
  // sticky session: user-session-<id>; per-request rotation: user-rotate
  const user = sessionId ? u!.replace(/-rotate$/, "") + "-session-" + sessionId : u!;
  return "http://" + user + ":" + p + "@" + h + ":" + port;
}

export function dispatcherFor(session: Session) {
  return process.env.WEBSHARE_MODE === "none" ? undefined : new ProxyAgent(proxyUrl(session.id));
}
```

### 4.5 Rotation strategy

- **Session = one IP + one header profile + one cookie jar.** A session browses one search slice (e.g. "apartments for sale", pages 1→N), like one visitor would.
- Rotate to a new session (new IP, new header profile, fresh cookies) when a slice ends, after 8–15 random pages, or after 10 minutes (`WEBSHARE_STICKY_SESSION_MIN`).
- Photos: fetched in separate short sessions, a few listings at a time, interleaved between result pages.
- Track per-IP outcomes in `proxy_events`; drop an exit IP for the rest of the run after any 403/CAPTCHA.

### 4.6 Retry / backoff

| Response | Action |
|---|---|
| 200 + valid content | Continue |
| 429 | Wait `Retry-After` or exponential backoff (30 s → 60 s → 120 s, ±30% jitter); rotate session; max 3 retries per page |
| 5xx / timeout / proxy error | Retry up to 3× with backoff 5 s → 15 s → 45 s (±30%), rotating session |
| 403 / CAPTCHA / challenge page | Rotate to new session once after a long pause (2–5 min) |
| 2nd consecutive 403/CAPTCHA, or > 3 in a run | **Stop the run cleanly** (see 5.4) |

---

## 5. Randomised request timing ("human-like" pacing)

Replace the fixed one-request-every-5-seconds pace with randomised timing.

### 5.1 Inter-request delays

- Base delay drawn from a **log-normal distribution**, median ~7 s, clamped to 3–25 s (not uniform — real browsing is skewed).
- Every 5–12 pages: a "reading pause" of 30–120 s.
- 10% chance per session of a longer break (3–8 min).
- Photo requests: 0.5–2 s between photos of the same listing (like a gallery load), then a normal delay.

```ts
function humanDelayMs() {
  const mu = Math.log(7000), sigma = 0.45;
  const z = Math.sqrt(-2 * Math.log(Math.random())) * Math.cos(2 * Math.PI * Math.random());
  return Math.min(25000, Math.max(3000, Math.exp(mu + sigma * z)));
}
```

### 5.2 Randomised start and order

- Cron fires once (e.g. 06:55); the job sleeps a random 0–16 h so the real start falls anywhere between 07:00 and 23:00 Lisbon time. Optionally skip 1 random day in 10 (gone-rule tolerates it).
- Shuffle the order of search slices each run.
- Within a slice, read pages in order (as a person would), but occasionally (~15%) revisit page 1 or jump back one page.
- Spread a run over 10–40 min rather than a tight burst; optionally split into 2 sittings a few hours apart.

### 5.3 Headers and session hygiene

- A small pool of **real, current** desktop/mobile browser header profiles (Chrome, Safari, Firefox — consistent `User-Agent`, `Accept`, `Accept-Language: pt-PT,pt;q=0.9,en;q=0.8`, `sec-ch-ua*` set per profile). One profile per session; never mix within a session.
- Keep cookies per session (cookie jar); first request of a session hits the home or a search landing page before paginated results.
- Send a plausible `Referer` (previous page in the slice).
- Keep header profiles in config so they can be updated as browser versions move.

### 5.4 Stop-on-block safeguards

- Stop conditions: 2 consecutive 403/CAPTCHA responses, > 3 blocks in a run, or proxy budget (`PROXY_MAX_GB_PER_MONTH`) reached.
- On stop: mark run `blocked` (or `partial`), keep everything already saved, **do not** mark unseen listings as gone, log the reason and the last URL, and notify (status file / Grok Bot via MCP `data_status`).
- After a block, the next run waits at least 24 h; two blocked runs in a row pauses the schedule until manually resumed.

---

## 6. Data model (SQLite, WAL mode)

Principles: keep original listings untouched; store links separately so they are **reversible**; price history only on change; no personal data.

```sql
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;

-- One row per collection run
CREATE TABLE runs (
  id              INTEGER PRIMARY KEY,
  started_at      TEXT NOT NULL,                 -- ISO 8601 UTC
  finished_at     TEXT,
  status          TEXT NOT NULL CHECK (status IN ('running','ok','partial','rejected','blocked','failed')),
  source          TEXT NOT NULL DEFAULT 'idealista_html',
  pages_fetched   INTEGER NOT NULL DEFAULT 0,
  listings_seen   INTEGER NOT NULL DEFAULT 0,
  new_listings    INTEGER NOT NULL DEFAULT 0,
  bytes_proxy     INTEGER NOT NULL DEFAULT 0,
  blocks          INTEGER NOT NULL DEFAULT 0,
  error           TEXT
);

-- Raw responses, for reprocessing
CREATE TABLE raw_pages (
  id            INTEGER PRIMARY KEY,
  run_id        INTEGER NOT NULL REFERENCES runs(id),
  url           TEXT NOT NULL,
  slice         TEXT NOT NULL,                   -- e.g. 'sale:apartment:p1'
  http_status   INTEGER NOT NULL,
  fetched_at    TEXT NOT NULL,
  path          TEXT NOT NULL,                   -- data/raw/<run>/<n>.html.gz
  sha256        TEXT NOT NULL
);

-- Groups of listings that are the same physical home
CREATE TABLE properties (
  id              INTEGER PRIMARY KEY,
  created_at      TEXT NOT NULL,
  kind            TEXT NOT NULL CHECK (kind IN ('apartment','house')),
  parish          TEXT NOT NULL,
  rooms           INTEGER,                        -- T0=0, T1=1 ...
  is_new_build    INTEGER NOT NULL DEFAULT 0
);

-- One row per source listing ID
CREATE TABLE listings (
  id               INTEGER PRIMARY KEY,
  source           TEXT NOT NULL DEFAULT 'idealista',
  source_id        TEXT NOT NULL,
  url              TEXT NOT NULL,
  deal             TEXT NOT NULL CHECK (deal IN ('sale','rent')),
  kind             TEXT NOT NULL CHECK (kind IN ('apartment','house')),
  subtype          TEXT,                          -- flat, duplex, penthouse, villa, terraced...
  rooms            INTEGER,
  bathrooms        INTEGER,
  area_gross_m2    REAL,
  area_usable_m2   REAL,
  plot_m2          REAL,                          -- houses
  floor            TEXT,
  parish           TEXT NOT NULL,                 -- exactly as idealista names it
  is_new_build     INTEGER NOT NULL DEFAULT 0,
  agency_type      TEXT CHECK (agency_type IN ('agency','private','developer')), -- no names/phones
  agency_ref       TEXT,                          -- opaque hash of advertiser id, for duplicate detection only
  current_price    INTEGER NOT NULL,              -- EUR (rent = per month)
  first_seen_run   INTEGER NOT NULL REFERENCES runs(id),
  first_seen_at    TEXT NOT NULL,
  last_seen_run    INTEGER NOT NULL REFERENCES runs(id),
  last_seen_at     TEXT NOT NULL,
  gone_at          TEXT,                          -- set after 2 missed successful runs
  missed_runs      INTEGER NOT NULL DEFAULT 0,
  start_unknown    INTEGER NOT NULL DEFAULT 0,    -- 1 if present on the very first run
  property_id      INTEGER REFERENCES properties(id),
  UNIQUE (source, source_id)
);
CREATE INDEX idx_listings_match ON listings(kind, rooms, parish, deal);
CREATE INDEX idx_listings_gone  ON listings(gone_at);

-- New row only when price changes
CREATE TABLE price_history (
  id          INTEGER PRIMARY KEY,
  listing_id  INTEGER NOT NULL REFERENCES listings(id),
  run_id      INTEGER NOT NULL REFERENCES runs(id),
  observed_at TEXT NOT NULL,
  price       INTEGER NOT NULL,
  area_m2     REAL                               -- area at that time (to avoid fake €/m² drops)
);
CREATE INDEX idx_price_listing ON price_history(listing_id, observed_at);

-- First ≤5 photos per listing
CREATE TABLE photos (
  id          INTEGER PRIMARY KEY,
  listing_id  INTEGER NOT NULL REFERENCES listings(id),
  position    INTEGER NOT NULL CHECK (position BETWEEN 1 AND 5),
  source_url  TEXT NOT NULL,
  thumb_path  TEXT NOT NULL,                     -- ~600px WebP
  phash       TEXT NOT NULL,                     -- 64-bit hex
  dhash       TEXT NOT NULL,
  UNIQUE (listing_id, position)
);
CREATE INDEX idx_photos_phash ON photos(phash);

-- Reversible links between listings and properties
CREATE TABLE property_links (
  id            INTEGER PRIMARY KEY,
  listing_id    INTEGER NOT NULL REFERENCES listings(id),
  property_id   INTEGER NOT NULL REFERENCES properties(id),
  linked_by     TEXT NOT NULL CHECK (linked_by IN ('auto','manual')),
  event         TEXT CHECK (event IN ('new','relisted','relisted_price_drop','duplicate','strategy_change')),
  photo_matches INTEGER,
  diff_note     TEXT,                            -- e.g. 'area 95 → 102 m²'
  created_at    TEXT NOT NULL,
  unlinked_at   TEXT                             -- set when undone; stats ignore unlinked rows
);

-- Review queue and decisions
CREATE TABLE match_candidates (
  id            INTEGER PRIMARY KEY,
  new_listing   INTEGER NOT NULL REFERENCES listings(id),
  old_listing   INTEGER NOT NULL REFERENCES listings(id),
  reason        TEXT NOT NULL,                   -- e.g. '3 of 5 photos match'
  photo_matches INTEGER NOT NULL,
  status        TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending','not_sure','decided')),
  created_at    TEXT NOT NULL,
  UNIQUE (new_listing, old_listing)
);

CREATE TABLE match_decisions (
  id            INTEGER PRIMARY KEY,
  candidate_id  INTEGER NOT NULL REFERENCES match_candidates(id),
  listing_a     INTEGER NOT NULL REFERENCES listings(id),
  listing_b     INTEGER NOT NULL REFERENCES listings(id),
  decision      TEXT NOT NULL CHECK (decision IN ('same','different','not_sure')),
  reason_asked  TEXT NOT NULL,
  decided_at    TEXT NOT NULL,
  undone_at     TEXT
);

-- Event log (price changes, gone, relisted...)
CREATE TABLE events (
  id          INTEGER PRIMARY KEY,
  run_id      INTEGER REFERENCES runs(id),
  listing_id  INTEGER REFERENCES listings(id),
  property_id INTEGER REFERENCES properties(id),
  type        TEXT NOT NULL CHECK (type IN ('new','price_drop','price_increase','gone','relisted','relisted_price_drop','duplicate','strategy_change')),
  old_value   TEXT,
  new_value   TEXT,
  created_at  TEXT NOT NULL
);

-- Proxy/network diagnostics
CREATE TABLE proxy_events (
  id          INTEGER PRIMARY KEY,
  run_id      INTEGER NOT NULL REFERENCES runs(id),
  session_id  TEXT NOT NULL,
  exit_ip     TEXT,
  url         TEXT NOT NULL,
  http_status INTEGER,
  outcome     TEXT NOT NULL CHECK (outcome IN ('ok','retry','429','403','captcha','timeout','proxy_error')),
  bytes       INTEGER,
  at          TEXT NOT NULL
);

-- Pre-computed statistics
CREATE TABLE daily_stats (
  date          TEXT NOT NULL,
  deal          TEXT NOT NULL,
  kind          TEXT NOT NULL,
  parish        TEXT NOT NULL,                  -- or '_ALL'
  rooms         INTEGER,                        -- NULL = all
  n             INTEGER NOT NULL,
  low_sample    INTEGER NOT NULL,               -- 1 if n < 10
  median_eur_m2 REAL, p25_eur_m2 REAL, p75_eur_m2 REAL,
  median_price  REAL,
  price_drops   INTEGER, median_drop_pct REAL,
  median_days_on_market REAL,
  new_count INTEGER, gone_count INTEGER,
  PRIMARY KEY (date, deal, kind, parish, rooms)
);

-- Clean views for the MCP server
CREATE VIEW v_properties AS
SELECT p.id AS property_id, p.kind, p.parish, p.rooms,
       MIN(l.first_seen_at) AS first_seen_at,
       MAX(l.last_seen_at)  AS last_seen_at,
       MAX(CASE WHEN l.gone_at IS NULL THEN 1 ELSE 0 END) AS active,
       COUNT(l.id) AS listing_count,
       MAX(l.start_unknown) AS start_unknown
FROM properties p
JOIN property_links pl ON pl.property_id = p.id AND pl.unlinked_at IS NULL
JOIN listings l ON l.id = pl.listing_id
GROUP BY p.id;

CREATE VIEW v_price_changes AS
SELECT ph.listing_id, l.property_id, l.deal, l.kind, l.parish, l.rooms, ph.observed_at,
       ph.price,
       LAG(ph.price) OVER (PARTITION BY ph.listing_id ORDER BY ph.observed_at) AS prev_price
FROM price_history ph JOIN listings l ON l.id = ph.listing_id;

CREATE VIEW v_listings AS
SELECT id, source_id, url, deal, kind, subtype, rooms, bathrooms, area_gross_m2, area_usable_m2, plot_m2,
       floor, parish, is_new_build, agency_type, current_price, first_seen_at, last_seen_at, gone_at,
       start_unknown, property_id
FROM listings;

CREATE VIEW v_events     AS SELECT id, run_id, listing_id, property_id, type, old_value, new_value, created_at FROM events;
CREATE VIEW v_daily_stats AS SELECT * FROM daily_stats;
CREATE VIEW v_runs       AS SELECT id, started_at, finished_at, status, pages_fetched, listings_seen, new_listings, bytes_proxy, blocks, error FROM runs;
```

Rules: houses also store plot area; gross and usable area are never mixed in €/m² (use usable when present for both sides, otherwise gross, and record which).

---

## 7. Price changes, relistings and duplicates

### 7.1 Price changes (same listing ID)

Each run compares price with the last `price_history` row; on change, insert a row and an `events` row (`price_drop` / `price_increase`). If area also changed, compare **total price** as well as €/m², so a corrected area isn't reported as a drop.

### 7.2 Photo fingerprints

- Fetch only the **first 5 photos** per new listing (from results page, or open the detail page once if fewer are shown).
- Store 600 px thumbnail + pHash/dHash. Photos match if Hamming distance ≤ 6 bits.
- Compare the 5 photos **in any order** (agencies reorder).
- Ignore any photo hash that appears in > 3 properties (renders, logos, floor plans, building exteriors) — it never counts alone.
- Decision is made by a **script**, not an LLM (free, fast, deterministic). An LLM vision note on doubtful pairs is an optional later add-on; the decision stays manual.

### 7.3 Candidate shortlist

For each new listing: past listings (active, or gone within the last **12 months**) with same kind and rooms, and area within 5%.

### 7.4 Decision rules

"Details" = type, rooms, area (different only if > 2% apart), parish. Price never counts; sale↔rent doesn't count (logged as strategy change, prices never compared).

| Result | Action |
|---|---|
| 5 of 5 photos match, at most one detail differs | **Link automatically** (log the diff, e.g. "area 95 → 102 m²") |
| 5 of 5 match, two or more details differ | Ask (review queue) |
| 5 of 5 match, but new build, or photos also on another active listing with different details | Ask |
| 1–4 match | Ask |
| Either listing has < 5 photos and at least one matches | Ask |
| No photo matches, but parish, type, rooms and **exact** area match, and old listing disappeared within 60 days | Ask (toggle off if too noisy) |
| Anything else | New property |

Until answered, listings stay separate — statistics never include a guess. A pair is never asked twice.

### 7.5 Event classification

| Old listing | New listing | Event |
|---|---|---|
| Gone | Same or higher price | `relisted` |
| Gone | Lower price | `relisted_price_drop` (hidden price drop) |
| Still active | Same deal type | `duplicate` (often another agency) |
| Active or gone | Sale ↔ rent | `strategy_change` |

All linked listings share one `property_id`; time on market and total price drop are measured from the **first** listing. Links are reversible (`unlinked_at`) and stats recompute.

### 7.6 Tuning

Label ~50 pairs by hand before trusting thresholds. Prefer missing a relisting over a wrong link (a wrong link invents a price drop).

---

## 8. Reviewing match pairs

**No website is needed to see or query the database.** Everything — listings, price drops, relistings, time on market, run health and statistics — is queried directly from Grok Bot / Claude through the MCP server (section 10).

### 8.1 Default: review in chat via MCP

- `list_pending_reviews` returns pending pairs with the reason asked (e.g. "3 of 5 photos match"), both listings' details with differences highlighted, and thumbnail URLs for the 5+5 photos (served read-only by the MCP host, signed short-lived links).
- Grok shows the photos side by side in chat; the user answers **Same / Different / Not sure**, and Grok calls `record_review_decision`. `undo_review_decision` reverses one.
- A new listing resembling several old ones is returned as one group (one decision).
- Not sure → pair goes to the end of the queue; listings stay separate until decided.
- `list_auto_links` shows automatic links with one detail different; `unlink_property` undoes one (review during the first month).
- `data_status` includes the pending-review count, so it surfaces in the daily briefing.
- After ~50 decisions, use `match_decisions` to tune the photo threshold.

### 8.2 Optional, deferred: photo-review page

Build only if the user later wants fast keyboard-driven batch review. Small Next.js page on the VPS, **private network only**, same SQLite DB:

| Part | Content |
|---|---|
| Top | Pending pairs and why asked |
| Photos | Old left, new right; matching photos aligned in the same row, unmatched below; click to enlarge both |
| Details | Price, area, type, rooms, parish, agency type, first/last seen; differences highlighted |
| Buttons | **Same**, **Different**, **Not sure**, **Undo** — keys `S`, `D`, `N`, `U`; sticky bar on mobile |

It writes through the same decision functions as the MCP tools, so both stay consistent. It is not a DB browser or dashboard.

---

## 9. Statistics

Statistics are computed into `daily_stats` and served via MCP (`market_stats`, `price_drops`, `time_on_market`), leading with **price drops** and **time on market**, then price levels and supply. No stats web page.

| Metric | Definition |
|---|---|
| Price drops | Count and median % drop per parish × kind × rooms × deal, incl. hidden drops from relistings; per period (week/month) |
| Time on market | Days from first listing of the property to gone; exclude properties with `start_unknown` (present on first run). Report active and completed separately |
| Price level | Median and quartiles (P25/P75) of €/m², and median price |
| Supply | Active count, new, gone, relisted per period |

Rules:
- Group by parish (as on idealista) × kind × rooms × deal. **Apartments and houses never mixed.**
- Use medians, not averages. These are **asking** prices, not sale prices; check against INE municipal medians.
- Small groups are **shown** with their sample size and a "low sample" mark (n < 10), not hidden. Rentals may need a rolling 3-month window.
- Every figure carries its sample size and last successful run date.
- Rental yield is **not** computed here (separate project reads the rental data).

---

## 10. MCP server — the query interface (Grok Bot / Claude)

`Grok Bot / Claude → https://<your-domain>/braga-mcp → MCP server → SQLite`

Replaces any website or dashboard: all inspection and querying happens here. Host it like any other small remote MCP server, with its **own API key**.

### 10.1 Read tools (DB opened read-only)

| Tool | Example |
|---|---|
| `market_stats` | "Median rent for a T2 in São Victor?" (median, P25/P75 €/m², n, low-sample flag) |
| `price_drops` | "Which homes dropped > 5% this month?" (incl. hidden drops from relistings) |
| `time_on_market` | "How long do T3 houses in Nogueiró take to go?" (excludes unknown-start properties) |
| `search_listings` | "T3s under €250,000 listed > 90 days" (filters: deal, kind, parish, rooms, price, area, status, dates) |
| `get_listing` | Full record, price history, photos (thumb links), linked listings |
| `property_history` | "Has this home been relisted?" (all linked listings, events, total drop since first listing) |
| `recent_events` | New / gone / relisted / duplicate / strategy-change events over a period |
| `supply_summary` | Active, new, gone counts by parish × kind × deal |
| `data_status` | Last runs, status (ok/partial/rejected/blocked), pages, blocks, proxy GB used this month, pending reviews |
| `run_query` | Any other question, read-only SQL against views only |

Views exposed to `run_query`: `v_listings` (no raw/proxy columns), `v_properties`, `v_price_changes`, `v_events`, `v_daily_stats`, `v_runs`. Raw tables are not exposed, to avoid double counting relisted homes.

### 10.2 Review tools (narrow writes)

`list_pending_reviews`, `list_auto_links` (read) and `record_review_decision`, `undo_review_decision`, `unlink_property` (write).

- Writes go through a **separate write connection** used only by these tools; they can only insert into `match_decisions`, update `match_candidates.status`, and set/clear `property_links` — never listings, prices or runs.
- Every write is logged with timestamp and is reversible; stats recompute after a change.
- A separate key scope (`MCP_REVIEW_ENABLED`) can turn review writes off, leaving the server fully read-only.

### 10.3 Safety

Read connection opened read-only (`?mode=ro`); max 200 rows; 5 s query timeout; `run_query` rejects anything except a single `SELECT`/`WITH`; own revocable key; HTTPS public endpoint protected by the key; thumbnails served via signed short-lived URLs. WAL mode lets Grok read during runs. Every statistic returns its sample size and last successful run date.

---

## 11. Build order

| Stage | Deliverable | Done when |
|---|---|---|
| 1 | Schema (section 6) + migrations + ~30 invented test listings covering: relisting with price drop, two agencies same home, new development sharing renders, sale → rent, area correction, < 5 photos | Fixtures load; constraints hold |
| 2 | Matching engine (pHash/dHash, rules 7.4, events 7.5, reversible links) | All fixture cases classified correctly; unlink recomputes |
| 3 | Statistics into `daily_stats` + views (section 9) | Figures on fixtures match hand-calculated values; low-sample flags set |
| 4 | MCP server: read tools + review tools (sections 8.1, 10) — run locally against fixtures | Grok/Claude answers the example questions and can decide/undo all fixture review pairs in chat |
| 5 | Network layer: Webshare proxy, sessions, header profiles, jitter, backoff, stop-on-block, bandwidth budget (sections 4–5) | Dry run against a test endpoint shows randomised timings, rotation, clean stop on simulated 403 |
| 6 | idealista source adapter: slicing, raw save, parser (JSON first, cheerio fallback), validation | One full live run stored with ≥ 95% complete fields; re-parse from raw works |
| 7 | Scheduling: cron + random start, gone rule, photo backfill; deploy MCP publicly with key | 7 consecutive runs; no false "gone" spikes; `data_status` reflects them |
| 8 *(optional)* | Photo-review page (section 8.2), only if chat review proves too slow | Batch review by keyboard and phone |

Stages 1–4 need no live source and can start immediately. No website is part of the required build.

---

## 12. Config summary (`.env`)

```bash
DB_PATH=/srv/braga-tracker/data/braga.db
RAW_DIR=/srv/braga-tracker/data/raw
THUMB_DIR=/srv/braga-tracker/data/thumbs
WEBSHARE_MODE=residential
WEBSHARE_HOST=p.webshare.io
WEBSHARE_PORT=80
WEBSHARE_USER=...
WEBSHARE_PASS=...
WEBSHARE_COUNTRY=PT
WEBSHARE_STICKY_SESSION_MIN=10
PROXY_MAX_GB_PER_MONTH=0.9
DELAY_MEDIAN_MS=7000
DELAY_MIN_MS=3000
DELAY_MAX_MS=25000
START_WINDOW=07:00-23:00
MAX_BLOCKS_PER_RUN=3
PHASH_MAX_DISTANCE=6
RELIST_LOOKBACK_DAYS=365
EXACT_AREA_LOOKBACK_DAYS=60
LOW_SAMPLE_N=10
MCP_API_KEY=...
MCP_REVIEW_ENABLED=true          # false = fully read-only server
MCP_MAX_ROWS=200
MCP_QUERY_TIMEOUT_MS=5000
THUMB_URL_TTL_MIN=30
# REVIEW_WEB_ENABLED=false        # optional photo-review page (section 8.2)
```
