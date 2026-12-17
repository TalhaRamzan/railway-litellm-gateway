# Test checklist - LiteLLM AI Gateway template

Three parts:

- **A. Railway deploy test**: required before publishing and after every version bump.
- **B. Local docker test**: optional pre-flight on a machine with Docker.
- **C. Static validation**: what was already checked without running containers, and what is still open.

Keep Railway tests short (a few hours), in a **separate, new Railway
project**, and delete the whole project afterwards.

---

## A. Railway deploy test

Setup

- [ ] New empty Railway project (not any existing production project).
- [ ] Deploy from the template draft (or the template URL) with zero inputs.
- [ ] All three services (`LiteLLM`, `Postgres`, `Redis`) turn green.
      Note the time the LiteLLM deployment needed: ______

Configuration checks (Railway dashboard)

- [ ] LiteLLM, Postgres and Redis images show the pinned `@sha256:` digests.
- [ ] Only `LiteLLM` has a public domain; Postgres has no TCP proxy; Redis has no domain.
- [ ] LiteLLM healthcheck path = `/health/readiness`; start command = the one in `railway-template.md`.
- [ ] Postgres has a volume; Redis and LiteLLM have none.
- [ ] Generated secrets look right: `LITELLM_MASTER_KEY` and `LITELLM_SALT_KEY` start with `sk-`,
      `UI_PASSWORD` is set, `REDIS_PASSWORD` on LiteLLM equals the one on Redis.

App checks (replace `$URL`, `$MASTER`, `$VKEY`)

- [ ] `curl -s $URL/health/liveliness` -> `"I'm alive!"`
- [ ] `curl -s $URL/health/readiness` -> JSON with `"status": "healthy"` and db `connected`.
- [ ] `curl -sI $URL/` -> redirect to `/ui` (and Swagger is not shown).
- [ ] `/ui` login with `admin` + `UI_PASSWORD` works.
- [ ] `/ui` login with `admin` + master key is **rejected**.
- [ ] Add one model in the UI (cheap model, real provider key used only for the test).
- [ ] Create a virtual key with a small budget (e.g. $1).
- [ ] Chat completion with the virtual key succeeds:
      `curl $URL/v1/chat/completions -H "Authorization: Bearer $VKEY" -H "Content-Type: application/json" -d '{"model":"<model>","messages":[{"role":"user","content":"hi"}]}'`
- [ ] Request without a key -> 401. Request with a wrong key -> 401.
- [ ] Spend for the request appears in the UI (may take ~60 s, spend writes are batched).
- [ ] LiteLLM logs show no Redis connection warnings
      (no "cross-pod coordination stays in-memory" message).

Persistence and restarts

- [ ] Redeploy LiteLLM -> model, virtual key and spend still exist.
- [ ] Restart Postgres -> after it is back, LiteLLM recovers without manual action.
- [ ] Restart Redis -> LiteLLM keeps serving requests.

Cost / resources (after 1-2 hours idle + a few requests)

- [ ] Memory graph: LiteLLM ______ MB, Postgres ______ MB, Redis ______ MB.
- [ ] CPU graph at idle: LiteLLM ______ vCPU.
- [ ] Compare with the cost table in README; update README if far off.

Upgrade path (on version bumps only)

- [ ] Deploy the **old** pinned version first, add a model + key + a request.
- [ ] Take a `pg_dump` (README, "Backup and restore").
- [ ] Switch the LiteLLM image to the new digest, deploy, watch the migration logs.
- [ ] Old model/key/spend still present; new request works.
- [ ] Rollback drill (optional): old digest + `pg_restore` works.

Cleanup

- [ ] Delete the provider key used for the test (or revoke it at the provider).
- [ ] **Delete the entire test project.**

---

## B. Local docker test (machine with Docker)

```bash
cd litellm-gateway
cp .env.example .env
# fill in: LITELLM_MASTER_KEY, LITELLM_SALT_KEY (both "sk-..."), UI_PASSWORD, POSTGRES_PASSWORD, REDIS_PASSWORD
docker compose config -q            # validates the file and that all required vars are set
docker compose pull
docker compose up -d
docker compose ps                   # all three healthy within ~2-3 minutes
docker compose logs -f litellm      # watch the Prisma migration output on first boot
```

Checks

- [ ] `curl -s localhost:4000/health/liveliness` and `/health/readiness` are healthy.
- [ ] `curl -sI localhost:4000/` redirects to `/ui`.
- [ ] Login at `http://localhost:4000/ui` with `admin` / `UI_PASSWORD`; master key rejected on the form.
- [ ] Master key works on the API:
      `curl -s localhost:4000/key/generate -H "Authorization: Bearer $LITELLM_MASTER_KEY" -H "Content-Type: application/json" -d '{}'`
