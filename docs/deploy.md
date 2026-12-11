# Deploying BhayanakCast

BhayanakCast runs on the homelab as a **git-backed Dockhand stack** built from this repo's
`docker-compose.yml` (ADR 9 and its addenda). The homelab's **shared cloudflared** publishes it as
`https://cast.bhayanak.net`. This stack has no tunnel of its own.

> **2026-12-11 update:** the backup target is now an NFS bind at
> `/srv/nas/Services/backups/bhayanakcast`. The `BACKUP_NAS_*` variables and the
> `nas` CIFS volume described in section 5 are no longer used. The backup
> container still writes to its local `backups` volume and rsyncs to `/nas`,
> which is now the NFS mount.

```
browser ──https/wss──▶ Cloudflare ──tunnel──▶ shared cloudflared ──http──▶ 10.1.1.160:3000 (app) ──▶ db
```

The stack has five services:

| Service | What it does |
|---|---|
| `app` | Built from the `Dockerfile` (Node 26, pnpm via corepack; the base image, corepack and pnpm are pinned, see Pinned images). On start it validates the environment and applies pending Drizzle migrations (`node src/db/migrate.ts`; a bad environment stops it before the schema changes), then serves pages, `/api/*` and the realtime socket `/ws` from one port (`node server.prod.ts`). Published only on `${HOST_BIND}:${HOST_PORT}` (default `10.1.1.160:3000`). Healthcheck: `GET /api/health`, healthy only while Postgres answers `select 1`. |
| `db` | `postgres:17-alpine`, pinned by digest, with a named local Docker volume (`pgdata`). Never put it on the NAS CIFS share (ADR 9 addendum). Not published on any host port. Healthcheck: `pg_isready`. |
| `backup` | Built from `backup/` (`postgres:17-alpine`, pinned by digest, plus pinned `rsync` and `supercronic`). Once at start, and then on `BACKUP_SCHEDULE` (nightly by default), it writes a compressed `pg_dump` to its `backups` volume, rsyncs it to the NAS share and prunes old dumps (section 5, Backups to the NAS). Healthcheck: the last run succeeded, recently. |
| `victorialogs` | VictoriaLogs, pinned by digest. Keeps the app's logs 90 days in the local `vlogs` volume and serves the log viewer on `${HOST_BIND}:9428`, behind a password (section 6, Logs). Not backed up. |
| `vector` | Built from `vector/` (Vector, pinned by digest, plus its config). Reads the app container's output through the Docker socket and sends it to `victorialogs` (section 6, Logs). |

All services use `restart: unless-stopped` and json-file log rotation (3 files of 10 MB each).

## 1. Register the Discord OAuth app

1. Open the [Discord Developer Portal](https://discord.com/developers/applications). Click **New Application** and name it (for example "BhayanakCast").
2. Go to **OAuth2**:
   - Copy the **Client ID** into `DISCORD_CLIENT_ID`.
   - Click **Reset Secret** and copy the secret into `DISCORD_CLIENT_SECRET`. Discord shows it only once.
   - Under **Redirects**, add both of these URLs exactly:
     - `https://cast.bhayanak.net/api/auth/callback/discord` (production)
     - `http://localhost:3000/api/auth/callback/discord` (development)

   Better Auth builds the redirect URL as `${BETTER_AUTH_URL}/api/auth/callback/discord`. If you use another host or port, register that URL too.
3. You don't need a bot, and you don't need to pick scopes. The app requests only `identify` (no email).

A single app works for both environments. Development uses the same client id and secret in its local `.env`.

## 2. Add the public hostname on the shared tunnel

In the Cloudflare Zero Trust dashboard, go to **Networks → Tunnels**, open the homelab's existing tunnel, then **Public Hostname → Add a public hostname**:

| Field | Value |
|---|---|
| Subdomain / Domain | `cast` / `bhayanak.net` |
| Path | *(empty)*: one hostname carries the pages **and** `wss://cast.bhayanak.net/ws` |
| Service | `HTTP` → `10.1.1.160:3000` (your `HOST_BIND:HOST_PORT`) |
| Additional settings → HTTP Host Header | **Leave empty. Don't override it.** The socket's same-origin check compares the page's `Origin` with the `Host` it receives (ADR 9 addendum). |

WebSockets are on by default for the zone (**Network → WebSockets**). Leave them on.

### Link previews and Cloudflare's bot protection

Discord, X, Slack, WhatsApp and the other link-preview crawlers read the page's `<meta>` tags and the room card image (ADR 22) through this hostname, so Cloudflare must let them in. Check **Security → Bots** for the zone. **Bot Fight Mode** challenges requests it scores as automated, and a crawler can't solve a challenge, so a blocked one shows the link as bare text. Cloudflare keeps a list of verified bots (Discordbot, Twitterbot, facebookexternalhit, Slackbot and others) that it doesn't challenge, so the default settings should work, but test it once after deploy with the checklist below. If a crawler is challenged, add a **Security → WAF → Custom rules** skip rule for requests whose `cf.client.bot` is true (Bot Fight Mode on the free plan can't be skipped per rule, so the fallback there is to turn it off for the zone). Don't skip for a user agent alone: anyone can send it.

