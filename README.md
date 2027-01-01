# Baghban: Personal Garden Management System

Baghban is a personal garden management system  for a vegetable garden. It keeps track of the plot, the crops in each bed, and a calendar of sowings, care, pests, harvests, and notes. The home page is a briefing: the weather at that place, what is in the ground, and what the next two weeks ask for.

## What you can do

- **Home** — garden name and place, current weather, wind, sunrise, sunset, and moon, plus crops currently growing (each sowing of a crop sown again in the same place, with days left until harvest), today's plans, the next 14 days, this season's harvest, and a photo gallery.
- **Planner** — draw beds, pots, planters, and obstacles on a scaled plot, and assign crops to beds.
- **Calendar** — record sowing, care, pest control, harvest, uproot, and diary entries, with optional photos and recurring care rules.
- **Crops** — a catalogue of vegetables, herbs, flowers, and fruit, with spacing, sun, water, and companion notes.
- **Inventory** — stock of seeds, fertilisers, tools, and other supplies, with quantity, purchase details, location, tags, notes, and archive.
- **Setup** — garden name, size, latitude and longitude, plot calibration, uproot-all, and reset. The server derives the timezone from that point.

Weather comes from [Yr](https://developer.yr.no/), through the Norwegian Meteorological Institute's location forecast. No API key is required. Sunrise, sunset, and the moon are calculated on the server. The home-page map is a static [OpenStreetMap](https://www.openstreetmap.org/) thumbnail of the saved coordinates.

## Deploy with Docker

The public image syncs `master` from GitHub on each start and serves the site on port 6060. No registry login or git token is required.

### 1. Install Docker

Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) and start it.

### 2. Download the setup file

