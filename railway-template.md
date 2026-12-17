# Railway template build checklist - LiteLLM AI Gateway

Step-by-step instructions to create this template in the Railway dashboard
(Workspace -> Templates -> New Template, the "template composer").
Follow it top to bottom; every value below is meant to be copied exactly.

Last verified: 2026-11-21 (image digests checked against the registries on that date).

> **Published template:** https://railway.com/deploy/litellm-ai-gateway-1 (code `litellm-ai-gateway-1`, published 2026-11-21).
>
> **How the published version differs from the step-by-step below** (learned while publishing):
> Railway's "Generate Template from Project" keeps only variables that contain `${{...}}`
> (secrets and references) and drops plain values, which would make users fill them in.
> So the published template has **no plain-value variables**:
> - `LiteLLM` start command carries the defaults:
>   `/bin/sh -c "export NUM_WORKERS=${NUM_WORKERS:-1} UI_USERNAME=${UI_USERNAME:-admin} STORE_MODEL_IN_DB=${STORE_MODEL_IN_DB:-True} REDIS_PORT=${REDIS_PORT:-6379} LITELLM_MODE=${LITELLM_MODE:-PRODUCTION} LITELLM_LOG=${LITELLM_LOG:-ERROR} NO_DOCS=${NO_DOCS:-True} ROOT_REDIRECT_URL=${ROOT_REDIRECT_URL:-/ui}; exec /app/docker/prod_entrypoint.sh --port ${PORT:-8080}"`
> - No `PORT` variable: Railway injects `PORT=8080`; the domain targets port **8080** and the healthcheck uses it.
> - `Postgres` is a plain image service `postgres:17.11@sha256:ff87138949ad9a46f32ff23bd6852b52ce024a13dffe9b4087be98292cdd3b4f`
>   with volume at `/var/lib/postgresql` (so the default `PGDATA` is a subfolder), `POSTGRES_PASSWORD=${{secret(32, ALNUM)}}`
>   and `DATABASE_URL=postgresql://postgres:${{POSTGRES_PASSWORD}}@${{RAILWAY_PRIVATE_DOMAIN}}:5432/postgres`.
> - Verified by deploying the template itself (`railway deploy -t Z4q02c`, the draft code before publishing) into an empty project with zero inputs: all services SUCCESS, readiness healthy, auth and virtual keys work.

---

## 0. Pinned versions

| Service | Image (paste into "Source image") | Version notes |
|---|---|---|
| `LiteLLM` | `ghcr.io/berriai/litellm:v1.108.32@sha256:82cf850efed986f1ccef9a0b1d4c05b142636a33c13fca14e740fe7d0e1ce735` | Upstream LTS line 1.108, released 2026-11-20. Multi-arch index (linux/amd64 + linux/arm64), cosign-signed. |
| `Postgres` | `ghcr.io/railwayapp-templates/postgres-ssl:17.11@sha256:5e806d28c18198f933d25e79989470a47a938f465bf0634e030b416961b3463e` | Railway's own Postgres image, major 17. |
| `Redis` | `redis:8.6.8@sha256:8b30009c0de4fdb3fb67deb8afab050fe454e9b233c6a2c142ec34fcc51fa7f5` | Official Docker Hub image. |

Never use `:latest`, `:main-latest`, `:main-stable` or `:lts` here. During the
2026-10-21 LiteLLM compromise, exactly those floating tags pointed at the
malicious image (see README, "Security notes").

Service names matter: the reference variables below use `Postgres` and
`Redis`. If you rename a service, update the references.

---

## 1. Postgres service

1. In the composer click **+ Add** -> **Database** -> **PostgreSQL**.
   Railway creates a service named `Postgres` with a volume and its standard
   variables. Keep all Railway-generated variables as they are
   (`POSTGRES_PASSWORD`, `PGDATA`, `DATABASE_URL`, `DATABASE_PUBLIC_URL`, ...).
2. **Settings -> Source -> Source image**: replace the image with
   `ghcr.io/railwayapp-templates/postgres-ssl:17.11@sha256:5e806d28c18198f933d25e79989470a47a938f465bf0634e030b416961b3463e`
3. **Volume**: keep the volume Railway attached at `/var/lib/postgresql/data`.
4. **Public networking**: none. Do NOT enable a TCP proxy in the template
   (users can enable it themselves for `pg_dump`; it costs egress).