### Which IP the tunnel connects from (`TRUSTED_PROXY_IPS`)

Every tunnelled request reaches the app from the cloudflared host, with the visitor's IP in the
`cf-connecting-ip` header. The app also listens on the LAN, where anyone could send that header.
So the app trusts `cf-connecting-ip` only when the direct peer is listed in `TRUSTED_PROXY_IPS`.
From any other peer it uses the socket address. This applies both to the per-IP limit on signed-out
sockets (ADR 20) and to Better Auth's rate limiter: `server.prod.ts` rewrites the header to the
resolved IP before Better Auth reads it.

Set `TRUSTED_PROXY_IPS` to the address the app sees cloudflared connecting from:

- **cloudflared on another LXC or host:** that machine's LAN IP, for example `10.1.1.150`.
- **cloudflared in a container on the dockhand LXC:** the container's Docker network address, which
  is not the LAN IP. A range such as `172.16.0.0/12` covers Docker's default networks.

If the value is wrong, the app logs a warning `http.untrusted_proxy` ("Ignoring cf-connecting-ip
from a peer that isn't in TRUSTED_PROXY_IPS") once per peer. Logs never hold IP addresses, so the
line doesn't name the peer: use the address cloudflared connects from, as above. Add it and
redeploy. Until you do, every visitor shares one rate-limit bucket.

## 3. Collect the environment variables

Dockhand stack variables (or a local `.env` for `docker compose`) feed compose interpolation.
`docker-compose.yml` passes each app variable through explicitly. An unset variable reaches the app
as an empty string, and the app treats that as unset. See `.env.example` for a template.

| Variable | Required | Where to get it |
|---|---|---|
| `POSTGRES_PASSWORD` | yes | Generate one: `openssl rand -hex 24`. It must be URL-safe (the hex output is), because compose pastes it unencoded into the app's `DATABASE_URL`; a `/`, `#`, `?` or `%` in it makes the app refuse to start, and `POSTGRES_USER` and `POSTGRES_DB` follow the same rule. It's applied only when the volume is first initialised; changing it later means running `ALTER USER` inside Postgres too. |
| `POSTGRES_USER`, `POSTGRES_DB` | no | Default `bhayanakcast`. |
| `BETTER_AUTH_SECRET` | yes | Generate one: `openssl rand -base64 32` (at least 32 chars). It signs sessions: rotating it signs everyone out. |
| `BETTER_AUTH_URL` | no | Defaults to `https://cast.bhayanak.net` in compose. It must be the public origin, because it builds the Discord redirect URL. |
| `DISCORD_CLIENT_ID`, `DISCORD_CLIENT_SECRET` | yes | Discord Developer Portal → your app → OAuth2 (step 1). |
| `ADMIN_DISCORD_IDS` | no | Comma-separated Discord user IDs granted the admin role at sign-in (ADR 6). In Discord, enable **Settings → Advanced → Developer Mode**, right-click a user and choose **Copy User ID**. |
| `TRUSTED_PROXY_IPS` | yes | Comma-separated IPs or CIDR ranges of the cloudflared host (step 2). |
| `CLOUDFLARE_TURN_KEY_ID`, `CLOUDFLARE_TURN_API_TOKEN` | no | Cloudflare dashboard → **Realtime → TURN Server → Create**. Copy the **Turn Token ID** and **API Token**. These are server-only and used to mint short-lived TURN credentials (ADR 3). Without them only STUN is available, so peers behind strict NAT or CGNAT may fail to connect. |
| `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_ANALYTICS_API_TOKEN` | no | For the admin dashboard's account-wide TURN usage panel (ADR 3 addendum). Account ID: Cloudflare dashboard → your account → **Copy account ID**. Token: **My Profile → API Tokens → Create Token**, custom, with only **Account → Account Analytics → Read** (not the TURN API token). Without them the panel says "not configured". |
| `HOST_BIND` | no | Host address the app is published on. Default `10.1.1.160` (the dockhand LXC's LAN IP). |
| `HOST_PORT` | no | Host port. Default `3000`. The tunnel's service URL must match it. |
| `LOG_LEVEL` | no | Not passed through by compose; for a local `pnpm dev` or `pnpm start`. `debug`, `info`, `warn` or `error`. Debug lines are off in production whatever this says. |
| `REALTIME_ANONYMOUS_SOCKETS_PER_IP` | no | Open signed-out (lobby) sockets per client IP. Default `20` (ADR 20). |
| `REALTIME_SOCKETS_PER_USER` | no | Open realtime sockets (tabs and devices) per signed-in user; more are refused with 429. Default `10` (ADR 4 addendum). |
| `PUBLIC_READ_LIMIT_SCALE` | no | Multiplies the per-IP budgets of public reads (profile 60, search 30, home 120 a minute). Default `1`; only e2e raises it (ADR 20 addendum). |
| `REALTIME_EMPTY_ROOM_TIMEOUT_MS` | no | How long an empty room waits before it ends. Default `300000` (5 minutes, ADR 14). Leave it unset in production. |
| `LOGS_VIEWER_USER`, `LOGS_VIEWER_PASSWORD` | yes | The login for the log viewer (section 6, Logs), and the pair `vector` sends its inserts with. Choose both: `openssl rand -hex 16` makes a good password. Use letters and numbers only: compose puts the password in VictoriaLogs' flags (where `$` has a meaning), and Vector's config is YAML. Both are required: `docker-compose.yml` uses `${VAR:?}` for them, so a stack without either fails to deploy instead of starting a viewer with no login. |
| `BACKUP_NAS_SHARE` | no | **Deprecated after the 2026-12-11 NFS move; ignored.** Dumps now go to the NFS bind `/srv/nas/Services/backups/bhayanakcast`. |
| `BACKUP_NAS_USERNAME`, `BACKUP_NAS_PASSWORD` | no | **Deprecated after the 2026-12-11 NFS move; ignored.** NFS uses the host export rather than SMB credentials. |
| `BACKUP_SCHEDULE` | no | Cron expression (5 fields) for the backup. Default `0 3 * * *`, nightly at 03:00. |
| `BACKUP_TZ` | no | Time zone for `BACKUP_SCHEDULE` and the dump's date, for example `Asia/Kolkata`. Default `UTC`. |
| `BACKUP_RETENTION_DAYS` | no | How many days of dumps to keep, today included, both locally and on the NAS. Older ones are deleted. Default `14`. A whole number of days, 1 to 9999; leading zeros are fine (`014` is 14). |
| `BACKUP_MAX_AGE_HOURS` | no | How old the last successful backup may be before `backup` turns unhealthy. Default `26`, for the nightly schedule. If `BACKUP_SCHEDULE` runs less often than daily, set it above the longest gap between runs. |

Compose sets `NODE_ENV=production`, `PORT=3000`, `HOST=0.0.0.0` and `DATABASE_URL` itself. Don't
set `E2E_AUTH`: compose doesn't pass it through, and the app refuses to start if it's set.

## 4. Create the Dockhand stack

1. In Dockhand, open the dockhand LXC's environment → **Stacks → Create stack → Git repository**.
2. Enter the repository `https://github.com/theHimanshuShekhar/BhayanakCast`, branch `main`, and compose file `docker-compose.yml`.
3. Add the variables from step 3 in the stack's environment variables, either one by one or by loading a filled-in `.env`.
4. Deploy. Dockhand builds the image on the LXC, starts `db`, waits for it to be healthy, then starts `app` and `backup`. The app applies migrations and serves. Set up the NAS share (section 5, Backups to the NAS) before the first deploy, or `backup` starts unhealthy.
5. Optional: to redeploy automatically on every push, add the stack's webhook URL (with its secret) to the GitHub repo's webhooks. Otherwise, redeploy from Dockhand after merging to `main`.

Known Dockhand quirks reported upstream, worth checking after the first deploy:

- Stack variables marked as secrets have been injected literally as `***` in some versions.
- Required-variable syntax (`${VAR:?}`) has blocked stop and redeploy. This compose file uses it only for `LOGS_VIEWER_USER` and `LOGS_VIEWER_PASSWORD`, so that the log viewer can never start without a login; the app validates its own env itself. Every compose command needs both variables set, `down` and `stop` included. If Dockhand can't stop or redeploy the stack, check they are set first.
- Variables that share a name with Dockhand's own container env have picked up Dockhand's values.

Check what the container actually got with `docker inspect <app container> --format '{{json .Config.Env}}'`. Treat the output as secret.

## 5. Backups to the NAS

The `backup` service writes `bhayanakcast-YYYY-MM-DD.sql.gz` (a plain-SQL `pg_dump`, gzipped)
to its local `backups` volume. It then rsyncs the dumps to the NAS (`BACKUP_NAS_SHARE`) and
keeps the last `BACKUP_RETENTION_DAYS` days of dumps (default 14: today and the 13 days before) in
both places, deleting older ones. A second run on the same day replaces that day's dump.
Only these dumps are copied, never the Postgres data directory (ADR 9 addendum). Other files in the
NAS directory are left alone.

Docker mounts the share itself, as the stack's `nas` volume (a `cifs` volume of the `local`
driver), whenever `backup` starts. Nothing is mounted on the host, so it survives reboots. If the
NAS is unreachable or the credentials are wrong, `backup` fails to start (its error names the
mount) instead of writing to local disk. The app doesn't depend on it (see "When the NAS is
unreachable" below). The volume is mounted root-only (`uid=0,gid=0,file_mode=0600,dir_mode=0700`), because the dumps hold user data
and session tokens.

1. On the NAS, create the backup directory, for example `Services/backups/bhayanakcast` on the
   `weyland` share. A CIFS mount of a directory that doesn't exist fails. On the NAS, limit the
   share to the account you use below.
2. Create the marker file in it, `.bhayanakcast-backups` (empty). The backup refuses to rsync
   anywhere without it, so a share that points at the wrong directory is never written to.
3. Set `BACKUP_NAS_USERNAME` and `BACKUP_NAS_PASSWORD` in the stack variables, and
   `BACKUP_NAS_SHARE` if the directory isn't the default.

Docker fixes a volume's options when it first creates it. After changing any `BACKUP_NAS_*`
variable, stop `backup`, remove the volume (`docker volume rm bhayanakcast_nas`; this unmounts it
and leaves the files on the NAS alone), then redeploy.

The backup runs once when the container starts, so a broken setup shows up at deploy time. After
that it runs on `BACKUP_SCHEDULE`. Every run is logged to the container log, ending in
`backup: done` or `backup: FAILED (exit N)`. The container is **healthy** only while its last run
succeeded and finished less than `BACKUP_MAX_AGE_HOURS` ago. A failed run makes it **unhealthy**
until the next run succeeds, and so does a last success that is too old (a schedule that stopped
firing). The status is the file `/tmp/backup-status` (`ok <epoch> <time>` or
`failed <time> exit N`); `docker exec <backup container> healthcheck.sh` shows why a check fails.
To run a backup now: `docker exec <backup container> backup.sh`.

A hung run can't block the ones after it: `pg_dump` and `rsync` each get 30 minutes
(`BACKUP_DUMP_TIMEOUT` and `BACKUP_RSYNC_TIMEOUT`, in seconds, set in the container's environment;
not stack variables), `pg_dump` gives up connecting after 30 seconds, and `rsync` stops after 5
minutes without data. A timeout fails the run (exit 143, or 137 if it had to be killed) and
releases the lock. Failed or interrupted runs leave no `*.partial` dump in `/backups` and no
`.bhayanakcast-*.sql.gz.XXXXXX` rsync temp file on the NAS; the next run clears any that remain.

### When the NAS is unreachable

Checked with the compose file here and a share that doesn't answer (`BACKUP_NAS_SHARE` pointing at
an address with no server):

