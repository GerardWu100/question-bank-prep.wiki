How the published image is built and what it expects, plus backup, restore and updates. The README has the copy-paste install; this page explains the choices behind it.

## The image

`ghcr.io/gerardwu100/question-bank-prep`, for amd64 and arm64. It is the `app` target of the `Dockerfile`:

- Base `node:24-bookworm`, dependencies from `npm ci`, plus `ripgrep` for the tutor's `rg` tool.
- The web page is built at image build time (`npm run build`).
- The server runs as `node --import tsx apps/server/src/index.ts`: TypeScript straight through `tsx`, with no npm wrapper, so signals reach Node and the database closes cleanly on stop.
- No secrets and no study data are in the image. The password arrives as an environment variable, the rest through mounts.

The image sets these defaults:

| Variable | Value in the image | Meaning |
|---|---|---|
| `STUDY_HOST` | `0.0.0.0` | Listen on all container interfaces |
| `STUDY_PORT` | `3000` | Container port |
| `STUDY_DATA_DIR` | `/data` | Database folder |
| `MATERIAL_ROOT` | `/question_bank` | Bank folder, synced on open |
| `READING_ROOT` | `/materials` | Study notes for the Materials page and the tutor |
| `CODEX_HOME` | `/codex` | Codex login for the tutor |
| `HOME` | `/tmp` | Lets the app run as any user ID without a home folder |

`STUDY_PASSWORD` has no default. Because `0.0.0.0` is not loopback, the server refuses to start without it.

## Mounts

| Container path | Mode | Holds | If missing |
|---|---|---|---|
| `/data` | read-write | `study.sqlite` (with its `-wal` and `-shm` files), backups you make, the save journal | Required. As a non-root user the app cannot create `/data` and stops; as root the database would live inside the container and vanish with it |
| `/question_bank` | read-only | Bank files, one folder per topic | Bank sync is off; the Materials page offers manual upload |
| `/materials` | read-only | Study notes in Markdown, with images | No reading on the Materials page; no notes tools for the tutor |
| `/codex` | read-only | `auth.json` and `models_cache.json` from Codex | The tutor is disabled; practice works |

A folder setting whose folder does not exist counts as not configured; the log says so at start, for example `READING_ROOT folder /materials does not exist; that feature is off.`

