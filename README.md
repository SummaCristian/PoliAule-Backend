# PoliAule Backend

The data side of [PoliAule](https://poliaule.com): it scrapes classroom occupancy, opening hours, graduation days and classroom photos from Politecnico di Milano, stores them in Cloudflare R2, and serves them through a small REST API at `api.poliaule.com` (`api-beta.poliaule.com` for beta). The web app itself lives in the PoliAule repository.

| Folder | What it is |
|---|---|
| `scripts/` | The Python scrapers (`fetch.py` for occupancy, plus opening hours, graduation sessions and photos) and the R2 helpers |
| `.github/workflows/` | Run the scrapers on a schedule and upload their output to R2, and deploy `data/classrooms.json` when it changes |
| `workers/api` | The API Worker (Hono), reading from R2 |
| `workers/cron` | Starts the hourly occupancy workflow on time, through `workflow_dispatch` |
| `data/classrooms.json` | The campus, building and classroom list, edited by hand |

- [docs/api.md](docs/api.md): the API's endpoints and response formats
- [docs/architecture.md](docs/architecture.md): how the pieces fit together
- [docs/deployment.md](docs/deployment.md): setting it all up, day-to-day changes, troubleshooting