- `docker compose up -d` (a normal stack deploy): `db` and `app` start and run. Only `backup`
  fails: Docker can't mount `nas`, so `backup` stays in the `created` state and the command exits
  with an error (`error while mounting volume ... operation now in progress`, after about 15
  seconds). A deploy tool that treats that exit code as a failed deploy shows red even though the
  app is up.
- `docker compose up -d app db` brings up just those two: no `nas` volume is created or mounted,
  and the command succeeds. This is the way to deploy the app alone while the NAS is down. Dockhand
  deploys the whole stack, and this was not tried against it: if it reports the deploy as failed
  because of `backup`, check that `app` is running.
- Once the NAS is back, redeploy (or `docker compose up -d backup`). The container isn't retried
  by itself, because it never started; its healthcheck can't report anything either, so watch for
  `backup` being `created` rather than `unhealthy`.
- If the share is up but the mount is stale or the directory was replaced, the marker check in
  `backup.sh` fails the run instead (`/nas/.bhayanakcast-backups is missing`) and the local dump
  stays in `/backups`.

### Restore

Restore into a **fresh** database, never over the live one. Pick a dump
(`docker exec <backup container> ls /nas`, or `/backups` for the local copies), then, as root on
the dockhand LXC, run this one command:

```sh
docker exec <db container> createdb -U bhayanakcast bhayanakcast_restore && docker exec <backup container> cat /nas/bhayanakcast-YYYY-MM-DD.sql.gz | gunzip | docker exec -i <db container> psql -q -o /dev/null -v ON_ERROR_STOP=1 --single-transaction -U bhayanakcast -d bhayanakcast_restore
```