5. Optional but recommended for the "Resource limits" setting (if your plan
   shows it): Memory **1 GB**, vCPU **1**.

## 2. Redis service

Create it as a plain image service (not the "Add Redis" database), so it runs
without a volume and with a memory cap. Redis only holds coordination
counters and cache here; nothing in it needs to survive a restart.

1. **+ Add** -> **Docker Image** -> `redis:8.6.8@sha256:8b30009c0de4fdb3fb67deb8afab050fe454e9b233c6a2c142ec34fcc51fa7f5`
2. Rename the service to exactly `Redis`.
3. **Variables**:

   | Name | Value |
   |---|---|
   | `REDIS_PASSWORD` | `${{secret(32, "abcdef0123456789")}}` |

4. **Settings -> Deploy -> Custom Start Command** (paste as one line):

   ```sh
   /bin/sh -c "exec docker-entrypoint.sh redis-server --requirepass \"$REDIS_PASSWORD\" --save '' --appendonly no --maxmemory 64mb --maxmemory-policy allkeys-lru"
   ```

   - `/bin/sh -c` is required because Railway runs start commands in exec form
     (no `$VAR` expansion otherwise).
   - `docker-entrypoint.sh` keeps the official image behaviour (drops to the
     `redis` user).
   - Redis 8 listens on IPv4 and IPv6 by default, so Railway private
     networking works without a `bind` override.
5. **Volume**: none. **Public networking**: none. **Healthcheck**: none (no HTTP).
6. Resource limits (optional): Memory **256 MB**, vCPU **0.5**.

## 3. LiteLLM service

1. **+ Add** -> **Docker Image** ->
   `ghcr.io/berriai/litellm:v1.108.32@sha256:82cf850efed986f1ccef9a0b1d4c05b142636a33c13fca14e740fe7d0e1ce735`
2. Rename the service to `LiteLLM`.
3. **Variables** (copy names and values exactly):

   | Name | Value | Why |
   |---|---|---|
   | `PORT` | `4000` | Port the proxy listens on; also used by Railway's healthcheck and domain. |
   | `NUM_WORKERS` | `1` | One Uvicorn worker. Each extra worker adds roughly another LiteLLM process worth of RAM. |
   | `LITELLM_MASTER_KEY` | `sk-${{secret(48, "abcdef0123456789")}}` | Admin API key. Must start with `sk-`. |
   | `LITELLM_SALT_KEY` | `sk-${{secret(48, "abcdef0123456789")}}` | Encrypts provider keys stored in the DB. Must never change after first use. |
   | `UI_USERNAME` | `admin` | Admin UI username. |
   | `UI_PASSWORD` | `${{secret(24, "abcdefghijkmnpqrstuvwxyzABCDEFGHJKLMNPQRSTUVWXYZ23456789")}}` | Separate UI password. When set, the master key is no longer accepted on the UI login form. |
   | `DATABASE_URL` | `${{Postgres.DATABASE_URL}}` | Private-network Postgres URL. |
   | `STORE_MODEL_IN_DB` | `True` | Models added in the UI are persisted in Postgres. |
   | `REDIS_HOST` | `${{Redis.RAILWAY_PRIVATE_DOMAIN}}` | Private hostname of the Redis service. |
   | `REDIS_PORT` | `6379` | |
   | `REDIS_PASSWORD` | `${{Redis.REDIS_PASSWORD}}` | |
   | `LITELLM_MODE` | `PRODUCTION` | Disables `.env` file loading inside the container. |
   | `LITELLM_LOG` | `ERROR` | Upstream production advice. Set `INFO`/`DEBUG` temporarily when troubleshooting. |
   | `NO_DOCS` | `True` | Hides the public Swagger page at `/`. |
   | `ROOT_REDIRECT_URL` | `/ui` | Visiting the domain root opens the Admin UI login instead. |
   | `PROXY_BASE_URL` | `https://${{RAILWAY_PUBLIC_DOMAIN}}` | Used for invite links and SSO callbacks. |

   Do NOT set `DISABLE_SCHEMA_UPDATE` (the proxy must run its Prisma
   migrations on start). Do NOT add provider API keys to the template.

   In the composer, mark no variable as "required user input": the template
   must deploy with zero inputs.