- [ ] Add a model in the UI, create a virtual key, make one request.
- [ ] `docker compose restart litellm` -> model/key still there.
- [ ] `docker compose down && docker compose up -d` -> data still there (named volume).
- [ ] `docker stats --no-stream` -> note LiteLLM memory: ______ MB.
- [ ] Start-command check: set `PORT=4100` in the compose `environment`, change the port mapping
      and healthcheck URL to 4100, `up -d` -> logs show "Starting server on 0.0.0.0:4100".
      (Proves the `--port ${PORT}` start command works; revert afterwards.)
- [ ] Clean up: `docker compose down -v` (deletes the local database volume).

---

## C. Static validation done on 2026-11-21 (no Docker on the build machine)

Verified

- [x] `docker-compose.yml` parses as YAML (Ruby Psych `YAML.safe_load`), all services have pinned
      `tag@sha256:` images, and every `${VAR}` it interpolates is documented in `.env.example`.
- [x] Every variable listed in `railway-template.md` for the LiteLLM service is documented in README.
- [x] Image digests resolved directly from the registries (GHCR / Docker Hub manifest API):
  - `ghcr.io/berriai/litellm:v1.108.13` -> `sha256:65a9631f79329779a3371f4bdf185c3a4a93653254743b8722c5cbd9b9dd8a65`
    (OCI index: linux/amd64 + linux/arm64; config has `LITELLM_RELEASE_TAG=v1.108.13`,
    `ENTRYPOINT ["docker/prod_entrypoint.sh"]`, `CMD ["--port","4000"]`, `WorkingDir /app`).
    A cosign signature artifact (`sha256-<digest>.sig`) exists in GHCR.
  - `ghcr.io/railwayapp-templates/postgres-ssl:17.11` -> `sha256:5e806d28c18198f933d25e79989470a47a938f465bf0634e030b416961b3463e` (same digest as `:17`).
  - `redis:8.6.8` -> `sha256:8b30009c0de4fdb3fb67deb8afab050fe454e9b233c6a2c142ec34fcc51fa7f5` (same digest as `:8.6`).
  - The pinned LiteLLM digest is **not** one of the malicious v1.107.0 digests listed in the
    2026-10-21 incident report.
- [x] Healthcheck paths per upstream docs (docs.litellm.ai/docs/proxy/health):
      `/health/liveliness` and `/health/readiness` are unauthenticated and make no LLM calls;
      readiness returns 503 when the DB is unreachable.
- [x] From the v1.108.13 source (`litellm/proxy/proxy_cli.py`): `--port` reads env `PORT`,
      `--num_workers` reads env `NUM_WORKERS` (default 1), host defaults to `0.0.0.0`; Prisma
      migrations run on startup unless `DISABLE_SCHEMA_UPDATE=true`, with retries and a
      migration lock. Because the image CMD hard-codes `--port 4000`, the template uses a
      custom start command so `PORT` is honoured.
- [x] From `litellm/proxy/auth/login_utils.py`: UI login uses `UI_USERNAME` (default `admin`) and
      `UI_PASSWORD`; the master key is only accepted as UI password when `UI_PASSWORD` is unset.
- [x] From `litellm/proxy/proxy_server.py` / `utils.py`: `NO_DOCS=True` disables Swagger;
      `ROOT_REDIRECT_URL` is applied when docs are not at `/`; bare `REDIS_HOST`/`REDIS_PORT`/
      `REDIS_PASSWORD` enable coordination Redis, and an unreachable Redis falls back to
      in-memory instead of blocking startup.

Not yet verified (needs a real run)

- [ ] The image actually boots on Railway with the custom start command (`/bin/sh` is present in the
      image, since `prod_entrypoint.sh` uses `#!/bin/sh`, but this was not executed).
- [ ] Railway's handling of the start command when the image also has a CMD (expected harmless:
      extra args become `$0` of `sh -c`).
- [ ] First-boot migration time and whether the 300 s healthcheck timeout is always enough.
- [ ] `ROOT_REDIRECT_URL=/ui` + `NO_DOCS=True` behaviour in the browser (code-read only).
- [ ] Redis 8.6 start command (`--save ''`, maxmemory) and LiteLLM connecting over Railway private networking.
- [ ] `railwayapp-templates/postgres-ssl` running under plain docker compose (it is Railway's image;
      expected to behave like the official postgres image).
