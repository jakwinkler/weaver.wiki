# Run Weaver locally and operate a deployment

A complete Weaver installation has a web app, an API, a background worker, PostgreSQL, Redis, and persistent file storage. A running web page alone does not establish that mail, imports, scheduled work, or plugin assets work.

Use a disposable local database for your first run. Production requires a deployment-specific configuration, backups, schema planning, and an actual browser acceptance check. The deployment material in this repository is not a one-command production installer for every environment.

## Local development setup

Use the package manager declared in `package.json`, currently pnpm 9.15.4. CI uses Node 22; `.nvmrc` and the Dockerfiles still specify Node 20. Prefer the CI runtime for a new source-development setup and record any different runtime you use.

From a clean checkout:

```sh
pnpm install --frozen-lockfile
cp .env.example .env
```

Edit the local `.env` before starting. Keep one `API_PUBLIC_URL=http://localhost:3000` assignment, `API_PREFIX=api/v1`, and `WEB_URL=http://localhost:5173`. The example file currently repeats `API_PUBLIC_URL` with a conflicting prefix; remove the duplicate. Set separate random JWT signing secrets and match database/Redis connection settings to your local services.

The development Compose file supplies PostgreSQL 16 and Redis 7:

```sh
docker compose -f docker/docker-compose.dev.yml up -d
pnpm build
```

Check for existing containers named `weaver-postgres` and `weaver-redis`, and port conflicts, before using that Compose file. It creates persistent volumes. Do not remove those volumes as a troubleshooting shortcut if they contain work you want to keep.

Start the API and web app in separate terminals:

```sh
pnpm --filter @weaver/api dev
```

```sh
pnpm --filter @weaver/web dev
```

Start the built worker with the same configuration explicitly loaded:

```sh
node --env-file=.env apps/worker/dist/main.js
```

The API reads `.env` through its configuration module. The worker reads process environment directly; starting it without the same environment can connect it to the wrong database or Redis instance. Keep SMTP unset for a disposable walkthrough that should not send real mail.

Open `http://localhost:5173/register`, create a fictional organization, and follow [Getting Started](https://github.com/jakwinkler/weaver/wiki/Getting-Started). The API health endpoint is `http://localhost:3000/api/v1/health`.

## Check the whole local path

Create a project and issue. Edit it and reload. Add a comment. Open a board, enable a relevant plugin, and inspect a plugin panel. Submit an intake form and confirm the created issue. Create a narrow automation and inspect its execution result.

Check worker queues separately for imports, email, and scheduled automation handoff. Verify provider login and email delivery only when those integrations are configured and you intend their external effects.

## Before operating a shared deployment

Use HTTPS and correct public URLs, production-mode secrets/cookies, persistent storage, and a trusted plugin list. Back up PostgreSQL, attachments, protected configuration, and the package/image identifiers together. Rehearse restoration into a separate environment so a backup is more than a file that exists.

Production disables automatic TypeORM schema synchronization. Inspect and approve the exact migration plan for the intended database. The repository's deployment-specific schema files target a particular baseline; they are not universal migrations for any Weaver database.

After a deployment, verify health, authentication, project access, plugin rendering, file upload/download, and the background functions you use. Retain the previous image/configuration and a tested database rollback or forward-repair plan.

For common symptoms, see [Troubleshooting](https://github.com/jakwinkler/weaver/wiki/Troubleshooting). For provider configuration, see [OAuth Sign In](https://github.com/jakwinkler/weaver/wiki/OAuth-Sign-In).

---

## Technical reference (developers and LLMs)

The guidance above covers everyday use. The details below explain API contracts, implementation, and operational limits.

### Process and data boundaries

| Component | Responsibility |
| --- | --- |
| `apps/web` | React/Vite UI and federated plugin host |
| `apps/api` | Auth, tenant context, REST, live events, plugin loading, and several queue consumers |
| `apps/worker` | Event/webhook/email/import jobs and scheduled-automation handoff |
| PostgreSQL | Public identity/install records and tenant project data |
| Redis | BullMQ queues, scheduling, and rate-limit state |
| Local or S3 storage | Attachments and other stored files |

### Configuration to verify

Database settings use `DATABASE_HOST`, `DATABASE_PORT`, `DATABASE_USER`, `DATABASE_PASSWORD`, and `DATABASE_NAME`. Redis uses `REDIS_HOST`, `REDIS_PORT`, and optional `REDIS_PASSWORD`. Public routing uses `API_PORT`, `API_PREFIX`, `API_PUBLIC_URL`, `WEB_URL`, `WEB_APP_URL`, and `CORS_ORIGINS`.

Storage uses `STORAGE_DRIVER`, `STORAGE_LOCAL_PATH`, or the S3 settings. The default attachment byte limit is 10 MiB through `ATTACHMENT_MAX_BYTES`. Production JWT access/refresh secrets must be strong, distinct values. Never put secrets in `VITE_` variables, which are client-visible build configuration.

The web client uses `VITE_API_URL` or defaults to `http://localhost:3000/api/v1`. A built web deployment needs the intended API URL at build time and correct proxy behavior afterward.

### Validation boundaries

This documentation used the exact tree of main `1b1b370` with existing built packages and fresh isolated local data/services. Registration, core pages, intake, and an event automation were exercised. The fresh-install commands are source-derived guidance, not a new clean-machine installation certification. No production deployment or migration was performed.

### Source reference

Checked against source revision [`1b1b370`](https://github.com/jakwinkler/weaver/commit/1b1b3704c37b4d1ab09347508d57968e1de38130).

- [apps/api/src/app.module.ts](https://github.com/jakwinkler/weaver/blob/1b1b3704c37b4d1ab09347508d57968e1de38130/apps/api/src/app.module.ts)
- [apps/api/src/core/database/database.module.ts](https://github.com/jakwinkler/weaver/blob/1b1b3704c37b4d1ab09347508d57968e1de38130/apps/api/src/core/database/database.module.ts)
- [apps/worker/src/config.ts](https://github.com/jakwinkler/weaver/blob/1b1b3704c37b4d1ab09347508d57968e1de38130/apps/worker/src/config.ts)
- [apps/worker/src/main.ts](https://github.com/jakwinkler/weaver/blob/1b1b3704c37b4d1ab09347508d57968e1de38130/apps/worker/src/main.ts)
- [apps/web/src/api/client.ts](https://github.com/jakwinkler/weaver/blob/1b1b3704c37b4d1ab09347508d57968e1de38130/apps/web/src/api/client.ts)
- [docker/docker-compose.dev.yml](https://github.com/jakwinkler/weaver/blob/1b1b3704c37b4d1ab09347508d57968e1de38130/docker/docker-compose.dev.yml)
- [.env.example](https://github.com/jakwinkler/weaver/blob/1b1b3704c37b4d1ab09347508d57968e1de38130/.env.example)
- [.github/workflows/ci.yml](https://github.com/jakwinkler/weaver/blob/1b1b3704c37b4d1ab09347508d57968e1de38130/.github/workflows/ci.yml)
- [deploy/weaver.usercore.com/README.md](https://github.com/jakwinkler/weaver/blob/1b1b3704c37b4d1ab09347508d57968e1de38130/deploy/weaver.usercore.com/README.md)
