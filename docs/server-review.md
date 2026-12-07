# IonoScope server review

Use a Linux x86-64 server with Docker and Docker Compose. Download and extract
`ionoscope-review-linux-amd64.tar.gz` from the `review-v1` release, then run:

```sh
docker load -i images.tar.gz
docker compose up -d --pull never
```

Open the server address on port 80. Set `IONOSCOPE_HTTP_PORT=8080` in the
Compose environment if port 80 is occupied. Check `/health` on that address.
Sign in at `/login` on the HTTPS site before opening `/docs`. The live collector
needs outbound internet access and publishes forecasts once it has collected
and prepared qualifying observations.
The bundle includes the built frontend and both frozen model artifacts.
It starts with an empty forecast archive. The bundle includes the LLM service
without provider keys: explanations use deterministic templates and make no paid
requests. The service has no published port and runs only on the internal network.
Provider keys and local `.env` files are excluded from the sources and images.
The production frontend enables the explanation cards.

For startup diagnostics run `docker compose ps` and
`docker compose logs --tail=100 data-update-worker forecast-refresh-worker`.

## Updating an existing installation

Publishing images to GHCR does not itself update the server. Download the newly
built bundle, load `images.tar.gz`, and run Compose from the same installation
directory with the same project name so that existing volumes remain attached.
Do not use `docker compose down -v`: that deletes the stored data.

The data, API and ML images now run as UID 10001. When upgrading an installation
whose existing data was written by root, stop its services and migrate ownership
once before starting the updated images:

```sh
docker compose stop
docker compose run --rm --no-deps --user 0 --entrypoint sh data-api -c 'chown -R 10001:10001 /app/live_data /app/data /app/cleaned /app/normalized /app/features /app/update_tasks'
docker compose run --rm --no-deps --user 0 --entrypoint sh api -c 'chown -R 10001:10001 /app/forecast_cache'
docker compose run --rm --no-deps --user 0 --entrypoint sh model-shadow-worker -c 'chown -R 10001:10001 /app/shadow_data'
docker compose up -d --pull never
```

New installations use writable volumes without this migration. Check
`docker compose ps`, `/health` and collector logs after updating. New forecast
responses include observation age and daily coverage; previously cached
forecasts gain coverage after the next successful recalculation. Request timing
logs are under `/app/live_data/batches/<batch>/logs/collection_events.jsonl`;
distinct GIRO start and completion times are recorded only by the new version.

## Invite-only access

Deploy this gateway together with the API and frontend images that support
sign-in. The previous API image lacks `/api/v1/auth/check`, which the gateway
requires for protected requests. Copy the updated `compose.yml` from the
review bundle to the server before running `docker compose up -d`. Watchtower
updates images only. The Compose file mounts the named `auth` volume at
`/app/auth`. The API stores accounts and sessions in `/app/auth/users.db`.

Run these commands from the installation directory, replacing `EMAIL` with
the user's address:

```sh
docker compose exec api python -m app.users invite EMAIL --base-url https://iono-scope.ru
docker compose exec api python -m app.users list
docker compose exec api python -m app.users disable EMAIL
docker compose exec api python -m app.users reset EMAIL --base-url https://iono-scope.ru
```

Share the one-time link printed by `invite` or `reset` directly with the user.
Use the public HTTPS origin as `--base-url` so the browser can send the secure
session cookie.

Stop the API while backing up the auth volume so the archive includes a
consistent set of SQLite files:

```sh
docker compose stop api
(umask 077
 docker compose run --rm -T --no-deps --entrypoint tar api -czf - -C /app/auth . \
   > "ionoscope-auth-$(date -u +%Y%m%dT%H%M%SZ).tar.gz"
)
docker compose start api
```

Keep the archive in restricted storage. It contains account and session data.

## Automatic updates

Merging a change to the pinned revisions, `compose.review.yml` or `nginx/` into
`main` publishes new `review-v1` images to GHCR. The images are private, so the
server needs a classic GitHub token with only the `read:packages` scope, from an
account that can read the `ionoscope` packages. Store it once for the user who
runs Compose:

```sh
docker login ghcr.io -u <github-user> --password-stdin < token.txt
chmod 600 ~/.docker/config.json
```

Watchtower reads that login from `~/.docker`. Set `IONOSCOPE_REGISTRY_AUTH_DIR`
in `.env` when the login is stored elsewhere. Renew the token before it expires,
or updates stop with an authentication error in the Watchtower log.

The optional `watchtower` service installs those images. It checks GHCR every
five minutes, recreates only containers labelled with the `ionoscope` scope,
and removes the images they replaced. Other containers on the host are left
alone. Enable it once from the installation directory after the installation
already runs the current images and their volume ownership is migrated:

```sh
echo COMPOSE_PROFILES=autoupdate >> .env
docker compose up -d --pull never
```

Watchtower replaces images, not the Compose file. When a change adds or
removes services, volumes or settings, copy the new `compose.yml` into the
installation directory and run `docker compose up -d` once. Check progress with
`docker compose logs --tail=50 watchtower`.

## November 2026 service update

This release adds independent station publication, observations even without a
ready forecast, role profiles, dataset explanations, current space-weather context
and the official ITU P.533 monthly path model. The API image builds the pinned ITU
sources and includes their verified coefficient files.

Copy the new Compose file from the release bundle before starting this version:
it adds the private `llm-service` and its API health dependency. Watchtower alone
cannot add that service. No provider key is needed. The gateway applies the same
explanation rate limit to `/api/v1/explain` and `/api/v1/explain/dataset`.

CI validates the Compose files, tests each service, builds all images and checks
that the LLM starts without a key and returns a template explanation before
publishing the bundle and GHCR images. Source revisions remain explicitly pinned
in `publish-review.yml`; source pushes require a reviewed pin update for release.

Forecast explanations now receive the selected task interval for all four roles,
the last available observation before issue time with its time offset, and a
same-UTC-slot background when sufficient history exists. Current monitoring is
kept separate from future predictions and archived data. The task time picker is
available for every role. Missing observations are never replaced with invented
future measurements.

Publication also runs the pinned API and LLM test suites and frontend checks,
then verifies the forecast-context contract for every role in the keyless LLM
container. Paid provider checks are manual and do not run in CI. The bundle
includes `source-revisions.txt` for tracing its exact service commits. Synthetic
provider checks do not certify every generated statement; the interrupted
TR169 live-data reproduction remains outside the completed verification.
