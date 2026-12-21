# PoliAule Backend - Architecture

PoliAule's backend: GitHub Actions scrape occupancy, opening hours, graduation days and classroom photos from Politecnico di Milano on a schedule and upload them to Cloudflare R2, and a Cloudflare Worker (`workers/api`) serves them as a versioned REST API at `api.poliaule.com`. The app itself is a static site in its own repository, [PoliAule](https://github.com/SummaCristian/PoliAule), which only ever talks to that API.

---

## System Overview

```mermaid
graph TD
    classDef ci fill:#fde68a,stroke:#f59e0b,color:#713f12
    classDef py fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    classDef api fill:#f3f4f6,stroke:#9ca3af,color:#374151
    classDef store fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef cf fill:#ffedd5,stroke:#f97316,color:#7c2d12
    classDef browser fill:#ede9fe,stroke:#8b5cf6,color:#2e1065

    CRON["Cron Worker<br/>(workers/cron)"]:::cf

    subgraph CI ["GitHub Actions"]
        GHA["Workflows"]:::ci
        PY["scripts/fetch.py<br/>(hourly)"]:::py
        PYOH["fetch_opening_hours.py<br/>(weekly)"]:::py
        PYPH["fetch_photos.py<br/>(monthly)"]:::py
        PYGS["fetch_graduation_sessions.py<br/>(monthly)"]:::py
    end

    POLIMI_PAGE_OCC["onlineservices.polimi.it<br/>occupancy pages"]:::api
    POLIMI_API["PoliMi REST API<br/>(fallback only)"]:::api
    POLIMI_PAGE["polimi.it opening-hours page"]:::api
    POLIMI_PHOTO["PoliMi photo API"]:::api
    POLIMI_PDF["polimi.it calendar page<br/>+ sessions PDF"]:::api
    R2[("R2: poliaule-data")]:::store

    subgraph Delivery ["Delivery"]
        WORKER["API Worker<br/>(workers/api)"]:::cf
        PAGES["Cloudflare Pages<br/>(the PoliAule repository)"]:::cf
        BROWSER["Browser"]:::browser
    end

    CRON -->|workflow_dispatch| GHA
    GHA -->|runs| PY
    GHA -->|runs| PYOH
    GHA -->|runs| PYPH
    GHA -->|runs| PYGS
    PY -->|scrape per Sede/day| POLIMI_PAGE_OCC
    PY -.->|per room, on failure| POLIMI_API
    PYOH -->|scrape| POLIMI_PAGE
    PYPH -->|download| POLIMI_PHOTO
    PYGS -->|scrape| POLIMI_PDF
    PY -->|wrangler r2 object put| R2
    PYOH -->|wrangler r2 object put| R2
    PYPH -->|wrangler r2 object put| R2
    PYGS -->|wrangler r2 object put| R2
    R2 -->|binding| WORKER
    WORKER -->|"/v1/* (JSON, photos)"| BROWSER
    PAGES -->|static HTML/JS/CSS| BROWSER
```

The occupancy job is triggered by the cron Worker via `workflow_dispatch`; the opening-hours, graduation-sessions and photos jobs run on their own GitHub Actions schedules. All four write local files, then upload them to the `poliaule-data` R2 bucket via `wrangler r2 object put`. The API Worker binds that bucket and serves it over HTTP; see [api.md](./api.md) for the exact routes.

`fetch.py` reads the freshly-written `data/opening-hours.json` locally to decide which days to fetch. The browser gets it through `/v1/opening-hours` on the API Worker.

---

## Data Pipeline

### fetch.py

Runs at 3 AM UTC and then hourly from 5 to 19 UTC (about 07:00-20:00 Italian time), and can be triggered manually. The schedule is driven by the
`poliaule-cron` Cloudflare Worker (`workers/cron`), whose Cron Triggers fire a
`workflow_dispatch` on `fetch-occupancy.yml` via the GitHub REST API. GitHub's
own `schedule:` trigger was dropped because scheduled runs fired hours late or
were skipped under load; a dispatched run is queued within seconds. The Worker
needs a `GITHUB_TOKEN` secret (fine-grained PAT, Actions: write) and optionally
`TELEGRAM_BOT_TOKEN`/`TELEGRAM_CHAT_ID` to alert if the dispatch call fails.

For each of the next 7 days it:

1. Reads `data/classrooms.json` to get room IDs.
2. Reads `data/opening-hours.json` to decide which days to fetch: a day is skipped only if every building is closed that weekday, or it falls in a holiday period.
3. For each remaining day, scrapes onlineservices.polimi.it's per-day occupancy page once per Sede (`scripts/fetch_occupation_names.py`, see below). Several campuses share a page: Leonardo and Colombo are both on `MIA`, La Masa and Durando on `MIB`; every other campus with classrooms (Cremona `CRG`, Lecco `LCF`, Mantova `MNI`, Piacenza `PCL`) has its own. Each scraped cell becomes a slot with start/end plus course name/code/professors. 3 retries per page.
4. Falls back to the REST occupancy endpoint (one GET per room) only for the classrooms of a page that failed to scrape after retries, and for classrooms with no row on a healthy page. Classrooms marked `noSchedule` in `classrooms.json` (on neither the page nor the REST API) are never REST-fetched: they keep a page row if one ever appears, and otherwise get `"occupancy": null`, which the frontend shows as unknown rather than free. REST slots carry only start and end, so they are merged with the day file the previous run left (`merge_rest` in `scripts/fetch.py`): REST decides which slots exist, a slot with the same start and end as a cached one keeps its cached course details, any other goes in unlabelled, and a cached slot REST no longer lists is dropped. A REST call that fails keeps the cached occupancy (null only when there is none). A page that fails all its retries is not scraped again on the run's later days (`dead_pages`). Campuses without classrooms aren't scraped at all. In the normal case zero REST calls are made and the whole run takes seconds.
5. Writes one `occupancy/occupation_YYYYMMDD.json` per day locally, mirroring the classrooms structure plus an `occupancy` array of hourly slots, plus `occupancy/list.json`.
6. Deletes stale local files (dates before today).
7. The GitHub Actions workflow uploads all of those files to the `poliaule-data` R2 bucket via `wrangler r2 object put --remote`. A separate R2 lifecycle rule expires occupancy objects a couple of days after they age out of the 7-day window, so nothing needs to explicitly delete stale objects from the bucket.

```mermaid
sequenceDiagram
    participant GHA as GitHub Actions
    participant PY as fetch.py
    participant NAMES as onlineservices.polimi.it
    participant API as PoliMi REST API
    participant FS as local occupancy/
    participant R2 as R2 (poliaule-data)

    GHA->>PY: run
    PY->>PY: fetch_days() - next 7 days (skip days every building is closed, and holidays)
    loop each day
        loop each Sede page (MIA, MIB, CRG, LCF, MNI, PCL, ...)
            PY->>NAMES: GET occupancy page
            NAMES-->>PY: HTML (start/end + course name per room)
            PY-->>PY: wait 0.5s (skipped with --no-delay)
        end
        loop rooms on a failed page, or missing from a healthy one
            PY->>API: GET occupancy/{id}/{date}
            API-->>PY: [{slot}, ...]
            PY-->>PY: wait 0.5s (skipped with --no-delay)
        end
    end
    PY->>FS: write occupation_YYYYMMDD.json × 7 + list.json
    PY->>FS: delete local files older than today
    GHA->>R2: wrangler r2 object put (per file)
```

