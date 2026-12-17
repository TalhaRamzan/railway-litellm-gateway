# LiteLLM AI Gateway on Railway

**One OpenAI-compatible API for 100+ LLM providers** (OpenAI, Anthropic,
OpenRouter, Gemini, Bedrock, Azure, Mistral, Groq, Ollama, ...), with virtual
API keys, per-key budgets, rate limits, spend tracking, fallbacks and an Admin
UI. Runs the official [LiteLLM](https://github.com/BerriAI/litellm) proxy image
with Railway Postgres and Redis.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/litellm-ai-gateway-1)

> **Unofficial community template.** Not affiliated with or endorsed by
> BerriAI / LiteLLM or Railway. "LiteLLM" is used only to describe the
> software this template deploys.

| | |
|---|---|
| LiteLLM version | **v1.108.32** (LTS line), image pinned by digest |
| Services | `LiteLLM` (public) + `Postgres` (volume) + `Redis` (no volume) |
| Typical cost | **~$9-14 / month** of Railway usage at light traffic (see below) |
| Inputs needed | None. All secrets are generated on deploy. |

---

## What you get

- **Pinned, signed upstream image**:
  `ghcr.io/berriai/litellm:v1.108.32@sha256:82cf850e...1ce735`. No PyPI
  install, no custom build, no wrapper script. The image cannot change under
  you, even if a tag is re-pointed upstream.
- **Separate Admin UI password.** The UI login uses `UI_PASSWORD`; the API
  master key is a different secret. (Most LiteLLM templates use the master key
  as the UI password, so one leaked value gives away both.)
- **Lean defaults to avoid bill shock**: 1 worker, Redis capped at 64 MB with
  no persistence, suggested memory limits per service, monthly cost written
  down below.
- **Locked down by default**: only the LiteLLM service is public; Postgres
  and Redis are private-network only and password protected. The public
  Swagger page is hidden and the domain root redirects to the login page.
- **Correct healthcheck**: `/health/readiness` (unauthenticated, no LLM
  calls, waits for the database). Never `/health`, which sends billed test
  requests to every model.
- **Upgrade and rollback runbook** that follows upstream's migration
  guidance, plus a backup/restore procedure.

### Use cases

- Give every app, teammate or customer its own virtual key with a budget,
  instead of sharing your OpenAI/Anthropic keys.
- Point Cursor, Claude Code, Open WebUI, LibreChat, n8n, LangChain or any
  OpenAI SDK at one URL and switch providers without code changes.
- Track spend per key, team or model; set rate limits; add fallbacks
  between providers.
- A self-hosted alternative to a hosted router such as OpenRouter: you bring
  your own provider keys and keep the logs in your own database.

## Services

| Service | Image | Public | Storage | Purpose |
|---|---|---|---|---|
| `LiteLLM` | `ghcr.io/berriai/litellm:v1.108.32@sha256:82cf850efed986f1ccef9a0b1d4c05b142636a33c13fca14e740fe7d0e1ce735` | Yes (HTTPS) | none (stateless) | Proxy API + Admin UI at `/ui` |
| `Postgres` | `postgres:17.11@sha256:ff87138949ad9a46f32ff23bd6852b52ce024a13dffe9b4087be98292cdd3b4f` | No | Railway volume at `/var/lib/postgresql` | Keys, users, teams, models, spend logs |
| `Redis` | `redis:8.6.8@sha256:8b30009c0de4fdb3fb67deb8afab050fe454e9b233c6a2c142ec34fcc51fa7f5` | No | none (in-memory, 64 MB cap) | Cross-worker/replica coordination: spend counters, budget windows, rate limits, job locks |

Redis is optional while you run a single replica. If it is unreachable,
LiteLLM falls back to in-memory coordination. It becomes required as soon
as you scale to more than one replica.

## After deploy (5 minutes)

1. Wait until the `LiteLLM` deployment is green (first boot runs the database
   migrations, typically 1-3 minutes).