4. **Settings -> Deploy -> Custom Start Command** (one line):

   ```sh
   /bin/sh -c "exec /app/docker/prod_entrypoint.sh --port ${PORT:-4000}"
   ```

   The image's default command hard-codes `--port 4000`, which overrides the
   `PORT` variable. This start command makes the listen port follow `PORT`
   while still going through the upstream entrypoint script.

5. **Settings -> Deploy -> Healthcheck Path**: `/health/readiness`
   - Unauthenticated, makes no LLM provider calls, returns 503 until the
     database is reachable, so Railway only switches traffic after Prisma
     migrations finished and the DB is connected.
   - **Healthcheck Timeout**: `300` seconds (default). First boot runs all
     migrations on an empty database.
   - Never use `/health` here: it requires a key and sends real (billed)
     requests to every configured model.
6. **Settings -> Deploy -> Restart Policy**: `On Failure`, max retries `10`.
7. **Settings -> Networking -> Public Networking**: **Generate Domain**,
   target port `4000`. This is the only public service in the template.
8. **Replicas**: `1`. **Serverless / App Sleeping**: off (background jobs
   would keep waking it, and cold starts take ~1 minute).
9. **Volume**: none. LiteLLM is stateless; all state lives in Postgres.
10. Resource limits (optional): Memory **2 GB**, vCPU **2**. The process
    uses roughly 0.7-1 GB at idle with one worker; 2 GB leaves headroom for
    spikes without letting a runaway process create a large bill.

## 4. Template metadata (publish step)

- **Name**: `LiteLLM AI Gateway | Open-Source OpenAI/OpenRouter Proxy`
- **Short description** (fits the card):
  `Pinned & signed LiteLLM proxy with Postgres + Redis: one OpenAI-compatible API for 100+ LLMs, virtual keys, budgets, spend tracking. Separate UI password, lean 1-worker defaults.`
- **Category**: AI/ML
- **Tags**: `litellm`, `llm`, `ai-gateway`, `openai`, `openrouter`, `proxy`, `api-gateway`, `postgres`, `redis`
- **Icon**: a generic gateway/AI icon you own. Do not use the LiteLLM or
  BerriAI logo (PLAN section 5, rule 4).
- **Template README / overview**: paste the sections "What you get",
  "After deploy", "Monthly cost", "Security notes" and "Upgrading" from
  `README.md`. Link to the GitHub repo for the rest.
- When updated monthly, prefix the description with `[Updated <Month YYYY>]`.

## 5. Before publishing

- [ ] Every image field contains both a tag and `@sha256:` digest.
- [ ] Service names are exactly `LiteLLM`, `Postgres`, `Redis`.
- [ ] Only `LiteLLM` has a public domain.
- [ ] No real secrets anywhere; all secrets use `${{secret(...)}}`.
- [ ] Deployed once from the template into a fresh, empty project and ran
      `TEST.md` section A. Deleted that test project afterwards.
- [ ] Template Queue email notifications are on.

## 6. Monthly maintenance (version bump)

1. Read https://github.com/BerriAI/litellm/releases and the security blog
   https://docs.litellm.ai/blog/tags/security . Pick the newest **stable**
   (or LTS) release that has been public for at least 3-4 days and has no
   open incident.
2. Resolve its digest (no Docker needed):

   ```sh
   TAG=v1.108.32   # new tag
   TOKEN=$(curl -s "https://ghcr.io/token?scope=repository:berriai/litellm:pull" | python3 -c 'import json,sys;print(json.load(sys.stdin)["token"])')
   curl -sI -H "Authorization: Bearer $TOKEN" \
     -H "Accept: application/vnd.oci.image.index.v1+json" \
     "https://ghcr.io/v2/berriai/litellm/manifests/$TAG" | grep -i docker-content-digest
   ```

3. Verify the signature (cosign installed locally):

   ```sh
   cosign verify \
     --certificate-identity https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main \
     --certificate-oidc-issuer https://token.actions.githubusercontent.com \
     ghcr.io/berriai/litellm:$TAG@sha256:<digest>
   ```

4. Update the digest in `railway-template.md`, `docker-compose.yml` and
   `README.md`, deploy into a throwaway project that already has data from the
   previous version (to exercise Prisma migrations), run `TEST.md`, then
   update the template's image and the `[Updated <Month YYYY>]` tag.