It fails if `bhayanakcast_restore` already exists; drop it first (`dropdb`) to retry. The restore
either loads completely or not at all. To check it, compare row counts with the live
database (run this against both `-d bhayanakcast` and `-d bhayanakcast_restore`):

```sh
docker exec -i <db container> psql -At -U bhayanakcast -d bhayanakcast <<'SQL'
SELECT table_schema || '.' || table_name, (xpath('/row/c/text()', query_to_xml(format('select count(*) as c from %I.%I', table_schema, table_name), false, true, '')))[1]::text::int
FROM information_schema.tables WHERE table_schema IN ('public', 'drizzle') AND table_type = 'BASE TABLE' ORDER BY 1;
SQL
```

To make the restored copy live, stop `app`, then drop the live database and rename the restored one:
`ALTER DATABASE bhayanakcast_restore RENAME TO bhayanakcast` (connect to the `postgres` database to
do this). Then start `app` again.

## 6. Logs

The app writes **one JSON object per line to stdout**, through one logger (`src/server/logger.ts`).
`vector` ships those lines to VictoriaLogs, which keeps them for 90 days in the `vlogs` volume, so
they survive redeploys. Docker's own `docker logs` still works, but is rotated at 3 × 10 MB and
deleted when the container is recreated.

**The viewer** is `http://<HOST_BIND>:9428/select/vmui/` (for example `http://10.1.1.160:9428/select/vmui/`),
with basic auth `LOGS_VIEWER_USER` / `LOGS_VIEWER_PASSWORD`. It is published on the LAN IP only, like
the app, and is **not** on the Cloudflare tunnel. Don't add a public hostname for it unless a
Cloudflare Access application is in front first: without one, a tunnel hostname is open to the
internet. `/health` stays open without a login (a probe can use it); everything else, inserts
included, needs the login.

