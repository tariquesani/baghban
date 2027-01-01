# Docker deployment

Baghban runs in a thin container image that syncs application code from GitHub on every start. The garden database and photos stay on the volume mounted at `/app`.

**Web UI:** `http://<host>:6060`

The image and the source repository are public. Pulling and cloning need no GitHub token.

## How it works

On each container start:

1. Clone or hard-reset the source repo into `/app` (the mounted volume)
2. `pip install -r backend/requirements.txt`
3. `npm ci` in `frontend/` when `package-lock.json` changed, then `npm run build`
4. Start uvicorn (`app:app` on port `6060`)

The GHCR image contains Python, Node, git, and the entrypoint script. It does not contain the application code.

| Asset | In GHCR image? | Where it lives |
|-------|----------------|----------------|
| Application code | No | Cloned at runtime into the `/app` volume |
| `backend/data/baghban.db` and `backend/data/photos/` | No | Created by the app on the volume |
| Built frontend (`frontend/dist`) | No | Built on the volume at startup |
| Entrypoint script | Yes | Baked into the image |

Default settings:

- **Image:** `ghcr.io/tariquesani/baghban:master`
- **Source repo:** `https://github.com/tariquesani/baghban.git`
- **Branch:** `master`

`git reset --hard` on startup does not remove gitignored paths. The database, photos, and `node_modules` survive a restart. The entrypoint does not run `git clean`.

## Public Compose

Laptop users can follow the download-and-start steps in the main [README](../README.md). Those steps save [`docker-compose.yml`](docker-compose.yml) into a folder and run `docker compose up -d`. Garden data is stored in `baghban-data/` next to that file.

If you already cloned the repository, run the same command from this directory. Garden data is then stored in `docker/baghban-data/`.

The first start clones the repo, installs Python and npm packages, and builds the frontend. Later restarts skip `npm ci` when `package-lock.json` is unchanged, then rebuild the frontend and start the server.

## CasaOS

Use [`docker-compose.casaos.yml`](docker-compose.casaos.yml). It bind-mounts the CasaOS app folder.

1. In CasaOS, add a **Custom App** using `docker/docker-compose.casaos.yml`
2. Ensure the data directory exists (CasaOS usually creates it on first run):
   - `/DATA/AppData/baghban` → mounted at `/app` in the container
3. Start the app and open `http://<casaos-host>:6060`

### What persists across restarts

The volume holds the synced code and the garden:

- `backend/data/baghban.db` — the garden, beds, crops, and calendar
- `backend/data/photos/` — plot and calendar photos
- `frontend/node_modules/` — reused until the lockfile changes

### Day to day

1. Push to `master`
2. Restart the container (`docker restart baghban` for Compose, `docker restart baghban-main` on CasaOS, or the CasaOS restart button)

The entrypoint pulls `master` and serves the new build. Edits made inside the container are discarded by the hard reset.

## Build and push the image

This is for maintainers. Ordinary deploys pull the published image.

From this directory (`docker/`):

```sh
docker build -f Dockerfile.main -t ghcr.io/tariquesani/baghban:master .
docker push ghcr.io/tariquesani/baghban:master
```

First-time GHCR push: log in with a classic PAT that has **`write:packages`**:

```sh
echo YOUR_GITHUB_PAT | docker login ghcr.io -u tariquesani --password-stdin
```

Rebuild and push this image only when `Dockerfile.main` or `docker-entrypoint-main.sh` changes. Ordinary commits on `master` are picked up by restarting the container.

Never commit the PAT to git or put it in a compose file.

## Environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `BAGHBAN_GIT_REPO` | `https://github.com/tariquesani/baghban.git` | HTTPS clone URL for the source repo |
| `BAGHBAN_GIT_REF` | `master` | Branch or tag to check out |
| `BAGHBAN_GIT_TOKEN` | (unset) | Injected into the clone URL for a private fork |
| `BAGHBAN_USERNAME` | (optional) | Overrides default `admin` on first credential bootstrap |
| `BAGHBAN_PASSWORD` | (optional) | Overrides default `admin` on first credential bootstrap |
| `BAGHBAN_API_TOKEN` | (optional) | Overrides auto-generated `api.token` in the data dir |
| `BAGHBAN_SESSION_SECRET` | (optional) | Overrides auto-generated `session.secret` in the data dir |

Auth works with no env set: login is `admin` / `admin`, and secrets are created under the mounted data dir. Change the password in **Settings → Account**. Set the env vars only if you want to pin secrets yourself.

These are defined in `Dockerfile.main` and only need changing for advanced tuning:

| Variable | Default | Description |
|----------|---------|-------------|
| `BAGHBAN_APP_SRC` | `/app` | Clone target inside the container |
| `BAGHBAN_HOST` | `0.0.0.0` | Listen address |
| `BAGHBAN_PORT` | `6060` | Listen port. Keep this aligned with the published port. |

## Troubleshooting

| Symptom | Likely cause |
|---------|----------------|
| Container stays on "starting" for several minutes | First clone, `pip install`, and the frontend build. Check the logs. |
| API responds and the UI does not | The frontend build failed. Container logs show the `npm run build` error. |
| Cannot log in after reset | Default is `admin` / `admin` until changed in Settings; secrets live in `backend/data/session.secret` and `api.token` |
| Garden is empty after a recreate | The volume or host folder was replaced. The database lives at `backend/data/baghban.db` inside that volume. |
| `git clone` / `git fetch` fails | Network problem, or a private fork without `BAGHBAN_GIT_TOKEN` |

View logs:

```sh
docker logs baghban
```

On CasaOS the container name is `baghban-main`.

## Files in this directory

| File | Purpose |
|------|---------|
| `Dockerfile.main` | Runtime image (Python, Node, git, entrypoint) |
| `docker-entrypoint-main.sh` | Git sync, pip install, frontend build, uvicorn |
| `docker-compose.yml` | Public Compose file; data in `./baghban-data` |
| `docker-compose.casaos.yml` | CasaOS custom app template |