2. Open the service's public URL. You are redirected to `/ui`.
3. Log in with username `admin` and the `UI_PASSWORD` value from
   **LiteLLM -> Variables**.
4. **Models -> Add Model**: pick a provider, paste your provider API key,
   and choose models. Keys are stored encrypted in Postgres with
   `LITELLM_SALT_KEY`.
   Tip: one OpenRouter key added as `openrouter/*` exposes all OpenRouter
   models.
5. **Virtual Keys -> Create Key**: set allowed models, a budget and limits.
   Hand this key to your app, never the master key.
6. Test it:

   ```bash
   curl https://YOUR-DOMAIN.up.railway.app/v1/chat/completions \
     -H "Authorization: Bearer sk-YOUR-VIRTUAL-KEY" \
     -H "Content-Type: application/json" \
     -d '{"model": "gpt-4o-mini", "messages": [{"role": "user", "content": "Hello"}]}'
   ```

   Any OpenAI SDK works with `base_url="https://YOUR-DOMAIN.up.railway.app"`
   and the virtual key as `api_key`.

## Environment variables

The template sets only secrets and references, so it deploys with **zero
inputs**. Every other setting has a default inside the `LiteLLM` start command
(`${VAR:-default}`), so you can override any of them by simply adding the
variable to the `LiteLLM` service.

Set by the template:

| Variable | Value | Notes |
|---|---|---|
| `LITELLM_MASTER_KEY` | `sk-` + 48 random hex | Admin API key (`Authorization: Bearer ...`). Keep it for automation/admin only. |
| `LITELLM_SALT_KEY` | `sk-` + 48 random hex | Encrypts stored provider keys. **Never change it** after adding models, or stored credentials become unreadable. Back it up somewhere safe. |
| `UI_PASSWORD` | 24 random chars | Admin UI password (username `admin`). When set, the master key is not accepted on the login form. |
| `DATABASE_URL` | `${{Postgres.DATABASE_URL}}` | Private network URL. |
| `REDIS_HOST` | `${{Redis.RAILWAY_PRIVATE_DOMAIN}}` | |
| `REDIS_PASSWORD` | `${{Redis.REDIS_PASSWORD}}` | |
| `PROXY_BASE_URL` | `https://${{RAILWAY_PUBLIC_DOMAIN}}` | Used in invite links / SSO callbacks. Update it if you add a custom domain. |

Defaults in the start command (add the variable to override):

| Variable | Default | Notes |
|---|---|---|
| `PORT` | Railway's `8080` | The public domain targets 8080. |
| `NUM_WORKERS` | `1` | Uvicorn workers. Raise only with more vCPU/RAM. |
| `UI_USERNAME` | `admin` | |
| `STORE_MODEL_IN_DB` | `True` | Models/settings added in the UI persist in Postgres. |
| `REDIS_PORT` | `6379` | |
| `LITELLM_MODE` | `PRODUCTION` | Disables `.env` loading in the container. |
| `LITELLM_LOG` | `ERROR` | Use `INFO` or `DEBUG` temporarily when troubleshooting. |
| `NO_DOCS` | `True` | Hides Swagger. Set `False` to bring the API docs back. |
| `ROOT_REDIRECT_URL` | `/ui` | Domain root opens the Admin UI. |

Redis service: `REDIS_PASSWORD` (random). Postgres service:
`POSTGRES_PASSWORD` (random) and `DATABASE_URL`.

Provider keys (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, ...) can also be set
as variables on the `LiteLLM` service and referenced from the UI as
`os.environ/OPENAI_API_KEY`, but adding them in the UI is simpler.

Not used by this template: a `config.yaml`. Everything is configured through
the Admin UI and stored in Postgres. Settings that only exist in
`config.yaml` would need a small custom image; see the upstream docs.

## Monthly cost

Railway bills usage: RAM $10/GB-month, vCPU $20/vCPU-month, volume
$0.15/GB-month, egress $0.05/GB (Railway pricing page, checked 2026-11-21).
LLM provider charges are separate and go to your providers.

Estimate for light traffic (a few thousand requests/day). These are
estimates, not measurements; check **Project -> Usage** after a few days.