- [ ] Real memory/CPU numbers behind the README cost table (current numbers are estimates).
- [ ] `cosign verify` of the pinned digest (cosign not installed on the build machine; only the
      signature artifact's presence was checked).
- [ ] Backup/restore commands against a real Railway Postgres.

## Local run results (2026-11-21, OrbStack)
- PASS: stack healthy; `/health/readiness` → `{"status":"healthy","db":"connected"}`.
- PASS: `/` → 307 to `/ui`; `/docs` → 404 (Swagger hidden); `/v1/models` without key → 401.
- PASS: master key generates a virtual key; virtual key → 200 on `/v1/models`; UI → 200.
- PASS: `docker compose restart` → virtual key still valid (stored in Postgres).
- Measured RAM idle: LiteLLM ~570 MB, Postgres ~50 MB, Redis ~10 MB → **~0.63 GB**, roughly $6–8/month RAM on Railway.
- Not tested: real LLM call (needs a provider API key), UI login in browser, behaviour on Railway private network.
- Note: during `docker compose restart` LiteLLM logged Prisma P1017 "Server has closed the connection" spend-log errors while Postgres restarted; rows were re-queued and the proxy recovered. Expected on DB restart, but worth watching on Railway.
- PASS (browser, 2026-11-21): `/` → `/ui/login`; login with `UI_USERNAME` / `UI_PASSWORD` → dashboard loads (`?login=success`).
- Note: the dashboard shows a banner "Environment-credential login is enabled · Review". Upstream nudges admins to move to DB users/SSO; harmless, but mention it in README so users aren't surprised.
- Note: the login page redirects to `PROXY_BASE_URL` host (localhost vs 127.0.0.1); on Railway `PROXY_BASE_URL` must be the public domain.

## Railway deploy results (2026-11-21, Hobby plan, project created and deleted within ~5 minutes)
- PASS: image field accepts `tag@sha256:digest` for both LiteLLM (GHCR) and Redis (Docker Hub).
- PASS: `${{secret(...)}}`, `sk-${{secret(...)}}`, `${{Postgres.DATABASE_URL}}`, `${{Redis.RAILWAY_PRIVATE_DOMAIN}}`, `${{Redis.REDIS_PASSWORD}}` and `https://${{RAILWAY_PUBLIC_DOMAIN}}` all resolve.
- PASS: Redis custom start command (`/bin/sh -c "exec docker-entrypoint.sh redis-server --requirepass ..."`) starts, "Ready to accept connections".
- PASS: LiteLLM custom start command + healthcheck `/health/readiness` → deployment SUCCESS; readiness `{"status":"healthy","db":"connected"}`.
- PASS: public domain: `/` → 307 to `https://<domain>/ui`, `/docs` 404, `/v1/models` without key 401, master key creates a virtual key, virtual key → 200, `/ui/` 200.
- Measured RAM on Railway (idle): LiteLLM ~700 MB, Postgres ~133 MB, Redis ~8 MB → ~0.84 GB ≈ $8–9/month RAM.
- Note: `/cache/ping` returns "Cache not initialized": expected, response caching is off; Redis is used for router/rate-limit coordination. No Redis connection errors in logs. (Not checked from inside Redis: `railway ssh` needs SSH keys on the account.)
- Note for template composer: service settings (start command, healthcheck) set after the first deploy only apply after a redeploy; in the composer they are set before the first deploy, so this does not affect users.

## Upgrade log 2026-12-17: v1.108.13 -> v1.108.32

- v1.108.31 was the planned bump, but 5 high advisories (published 2026-12-16: pass-through auth, MCP tool access,
  SSRF via Langfuse host / SAP key) are patched only in 1.108.32 / 1.114.0, so we took v1.108.32 (LTS, 2026-12-16)
  despite the 3-4 day wait rule: the old pin is affected too.
- `ghcr.io/berriai/litellm:v1.108.32` -> `sha256:82cf850efed986f1ccef9a0b1d4c05b142636a33c13fca14e740fe7d0e1ce735`
- cosign verify (identity BerriAI/project-releaser release.yml@refs/heads/main, issuer GitHub Actions): PASS
- Local: liveliness alive, readiness healthy (db connected), /key/generate OK, /ui 200: PASS
- Live template image switched in the composer (API shows v1.108.32 digest); description updated; template deploy test in an empty project: LiteLLM/Postgres/Redis SUCCESS, /health/liveliness alive; test project deleted. PASS