Fields on every line: `time` (UTC, ms), `level`, `event` (a dotted name such as `socket.open`),
`msg`, `commit`, and when there is one `roomId`, `userId`, `requestId`, and `err`
(`{name, message, stack}`). Some events add flat fields (`type`, `reason`, `status`, ...). Levels:
`error` needs fixing; `warn` is something refused, dropped or degraded; `info` is the socket and
room lifecycle; `debug` is never written in production. Queries (LogsQL, in the viewer's box):

```
roomId:="<room id>" _time:1h                       everything about a room in the last hour
userId:="<user id>" level:="warn" _time:7d         what was refused for a user this week
level:="error" _time:1d | stats by (event) count() n
event:="socket.refused" type:="chat.send" _time:1d
commit:="<7 chars>" level:="error"                 errors since a deploy
```

What the app logs (successful requests and server-function calls are not logged):

| Event | Level | When |
|---|---|---|
| `server.boot`, `server.shutdown` | info | Start (commit, boot time, Node version) and stop (the `reason`: `SIGTERM`, `uncaughtException`). `server.shutdown_step_failed`, `server.shutdown_timeout`: error. |
| `process.unhandled_rejection` | error | A promise nobody handled. Logged, and the server keeps running. |
| `process.uncaught_exception` | error | Logged, then the server shuts down cleanly through its shutdown path and exits 1; Docker restarts it. |
| `socket.open`, `socket.close` | info | Every realtime socket (user id or `anonymous`, close code, how long it was open). |
| `socket.upgrade_refused` | warn | 403 (wrong origin) and 429 (too many sockets) at the WebSocket upgrade. |
| `socket.refused` | warn | Every `rate_limited` and `bad_request` answer, with the message `type`. |
| `socket.slow_client_dropped`, `socket.error` | warn | A socket that stopped reading, or broke the protocol. |
| `quality.dropped` | warn | A quality report the server threw away, with the `reason`: `not_in_room`, `over_limit`, `invalid`, `peer_not_in_room`. |
| `quality.write_failed`, `thumbnail.upload_failed`, `realtime.error`, `maintenance.*_failed` | error | A write or step that failed. |
| `timeline.<kind>` | info | Every room timeline event as it is recorded (`timeline.join`, `timeline.kick`, ...), with `roomId`, `userId` (the actor), `targetUserId`, `at` and the event's `details`: follow a user or a room across rooms. Never chat. The per-minute `refusals` summaries aren't repeated here (`socket.refused` has each one). A problem report's note is not logged, only its length (`noteChars`): the note is on the room timeline for admins and nowhere else. `timeline.report_snapshot` lines carry a browser's whole snapshot (numbers, pair states and user ids; no text), so they run to 8 KB. |
| `timeline.write_failed` (error), `timeline.dropped` (warn) | | A timeline write that failed or timed out (its events stay queued and are retried), and events dropped from a full queue while the database is down. |
| `thumbnail.upload_refused` | warn | An upload answered 403, 413, 415, 429 or 401, with the `status` and `reason`. |
| `og.card_failed` (error), `og.avatar_failed`, `og.backdrop_failed` (warn) | | A link card that couldn't be drawn, or drawn without the host's picture or the thumbnail behind it. |
| `read.rate_limited` | warn | A public read (`kind`: profile, search, home, card) refused with 429. |
| `server_fn.failed`, `http.unhandled` | error | A server function, route or page threw, with `route` and `userId`. `server_fn.refused` (warn) is a refusal the app throws on purpose: not signed in, not an admin, an invalid input. |
| `auth.log`, `auth.api_refused`, `auth.api_error` | error, warn | Better Auth's own errors, such as a Discord callback that didn't validate or a banned user turned away. |
| `db.slow_write` | warn | A write that took 500 ms or more (`SLOW_WRITE_MS`, `src/server/log-events.ts`): the realtime store's writes, the timeline batch insert, the quality insert and the thumbnail upload, with the `operation` and `ms`. Half a second is slow for these, and the realtime server runs them on one queue. |
| `ice.mint_failed`, `turn_usage.failed` | warn | Failed TURN minting, failed Cloudflare analytics. Which pairs relay or fail is no longer logged here: browsers report it to the room timeline (ADR 3 addendum). |
| `connection_event.dropped` | warn | A connection-event report from a page, or some of its events, that the server threw away, with the `reason`: `invalid`, `too_large` (a beacon past 64 KiB), `over_limit` (too many reports), `not_in_room`, `peer_not_in_room`, `snapshot_not_asked` (a problem report's snapshot nobody asked for, or a second from the same person), `over_cap` (a person's 120 events in 10 minutes; one `events_dropped` row on the timeline says how many). The events that are stored appear as `timeline.pair_state`, `timeline.pair_path`, `timeline.device_error` and so on. |
| `problem.dropped` | warn | A problem report the server threw away, with the `reason`: `invalid`, `not_in_room`, `over_limit` (a second report from one person inside a minute). `problem.ask_failed` (error) is the request for snapshots failing; the report itself was kept. |
| `maintenance.*`, `migrate.*` | info, error | The daily purge, and the migration run at start. |

**Noise.** The same event from the same user (or socket) is written in full for its first 10 lines in
a minute; after that one line a minute carries `suppressed: N`. Errors are counted by their message
too, so a new error is always written.

**Never logged:** IP addresses, chat content, tokens and session ids. The logger replaces fields
with such names and scrubs addresses, credentials, OAuth `code` and `state` values, invite tokens
and the parameters of a failed database query (`params: ...`, which hold session and OAuth tokens)
out of messages, errors and their `cause` chains, and tests guard it (`src/server/logger.test.ts`). The viewer holds real user and room ids for 90 days, longer than
the 30 days rooms are kept: that is by design, and admin-only.

**The commit.** Every line has a `commit` field, and `GET /api/health` returns
`{"ok":true,"commit":"<7 chars>","startedAt":"<UTC>"}`: `curl http://<HOST_BIND>:<HOST_PORT>/api/health`
confirms what is deployed. Dockhand copies the repo without `.git`, so the image build asks GitHub
for it (`scripts/fetch-commit.ts`) and writes it to `COMMIT` in the image. It tries two sources, each
with a 10 s timeout, in this order:

1. **Git's ref advertisement:** `GET https://github.com/theHimanshuShekhar/BhayanakCast.git/info/refs?service=git-upload-pack`,
   the request `git ls-remote` makes. It is plain HTTPS with no login and no API quota; the script
   reads the pkt-line answer itself (no `git` in the image) and takes the 40-hex SHA of
   `refs/heads/main`.
2. **The REST API:** `GET https://api.github.com/repos/theHimanshuShekhar/BhayanakCast/commits/main`,
   only if the first fails. Its unauthenticated limit is 60 requests an hour **per IP**, and the
   homelab's public IP shares that with everything else on the network. On 2026-10-14 it was used
   up (`remaining 0`, `commits/main` answered 403) and the first version of this, REST only, baked
   `unknown`; that is why the REST call is no longer first.

If both fail (offline, an outage), the commit is `unknown` and the build carries on. The commit is `main`'s newest when
the build asks, so it can be wrong if a push lands in the seconds between Dockhand's clone and the
build, or on a build from another branch. Docker caches that layer while the files above it are
unchanged, so a commit that touches only `docs/`, `e2e/` or the other services' files reuses the
previous commit's number: the same code, one commit behind.

**Trade-offs, accepted (ADR 9 addendum):**

- `vector` reads the Docker socket, which is root-equivalent on the host (like any container that
  mounts it; a read-only mount doesn't limit the API).
- Lines written while `vector` is down, or before it first attaches, are lost: a deploy that
  recreates it loses the seconds it was down. `docker logs` still has them for a while. While
  VictoriaLogs is down, `vector` retries and buffers on disk (the `vectordata` volume, up to
  256 MiB); a lost buffer is lost lines.
- VictoriaLogs needs headroom: its container is capped at 768 MiB, and **not lower than 512 MiB**
  (a burst under 256 MiB was OOM-killed in testing). Its data is small: 500,000 synthetic lines
  took 4 MB.
- The logs are **not backed up**. `backup` dumps Postgres only; `vlogs` is a local volume, not on
  the NAS, and a failed disk takes the logs with it.
- The log stack has no healthcheck yet, and nothing alerts if it stops. A line missing from the
  viewer is checked by `docker logs <app container>`.
- Query parameters, tokens and invite links are redacted by the app's logger, and `console.*`
  output (TanStack Start prints a failed server function's whole error, parameters and `cause`
  included) goes through it too (`src/server/console-capture.ts`). Under that, `vector` drops a
  line that isn't JSON and shows `params:`, and masks credential-like values, bearer tokens and
  invite tokens in the rest (`vector/vector.yaml`, tested by `vector/vector.test.yaml`). It is a
  net, not a filter to rely on.

How `vector` authenticates: its `http` sink sends HTTP basic auth with the same
`LOGS_VIEWER_USER` / `LOGS_VIEWER_PASSWORD` the viewer uses, taken from its own environment. Vector
0.57+ expands `${VAR}` in its config only with `VECTOR_DANGEROUSLY_ALLOW_ENV_VAR_INTERPOLATION=true`,
which compose sets on that one service (it holds nothing else).

After a deploy, check: `curl -u viewer:<password> http://<HOST_BIND>:9428/select/logsql/query -d 'query=event:="server.boot" _time:10m'`
returns a line with the new commit, and `curl http://<HOST_BIND>:9428/health` answers `OK` without a login.

## Production guards

- `NODE_ENV=production` is set by both the image and compose. If it's ever missing the app still validates as production (only an explicit `development` or `test` relaxes the checks), so it fails to start rather than booting with development defaults.
- The app validates its environment at startup. If anything is missing or invalid, it exits and lists every problem (for example `BETTER_AUTH_SECRET: … at least 32 characters`). In the logs, a restart loop with that message means a variable needs fixing.
- `E2E_AUTH` (the test-only sign-in) is refused in production and isn't passed through by compose.
- `TRUSTED_PROXY_IPS` is required in production, so a spoofed `cf-connecting-ip` from the LAN is ignored.
- Postgres is reachable only on the stack's internal network. The app is published only on the LAN address.

## Who can see the secrets on the host

Compose passes secrets as container environment variables and volume options, so they are readable
by anyone who can talk to the Docker daemon on the dockhand LXC (root, the `docker` group, and
Dockhand itself, which also stores the stack variables):

- **Every stack variable the app uses** shows in
  `docker inspect <container> --format '{{json .Config.Env}}'`. That includes `DATABASE_URL`, which
  carries `POSTGRES_PASSWORD` (`postgres://user:password@db:5432/…`), `BETTER_AUTH_SECRET` and the
  Discord and Cloudflare tokens. `POSTGRES_PASSWORD` is also in `db`'s and `backup`'s environment
  (`PGPASSWORD`).
- **`BACKUP_NAS_PASSWORD`** is also in the `nas` volume's options, so `docker volume inspect
  bhayanakcast_nas` prints it in clear text, along with the username.
- Nothing is passed on a command line, and the app's startup errors name a bad variable without
  echoing its value, so `ps` and `docker logs` don't show the secrets.

This is accepted, not fixed: the host's Docker admins already hold root on the LXC, the stack has
no secret store (Dockhand's own variables are the same plaintext), and every alternative needs a
file or mount on the host, which this git-backed stack avoids (ADR 9 addendum). To limit the damage:

- Give `BACKUP_NAS_USERNAME` an account that can write only to the backup share, with a password
  used nowhere else, so a leaked one reaches only the dumps (which the same people can already
  read through `pg_dump`).
- Keep the Docker group and Dockhand logins to people you'd trust with root on the LXC, and don't
  paste `docker inspect` or `docker volume inspect` output into chats or issues.
- Rotating a secret after it leaked: `POSTGRES_PASSWORD` needs `ALTER USER` too (step 3),
  `BETTER_AUTH_SECRET` signs everyone out, and `BACKUP_NAS_PASSWORD` needs the `nas` volume removed
  and the stack redeployed, since Docker fixes the volume's options when it creates it (section 5).

## First-deploy checklist

- [ ] The Discord app has both redirect URIs (step 1).
- [ ] The tunnel's public hostname `cast.bhayanak.net` → `HTTP 10.1.1.160:3000`, with no Host header override (step 2).
- [ ] All required variables are set in Dockhand: `POSTGRES_PASSWORD`, `BETTER_AUTH_SECRET`, `DISCORD_CLIENT_ID`, `DISCORD_CLIENT_SECRET` and `TRUSTED_PROXY_IPS`. `ADMIN_DISCORD_IDS` contains your own ID.
- [ ] The stack deploys, and all three containers (`app`, `db`, `backup`) show **healthy**. The app log shows a `migrate.applied` line ("Migrations applied") and then `server.boot`.
- [ ] From the LAN, `curl http://10.1.1.160:3000/api/health` returns `{"ok":true,"commit":"…","startedAt":"…"}` (the database answered, and `commit` is the deployed commit's first 7 characters), and `curl http://10.1.1.160:3000/api/auth/ok` returns `{"ok":true}` too.
- [ ] `https://cast.bhayanak.net/api/auth/ok` returns `{"ok":true}`, and `https://cast.bhayanak.net` loads the home page.
- [ ] "Sign in with Discord" completes and returns to home. Your account has admin (`/admin` opens).
- [ ] The realtime socket connects through the tunnel: the lobby's online count updates, and a room opens.
- [ ] The app log has no `http.untrusted_proxy` warning ("Ignoring cf-connecting-ip …"). If it does, fix `TRUSTED_PROXY_IPS` (step 2).
- [ ] The log viewer works (section 6, Logs): `LOGS_VIEWER_USER` and `LOGS_VIEWER_PASSWORD` are set (the deploy fails without them), `http://10.1.1.160:9428/select/vmui/` asks for them, and `roomId:="<a room id>"` finds the room's lines after you open it. `victorialogs` and `vector` are running.
- [ ] A two-person room works across two different networks (one on mobile data, if possible).
- [ ] Link previews work through the tunnel (ADR 22): paste `https://cast.bhayanak.net` and a public live room's link into a Discord channel, and check both unfurl with the image and the accent colour bar. Then run the room link through the Facebook Sharing Debugger and the X card preview, or check `curl -sA Discordbot https://cast.bhayanak.net/ -L | grep og:` from outside the LAN. A private room's link must show only "A private room on BhayanakCast" (or "This room isn't available").
- [ ] If you set the TURN usage variables: the dashboard's TURN usage panel was built from Cloudflare's docs and never run against the real API, so check the query once by hand. Run `curl -s https://api.cloudflare.com/client/v4/graphql -H "Authorization: Bearer $CLOUDFLARE_ANALYTICS_API_TOKEN" -H "Content-Type: application/json" --data '{"query":"query { viewer { accounts(filter: {accountTag: \"<account id>\"}) { callsTurnUsageAdaptiveGroups(limit: 10000, filter: {date_geq: \"<YYYY-MM-01>\", date_leq: \"<today>\"}) { dimensions { datetimeHour } sum { egressBytes } } } } }"}'` (query text: `TURN_EGRESS_QUERY` in `src/server/turn-usage.ts`). It should return `data` with no `errors`. Then open `/admin`: the panel shows a number, not "usage unavailable" (the app log says `turn_usage.failed`, "Cloudflare analytics failed", with the reason).
- [ ] The `backup` container is **healthy**, and today's `bhayanakcast-YYYY-MM-DD.sql.gz` is on the NAS share: `docker exec <backup container> ls -l /nas` (section 5, Backups to the NAS).
- [ ] The latest dump restores into a scratch database, and its table counts match the live database (section 5, Restore).

## Operating

- **Updating:** merge to `main`, then redeploy (or let the webhook do it). Pending migrations run on
  start, one instance at a time (a Postgres advisory lock). Migrations only go forward, so rolling
  back to an older commit doesn't undo a schema change. If the app won't start and its log says
  `Refusing to migrate`, a migration was added with a timestamp older than one already applied,
  which Drizzle would skip for good: regenerate it with a newer one (ADR 8).
- **Pinned images:** see below.
- **Logs:** the viewer (section 6, Logs), searchable for 90 days. `docker logs <container>` still works, rotated at 3 × 10 MB.
- **Restarts** keep live rooms: the app reloads them, their roles and who was inside from Postgres,
  and clients reconnect on their own. Anyone back within 30 s continues as if nothing happened;
  the rest leave at their last checkpoint (up to a minute before the restart). Chat, the feed,
  pending knocks and mic and camera state are memory only and are lost until clients re-announce.
  Calls already connected keep flowing, as media is peer-to-peer. After an outage longer than about
  90 s nobody can resume, and a room nobody returns to ends at its last-seen time (ADR 4, 2026-10-02
  addendum).
- **TURN and NAT (ADR 3):** each signed-in user gets TURN credentials that last 4 hours. They're
  cached per user and minted again 30 minutes before they expire. If minting fails, the app logs
  `ice.mint_failed` ("minting TURN credentials failed; STUN only") and pages get STUN only until
  the next try. Which peer pairs relay through TURN or fail is no longer logged: each browser
  reports its connections (state changes, restarts, path, errors) to the room's timeline, which
  admins read (ADR 3 addendum on connection events). The `ice.report` log event is gone.
- **Data** lives in the `pgdata` volume. Don't delete the stack's volumes when removing or re-creating it.
  Nightly dumps are on the NAS share (section 5, Backups to the NAS).

## Pinned images

Two builds of the same commit produce the same images. `Dockerfile` pins `node:26-alpine` by digest
(the tag stays in the line for readers) and corepack by exact version (`npm install -g corepack@x.y.z`);
pnpm is the exact version in `package.json` `packageManager`. `backup/Dockerfile` and the `db` service
in `docker-compose.yml` pin `postgres:17-alpine` by digest, and the backup image pins `rsync` and
`supercronic` to the versions that digest's Alpine ships.

`docker-compose.yml` pins `victoriametrics/victoria-logs`, and `vector/Dockerfile` pins `timberio/vector`
(its `-alpine` tag), the same way. Both are the index digest, which covers every platform.

To bump:

- **Digests:** `.github/dependabot.yml` opens weekly PRs for the Dockerfiles and the compose file (and for npm packages and GitHub Actions, which aren't pinned images). By hand,
  `docker buildx imagetools inspect node:26-alpine` (or `postgres:17-alpine`, `victoriametrics/victoria-logs:<tag>`, `timberio/vector:<tag>-alpine`) prints the index digest;
  put it after the tag as `@sha256:...`. The `node` digest appears twice in `Dockerfile` (`base` and
  `runtime`); the `postgres` digest appears in `backup/Dockerfile` and `docker-compose.yml`. Keep each pair identical.
- **Major versions:** Dependabot ignores them. The `postgres` major must stay 17 on both `db` and
  `backup` so `pg_dump` matches the server; a major upgrade needs a dump and restore, not a tag change.
  The `node` major follows `.nvmrc` and `package.json` `engines`.
- **apk pins:** after a new `postgres` digest, run `docker run --rm <postgres image with the new digest> sh -c 'apk update && apk policy rsync supercronic'`
  and update the versions in `backup/Dockerfile`. Alpine's repository keeps only the current
  revision, so a stale pin fails the build with "no such package" rather than building silently.
- **corepack:** `npm view corepack version`, then edit `Dockerfile` (Dependabot can't see it).
- **pnpm:** bump `packageManager` in `package.json` (the Dockerfile follows it).

Then build both images and run `pnpm test:backup`.