| Service | Typical RAM | Typical CPU | ~ Cost / month |
|---|---|---|---|
| LiteLLM (1 worker) | 0.7-1.0 GB | 0.02-0.1 vCPU | $7.5-12 |
| Postgres | 0.1-0.2 GB + 1 GB volume | ~0.01 vCPU | $1-2.5 |
| Redis | < 30 MB | ~0 | ~$0.3 |
| **Total** | | | **~$9-14** |

- **Hobby plan** ($5/month, includes $5 of usage) is the right fit; you pay
  roughly $4-9 on top. **Trial** (1 GB per service) is too small for
  LiteLLM to run reliably; **Free** (0.5 GB) cannot run it.
- Set the suggested memory limits (Service -> Settings -> Resource limits):
  LiteLLM 2 GB, Postgres 1 GB, Redis 256 MB. They cap a runaway process
  rather than cost anything.
- Spend logs grow with traffic. Set a retention period in the Admin UI
  (spend log settings, `maximum_spend_logs_retention_period`, e.g. `30d`)
  so the Postgres volume does not grow forever.
- What makes it expensive: more workers or replicas (each adds ~1 GB),
  and very high request volume. Scale only when you need to.

## Security notes

- **Secrets** are generated per deploy with Railway's `${{secret()}}`. This
  repository contains no real keys.
- **Use virtual keys** for apps and people. Keep `LITELLM_MASTER_KEY` for
  administration only. Rotate a leaked master key by changing the variable
  and redeploying. Do **not** rotate `LITELLM_SALT_KEY`.