Read-only mounts are deliberate. Sync only reads the bank folder, and Codex on the host must stay the only program that refreshes the login (see [AI Tutor](AI-Tutor#subscription-adapter)).

## Password and sessions

- Put `STUDY_PASSWORD=<a password>` in `.env` next to the compose file. The example compose file uses `${STUDY_PASSWORD:?…}`, so Compose itself stops with a message when it is missing.
- To change it, edit `.env` and run `docker compose up -d`; Compose recreates the container because its environment changed.
- Sessions live in server memory for 24 hours. Any restart, including an update, signs you out.
- Sign-in allows 10 tries a minute. The cookie is `HttpOnly` and `SameSite=strict`.
- The app does not trust proxy headers, so behind an HTTPS reverse proxy it still sees plain HTTP and does not mark the cookie `Secure`.

## User ID

The compose file runs the container as `user: "1000:1000"`. Two things depend on it:

1. Files the app writes in `/data` belong to that user on the host.
2. Codex writes `auth.json` with mode 600 (owner only). The container must run as the same user as Codex on the host, or the tutor cannot read the login.

Check yours with `id -u` and `id -g`, and change `user:` if either is not `1000`. The checkout's `docker-compose.yml` reads `HOST_UID` and `HOST_GID` from `.env` instead.

**Create the data folder before the first start.** When a bind-mount folder does not exist, Docker creates it owned by root, and the app (not root) then fails with `EACCES: permission denied`:

```bash
mkdir -p ~/.containers/question-bank-prep
```

## Network and port

| Setting | Effect |
|---|---|
| `"6848:3000"` (example file) | Reachable from every device that can reach the server, over plain HTTP. Fine on a home network |
| `"127.0.0.1:6848:3000"` (checkout file) | Reachable only from the server itself, or through a reverse proxy |
| `networks: single` | Joins (or creates) a shared Docker network named `single`, where a reverse proxy container can reach `question-bank-prep:3000` |

Put HTTPS in front before exposing the app to the internet. A proxy must pass the original `Host` header: the app refuses any write whose `Origin` names a different host than `Host` (`ORIGIN_REJECTED`).

Run one app process per data folder. SQLite handles transactions, but sessions, the tutor's one-reply-at-a-time rule and cancellation live in one process.

## Logs and health

```bash
docker logs -f question-bank-prep
```

The server logs JSON lines (Fastify's logger): one when a request arrives and one when it completes, plus startup warnings. `GET /api/health` answers `{"status":"ok"}` without sign-in, for an uptime check.

## Back up

The backup command uses SQLite's online snapshot, so the app can keep running. It checks database integrity and references, then writes a SHA-256 manifest beside the copy. The destination must be a new name.

```bash
docker exec question-bank-prep npm run backup -- backup /data/study.sqlite /data/backups/2026-10-17.sqlite
```

It prints `backup verified.` when done. Keep `2026-10-17.sqlite.manifest.json` with the backup: restore refuses a file without it.

| In the backup | Not in the backup |
|---|---|
| Answers, sets, flags, notes, AI notes, chats | The Codex login and the password |
| Every imported version of every bank file | Bank or notes files on disk that were never imported |
| Settings | Browser preferences (text size, theme, source toggles) |

The app has no scheduled backup. The backup sits in `/data` on the same disk, so copy it somewhere else as well.

## Restore

Restore writes only to a new path and never overwrites a live database.

1. Restore into a new folder inside `/data`:

   ```bash
   docker exec question-bank-prep npm run backup -- restore /data/backups/2026-10-17.sqlite /data/restored/study.sqlite
   ```

   It checks the manifest checksum and SQLite integrity, and prints `restore verified.`
2. Point the app at the restored folder: add `- STUDY_DATA_DIR=/data/restored` under `environment:` in the compose file.
3. Run `docker compose up -d`, sign in again, and check a set, a chat and a note.
4. Keep the old `study.sqlite` until you are satisfied. To roll back, remove the `STUDY_DATA_DIR` line and run `docker compose up -d` again.

Instead of step 2, you can stop the container, move the old `study.sqlite*` files aside on the host, and copy the restored `study.sqlite` into the data folder.

## Update

| Installed with | Update with |
|---|---|
| Compose | `docker compose pull && docker compose up -d` |
| `docker run` | `docker pull ghcr.io/gerardwu100/question-bank-prep:latest`, then `docker rm -f question-bank-prep`, then the same `docker run` again |

Study data lives in `/data`, so updating never loses it. An update restarts the server, which signs you out and marks any tutor reply in progress as interrupted.

## Pinning a version

`.github/workflows/publish-image.yml` pushes these tags:

| Tag | Follows | Use when |
|---|---|---|
| `latest` | Every build from `main` | You want every change |
| `sha-<commit>` | One exact commit | You want to stay on a known build, or roll back to one |
| `1.0.0` | One release | You want exactly that release |
| `1.0` | Fixes to 1.0 | You want fixes only |
| `1` | Every 1.x release | You want features but no breaking change |

The release tags exist only after a git tag `v1.0.0` (or later) is pushed; until then use `latest` or a `sha-` tag. Replace `latest` in the `image:` line with the tag you want, then update as above.

## Without Docker

`npm start` reads `.env` from the repository root. Paths are relative to it or absolute.

| Variable | Default | Meaning |
|---|---|---|
| `STUDY_HOST` | `127.0.0.1` | Listener; anything but loopback needs a password |
| `STUDY_PORT` | `3000` | Integer from 1 to 65535 |
| `STUDY_DATA_DIR` | `app-data` | Database folder |
| `STUDY_PASSWORD` | empty | Sign-in password |
| `MATERIAL_ROOT` | empty | Bank folder; empty means manual upload only |
| `READING_ROOT` | empty | Study-notes folder |
| `CODEX_HOME` | `~/.codex` | Codex login folder |

Without a password, the app accepts only loopback host names (`localhost`, `127.0.0.1`, `::1`). Backup paths are then relative to the repository: `npm run backup -- backup app-data/study.sqlite app-data/backups/2026-10-17.sqlite`.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Exits at start with `Set STUDY_PASSWORD before binding beyond loopback.` | No password and a non-loopback listener | Set `STUDY_PASSWORD` |
| Exits with `EACCES: permission denied` | Docker created the data folder as root | `sudo chown -R $(id -u):$(id -g) ~/.containers/question-bank-prep`, or create it first |
| `Folder not synced: <file>:<line> …` on the page | A bank file has a structural error; nothing was changed | Fix the file (`npm run check-bank` shows all errors), then reload |
| Sync stops with `No Question headings found` | A notes or README file sits in the bank folder | Move it out |
| Tutor: `credentials or account model catalog are unavailable` | `/codex` not mounted, or the container user cannot read `auth.json` | Mount `~/.codex`, and match `user:` to the Codex owner |
| Tutor: `token expired` or `catalog is missing or stale` | Codex on the host has not refreshed for a while (the catalog must be under 24 hours old) | Open Codex on the host |
| `403 HOST_REJECTED` | No password, and the page was opened by a name other than localhost | Set a password, or use `127.0.0.1` |
| `403 ORIGIN_REJECTED` on every save behind a proxy | The proxy rewrites the `Host` header | Pass the original `Host` through |

The tutor inside the Docker image (through the mounted Codex login) has not yet been tested end to end; the adapter itself has been tested natively.