Rate limiting: 0.5 seconds between calls (skippable via `--no-delay`), 3 retries with 2 seconds backoff on failure. Telegram is only messaged when a run has something to report, since hourly success messages would be noise. It flags any anomaly: a page that errored (possible redesign), a failed REST fallback, or more than 5 rooms missing from a healthy page. See [Cloudflare Workers & R2](#cloudflare-workers--r2) below for what happens to this data next, including how `beta` gets its copy.

### Run logs

Every `fetch.py` run writes `logs/run.json`, a structured summary: start/end time, duration, per-day and per-page row/slot counts, REST calls made, page errors, rooms missing from the page, REST failures, final status and the Telegram message. It is written in a `finally` block, so a crash still produces one (status `crashed`, with the traceback). The workflow uploads it to R2 as `logs/occupancy/YYYY/MM/DD/HH.json` (UTC hour of the run; a manual run in the same hour overwrites it) and as `logs/occupancy/latest.json`. Beta gets its own copies in `poliaule-data-beta` when its backend flag is on.

Before the fetch, the workflow downloads `latest.json` to `logs/previous.json`; `fetch.py` compares each page's slot count for the same date against it and flags a drop below half (when the previous count was at least 20) as an anomaly, catching pages that parse fine but silently lose data. Raw stdout stays in the GitHub Actions run log.

`scripts/read_logs.py` prints these summaries as a table for a date range (it probes the cron hours via `wrangler r2 object get` and caches under `logs/cache/`), or dumps a single run with `--show YYYY/MM/DD/HH`. Set an R2 lifecycle rule on the `logs/` prefix (e.g. 90 days) to keep the bucket tidy; nothing deletes them otherwise.

### fetch_occupation_names.py

Called by `fetch.py` (not run standalone in production, though it has its own CLI for manual testing). This module is the primary occupancy source: it scrapes onlineservices.polimi.it's server-rendered per-day occupancy page, one request per Sede per day, and parses the HTML table directly (no JSON API backs that page). Cells are 15 minutes wide starting at 08:00, so times snap to that grid; bookings starting before 08:00 are rendered by the page anchored at 08:00 with their full duration, so their end time reads an hour late. Known gap: a couple of classrooms in classrooms.json have no row on the page (`scripts/compare_scrape_vs_api.py` measured the scrape at 97% exact agreement with the REST API over a week).

Each parsed slot's name is then split by `parse_occupation_name()` into structured fields, anchored on the course code (a 5-6 digit number) since dash placement around it is inconsistent and integrated courses have extra dashes inside the course name itself:

- Matches a code → `{category: "COURSE", course, code, professors: [...]}`, plus a `section` field when a `"Sez. A"`-style marker is present. During exam sessions the category is `"EXAM"` instead of `"COURSE"` (same fields): Polimi appends `(ESAME)`/`(ORALI)`/`(ULTIMA PROVA IN ITINERE)` straight onto the last professor's name, which gets stripped out and turned into the category rather than left in `professors`.
- No code found (events, tutoring sessions, maintenance blocks, ...) → `{category: "OTHER", raw}`, keeping the untouched string rather than forcing it into a shape that doesn't fit.

A page that fails to scrape after retries, or comes back in an unrecognized shape, makes `fetch.py` fall back to the REST occupancy endpoint (start/end only, no course names) for every classroom on that page, and the run's Telegram message reports the error.

### fetch_opening_hours.py

Runs weekly (Sunday 6 AM UTC), independent of `fetch.py`'s hourly schedule. Scrapes polimi.it's building opening-hours page and writes `data/opening-hours.json`, containing:

- `buildings`: explicit per-building hours, keyed by the building number/code shown on the page (e.g. `"21"`, `"B12"`)
- `campus_defaults`: fallback hours for a whole campus, from the page's "Tutti"/"Tutti gli altri spazi" rows
- `holiday_periods`: closure date ranges parsed from the page's yearly closure announcement
- `default_hours`: last-resort fallback for campuses the page doesn't cover at all (Cremona, Lecco, Mantova)

The page has no JSON/PDF export and can change format without notice, so a parse that looks too small or missing key sections is rejected: the script exits non-zero and leaves the existing `data/opening-hours.json` untouched rather than uploading bad data. The workflow then uploads the resulting file to both `poliaule-data` and `poliaule-data-beta` directly, with no beta-specific gating.

### fetch_graduation_sessions.py

Runs monthly (1st at 6:30 AM UTC); the PDF changes once or twice a year. Finds the "Periodi di lezione e sessioni di laurea" PDF on polimi.it's calendars page, reads its "Sessioni di laurea" table and writes `data/graduation-sessions.json`: one entry per graduation day with the campuses it's held at (schema in [api.md](./api.md#graduation-sessions)).

Both the page and the PDF change without notice (the PDF's file name changes with each revision), so nothing relies on file names, page numbers or column positions. The link is found by its title or text mentioning the sessions, and failing that by downloading every PDF on the page and keeping the ones with the table. Every PDF page mentioning "sessioni di laurea" is read. Each row's cells are classified by content (date, level, campus) from pdfplumber's table cells, with a text-line fallback for a table drawn without cell borders. The campus cell is resolved against `data/classrooms.json`'s primary campuses: "Milano" is every one in Milan, "Poli Territoriali" every one outside it, and the Design School's days are Bovisa's. A parse is rejected (exit non-zero, nothing uploaded) if a date's printed weekday doesn't match it, a date falls outside the academic year, a row has no known level, a campus part isn't recognised, or a document has fewer than 6 rows.

When the page swaps a year's PDF for the next one, the old year's remaining days would disappear, so the workflow first restores the current file from R2 and the script carries over the upcoming days of academic years it no longer finds. Telegram is notified only when the scrape fails, or finds the PDF only by probing every link.

Both `fetch.py` and the frontend resolve a building's hours the same way: an explicit match in `buildings`, else the building's campus in `campus_defaults`, else `default_hours`. `scripts/fetch.py`'s `resolve_building_hours()` and the app's `resolveBuildingHours()` (`available-rooms-script.js` in the PoliAule repository) implement this lookup independently, keyed off the same file, so there's no shared runtime dependency between the Python and JS sides.

### fetch_photos.py

`scripts/fetch_photos.py` resolves and downloads every classroom's photo from PoliMi once a month, uploads changed ones to R2 under `photos/<classroom_id>.jpg`, and serves them through the API Worker at `GET /v1/photos/:id` (keyed by the classroom's own `id`, not PoliMi's internal `idfoto`). Next to each changed photo it writes a thumbnail, `photos/<classroom_id>_thumb.jpg` (640px on the long side, made with Pillow), served at `GET /v1/photos/:id/thumb`; the workflow's `backfill_thumbs` input (`--backfill-thumbs`) also writes thumbnails for unchanged photos, for when R2 is missing them. A `photos/manifest.json` (MD5 per classroom) lets the job skip re-uploading and re-purging photos that haven't changed; it's stored in R2 alongside the photos (`photos/manifest.json`), downloaded at the start of each run and re-uploaded at the end once upload+purge succeed. It is not kept in `actions/cache` because GitHub evicts caches untouched for 7 days, which this monthly job would always exceed.

### JSON schema (abbreviated)

```
occupation_YYYYMMDD.json
└── generated_at, date: "YYYYMMDD"
└── campuses[]
    └── id, name, lat, long, secondary?
    └── buildings[]
        └── name, altName, address, lat, long, idEdificio, secondary?
        └── classrooms[]
            └── id, name, floor, seats, accessible_seats, workstations, idfoto, eventsOnly?, noSchedule?, features[]
            └── occupancy[]          ← added by fetch.py; each entry is a BOOKED slot
                └── { inizio: "HH:MM", fine: "HH:MM" }
                └── + { category: "COURSE" | "EXAM", course, code, professors[], section? }
                      or { category: "OTHER", raw }, plus idrichiesta
                      ← merged in from fetch_occupation_names.py's scrape, when a match exists
```

`data/classrooms.json` has the same structure minus the `occupancy` field; it's the static source of truth for room metadata, edited by hand here. The Deploy Classrooms workflow uploads it to R2 whenever it changes on `beta` or `main`, each branch to its own bucket, so the repository is the only place to edit it. No script generates it.

> Full schema, endpoint paths, and usage examples are in [api.md](./api.md).

---

## Deployment

Work happens on `dev`, goes to `beta` to be tried on the beta environment, then to `main` for production. Each branch is deployed by itself on push:

| Branch | Deploys |
|---|---|
| `beta` | `poliaule-api-beta` (Workers Builds, when `workers/api/` changes) and `data/classrooms.json` to `poliaule-data-beta` (Deploy Classrooms workflow) |
| `main` | `poliaule-api` and `poliaule-cron` (Workers Builds, when their folder changes) and `data/classrooms.json` to `poliaule-data`. The fetch workflows always run `main`'s scripts |

Setup, secrets and day-to-day steps are in [deployment.md](./deployment.md).

### Cloudflare Workers & R2

Two R2 buckets hold the fetched data: `poliaule-data` (prod) and `poliaule-data-beta` (beta). `workers/api` (a Hono app) binds one bucket per environment and serves it as the versioned REST API described in [api.md](./api.md), deployed as `poliaule-api` / `poliaule-api-beta`, on custom domains `api.poliaule.com` / `api-beta.poliaule.com`. It also caches responses at Cloudflare's edge (`caches.default`) so repeat requests for the same URL don't hit R2 at all.

The app picks which API to call by hostname (`api.poliaule.com` on poliaule.com, `api-beta.poliaule.com` elsewhere); see the PoliAule repository's [architecture](https://github.com/SummaCristian/PoliAule/blob/main/docs/architecture.md).

### Keeping beta in sync

Beta's occupancy data isn't independently fetched from PoliMi by default. After the GitHub Actions workflow fetches once for prod, it checks the `BETA_OCCUPANCY_BACKEND_ENABLED` GitHub Actions repository variable:

- **Off (default):** the same files just fetched for `poliaule-data` are re-uploaded to `poliaule-data-beta` as-is, with no second PoliMi request.
- **On:** the workflow additionally checks out the `beta` branch's own copy of `scripts/fetch.py` and runs it as a second pass against PoliMi, uploading its output to `poliaule-data-beta` instead. This is for testing new fetch/transform logic in isolation before merging it into `main`.

Opening hours has no such flag: it always uploads the same fetched output to both buckets.