- **Admin UI**: after first login you can create a named admin user with
  its own password (Internal Users), and later switch off the shared
  `admin` login with upstream's `general_settings.disable_env_credential_login`
  ([docs](https://docs.litellm.ai/docs/proxy/ui)). Create the new admin
  first, or you lock yourself out.
- Brute force: LiteLLM blocks an address after 10 failed logins within 60
  seconds for 5 minutes (upstream default).
- **Supply-chain incidents (verified, 2026)**. LiteLLM had two
  supply-chain compromises this year:
  - **2026-03-24**: malicious `litellm` **PyPI** packages `1.82.7` and
    `1.82.8` (credential stealer) were live for about 40 minutes. LiteLLM
    states that users of the official proxy Docker image were not
    impacted. Clean releases resumed with `v1.83.0`.
    Source: [LiteLLM security update, March 2026](https://docs.litellm.ai/blog/security-update-march-2026).
  - **2026-10-21**: release **v1.107.0** was compromised on PyPI **and**
    in the container registries. On GHCR and Docker Hub, the tags
    `v1.107.0`, `latest`, `main-latest` and `main-stable` (and the
    `litellm-database` / `litellm-non_root` variants) pointed to malicious
    images for roughly 2-2.5 hours. Anyone who pulled a floating tag in
    that window got the malware.
    Sources: [LiteLLM incident report](https://docs.litellm.ai/blog/security-incident-oct-21-2026),
    [LiteLLM security blog index](https://docs.litellm.ai/blog/tags/security).
  - **What this template does about it**: it deploys only the official
    image, pinned by immutable digest (never a floating tag), at a version
    released after both incidents (v1.108.32, Dec 2026 security patch) whose cosign signature is verified in the
    registry. It never runs `pip install litellm`. Version bumps wait a few
    days after an upstream release and check the LiteLLM security blog
    first.
  - If you ever ran `v1.107.0` or pulled `latest`/`main-*` on
    2026-10-21, follow the incident report: treat the host as compromised
    and rotate every provider key, the master key and the database password.

## Upgrading LiteLLM

LiteLLM releases weekly and runs **Prisma database migrations
automatically on startup**. A failed migration makes the new deployment
fail its healthcheck, and Railway keeps the old one running. Image-only
rollbacks after a successful migration are **not** safe (upstream advice);
roll back with a database backup.

1. Read the release notes between your version and the target
   (https://github.com/BerriAI/litellm/releases) and the security blog.
   Look for "breaking" and "migration" notes.
2. **Back up Postgres** (next section). Keep the dump together with the
   current image digest.
3. Resolve the new digest (see `railway-template.md`, "Monthly
   maintenance") and set **LiteLLM -> Settings -> Source image** to
   `ghcr.io/berriai/litellm:<new-tag>@sha256:<digest>`.
4. Deploy and watch the logs for the migration step, then open `/ui` and
   make one test request.
5. **Rollback**: set the old image digest back **and** restore the
   pre-upgrade dump into Postgres. Writes made after the backup are lost.

This repository is bumped and re-tested monthly; the template description
shows `[Updated <Month YYYY>]`.

## Backup and restore

What matters is Postgres (keys, users, models, encrypted provider keys,
spend logs) plus the value of `LITELLM_SALT_KEY` (without it, stored
provider keys cannot be decrypted).

- If your Railway plan offers volume backups, enable scheduled backups on
  the `Postgres` volume (Postgres service -> Backups).
- Manual dump from your machine (needs `pg_dump` 17+):
  1. Postgres service -> Settings -> Networking -> enable **TCP Proxy**
     (temporarily; it exposes the DB to the internet with its password).
  2. Build the public URL from the Postgres variables (the template's plain
     `postgres` image has no `DATABASE_PUBLIC_URL`; Railway adds
     `RAILWAY_TCP_PROXY_DOMAIN`/`RAILWAY_TCP_PROXY_PORT` once the proxy is on):

     ```bash
     DATABASE_PUBLIC_URL="postgresql://postgres:<POSTGRES_PASSWORD>@<RAILWAY_TCP_PROXY_DOMAIN>:<RAILWAY_TCP_PROXY_PORT>/postgres"
     pg_dump --format=custom --no-owner --file litellm-$(date +%F).dump "$DATABASE_PUBLIC_URL"
     ```

  3. Disable the TCP proxy again.
- Restore into an empty database (stop the LiteLLM service first):

  ```bash
  pg_restore --clean --if-exists --no-owner --dbname "$DATABASE_PUBLIC_URL" litellm-YYYY-MM-DD.dump
  ```

## Scaling

- More throughput on one instance: raise `NUM_WORKERS` (match vCPU) and the
  memory limit together.
- More instances: increase replicas. Redis is already wired for
  cross-replica coordination. Keep total DB connections below Postgres'
  limit (about 10 per worker per replica).

## Local test (optional)

`docker-compose.yml` mirrors the Railway setup with the same images,
start commands and healthcheck:

```bash
cp .env.example .env   # fill in the required values
docker compose up -d
open http://localhost:4000/ui
```

See `TEST.md` for the full checklist.

## Troubleshooting

- **Deployment stuck "unhealthy" on first deploy**: Postgres may still be
  initialising. Check the LiteLLM logs for the migration output; redeploy
  once Postgres is green.
- **Out of memory / restarts**: raise the LiteLLM memory limit or lower
  `NUM_WORKERS`. Trial plans are too small.
- **"Invalid credentials" on the UI**: use `UI_PASSWORD`, not the master key.
- **Provider keys show as unreadable** after editing variables:
  `LITELLM_SALT_KEY` was changed. Restore the original value.

## Credits and license

- [LiteLLM](https://github.com/BerriAI/litellm) by BerriAI. The open-source
  proxy is MIT licensed; the `enterprise/` features are under a separate
  commercial license and are not used or enabled by this template. See the
  [upstream license](https://github.com/BerriAI/litellm/blob/main/LICENSE).
- The official [Postgres image](https://hub.docker.com/_/postgres) (Railway
  template; local compose uses [Railway's postgres-ssl](https://github.com/railwayapp-templates/postgres-ssl))
  and the official [Redis image](https://hub.docker.com/_/redis) (Redis 8 is
  available under RSALv2/SSPLv1/AGPLv3).
- The files in this repository are MIT licensed (see `LICENSE`). That
  license covers only these files, not the software they deploy.