1. Create a new folder on your Desktop called **baghban**.
2. **[Click here to download the setup file](https://raw.githubusercontent.com/tariquesani/baghban/master/docker/docker-compose.yml)** (if it opens as text in your browser, right-click the page and choose **Save As...**).
3. Save the file inside your **baghban** folder (make sure it is named `docker-compose.yml` and not `docker-compose.yml.txt`).

### 3. Start the app

Open your terminal inside the **baghban** folder and run:

```bash
docker compose up -d
```

The first start clones the app, installs packages, and builds the site, so it can take several minutes.

### 4. Open Baghban

Open [http://127.0.0.1:6060](http://127.0.0.1:6060) and sign in with **`admin` / `admin`**. Change the password in **Settings → Account**.

The garden is stored in the `baghban-data` folder next to `docker-compose.yml`. CasaOS users should follow [docker/README.md](docker/README.md).

## Screenshots

**Home** — weather, map, crops in the ground, and the day's tasks.

![Home dashboard with weather, map, growing crops, overdue care, and today's tasks](docs/screenshots/home.png)

**Planner** — beds, pots, and planters on the scaled plot.

![Planner canvas with beds and planters drawn on the plot photo](docs/screenshots/planner.png)

**Calendar** — sowings, care, pests, and harvests across the year.

![Calendar grid for December 2026 with care and harvest marks](docs/screenshots/calendar.png)

**Crops** — catalogue details for spacing, sun, water, and companions.

![Crops catalogue with Capsicum selected](docs/screenshots/crops.png)


## Coming Soon

- **Crop rotation** — the plant family that grew in each bed, with a warning when the same family returns too soon.
- **Sun and shade** — full sun, partial shade, and shade marked on the plan.
- **Season plans** — a saved layout for each growing season, kept alongside the one before it.
- **Local planting windows** — suggested sowing and transplanting dates for this garden's climate.
- **Weather-aware care** — a watering task held back when rain is already on the way.

## Backup and restore

There is no in-app export yet. Back up the whole data folder with any tool you like (zip, copy, host backup). That folder holds both the database and the photos; copying only `baghban.db` leaves photos behind.

| Setup | Path to back up |
|-------|-----------------|
| Local development | `backend/data/` |
| Docker Compose | `baghban-data/backend/data/` next to `docker-compose.yml` |
| CasaOS | `/DATA/AppData/baghban/backend/data/` |

If you set `BAGHBAN_DB`, back up that database file and the `photos/` directory beside it.

Prefer a quiet moment or a stopped API so the zip is consistent. To restore, replace the data folder with the backup and restart the API or container.

## Stack

- Frontend: [Svelte 5](https://svelte.dev/), [Vite](https://vite.dev/), and [Tailwind CSS](https://tailwindcss.com/)
- Backend: [FastAPI](https://fastapi.tiangolo.com/) and SQLite
- Sun and moon: [Astral](https://astral.readthedocs.io/)
- Timezone from coordinates: [timezonefinder](https://timezonefinder.readthedocs.io/)

The app is English only. One database holds one garden.

## Requirements

To deploy with Docker:

- Docker

To develop locally:

- Python 3.10 or newer
- Node.js 20.19 or newer (or Node.js 22.12+)
- npm

## Local development

Start the API and the frontend in two terminals. The Vite dev server proxies `/api` to the API.

### API

From `backend`:

```bash
python -m venv .venv
```

Windows (PowerShell):

```powershell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app:app --host 127.0.0.1 --port 8000
```

macOS and Linux:

```bash
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app:app --host 127.0.0.1 --port 8000
```

The database is created on first run at `backend/data/baghban.db`. Photos are stored beside it in `backend/data/photos/`. Both are local and are not part of the repository. Set `BAGHBAN_DB` to use a different database file.

### Authentication

Every `/api` route except login and logout requires auth. On first boot the app is ready with no auth env vars:

- Login defaults to **`admin` / `admin`** (change this in **Settings → Account**).
- A session secret and API token are written beside the database as `session.secret` and `api.token` (under `backend/data/` by default). The token is also logged once when it is first created.

The browser uses username/password login and a long-lived HttpOnly session cookie (`baghban_session`, 30 days, `SameSite=Lax`, not `Secure` so it works on HTTP home LAN). Scripts use a bearer token. An empty `Authorization: Bearer` header is rejected with a clear error.

Optional overrides (non-empty values win over the files / defaults):

| Variable | Role |
|----------|------|
| `BAGHBAN_USERNAME` | Initial login name if the auth row is still empty |
| `BAGHBAN_PASSWORD` | Initial login password if the auth row is still empty |
| `BAGHBAN_API_TOKEN` | API bearer token instead of `api.token` |
| `BAGHBAN_SESSION_SECRET` | Cookie signing secret instead of `session.secret` |

Example script call (token from the generated file or env):

```bash
curl -H "Authorization: Bearer $(tr -d '\n' < backend/data/api.token)" http://127.0.0.1:8000/api/garden
```

Without TLS on the LAN, anyone who can read network traffic or the browser cookie store can impersonate the session. Prefer a trusted network.

### Frontend

From `frontend`:

```bash
npm install
npm run dev
```

Open [http://127.0.0.1:5173](http://127.0.0.1:5173).

To serve a production build of the frontend:

```bash
npm run build
npm run preview
```

The preview server still expects the API on port 8000. After `npm run build`, the API also serves `frontend/dist` on its own port, so opening that address loads the app.

## Tests

API tests, from `backend` with the virtual environment active:

```bash
pytest
```

Frontend domain tests, from `frontend`:

```bash
node --test src/lib/domain
```

## Layout

```
backend/    FastAPI app, SQLite schema, and API tests
frontend/   Svelte app (planner canvas, pages, and domain tests)
docker/     Public Compose file, CasaOS Compose file, and runtime image
```

Save a location on Setup before Home can show weather, sunrise, and the map. With no coordinates, the clock, timezone, and moon still appear.

## Credits

Baghban began as inspiration from [mvrieperry/garden-planner](https://github.com/mvrieperry/garden-planner), a browser-based garden planning tool whose canvas planner was the starting point for this project.
