---
name: pgmanager-server
description: Operate a running pgmanager Deployment on its host. Use when upgrading the server image, adding Postgres extensions the image lacks (pgvector, postgis, pg_cron), recovering from a lost admin token, managing admin-UI users, reading the audit log, or diagnosing the server, Caddy or Postgres containers. For client work (creating databases, tokens, CI), use the `pgmanager` skill.
argument-hint: "[operator task]"
---

# pgmanager-server

A Deployment is the docker-compose stack in `examples/deploy/`: `postgres`,
`pgmanager` (the server) and `caddy`. First-time setup and upgrades are written
up in `examples/deploy/README.md`; follow it rather than this file for those.

## Ground rules

- This is production. Show the user each command that restarts, recreates or
  rebuilds a container, or edits the compose file or `.env`, and run it after
  they agree. Read-only commands (`ps`, `logs`, `psql` `SELECT`s) need no
  confirmation.
- Run compose commands from the Deployment directory, the one holding its
  `docker-compose.yml`. If that file is generated from another repository
  (infrastructure as code), make the change there, because an in-place edit is
  overwritten on the next apply.
- Recreate one service at a time (`docker compose up -d <service>`), so the
  others keep serving.
- Back up before touching Postgres: `pg_dumpall` to a file, and keep a dated
  copy of `docker-compose.yml`. The `postgres-data` volume holds every managed
  database.
- `PGMANAGER_ENCRYPTION_KEY` in `.env` decrypts every stored database password.
  Keep it unchanged across upgrades and image swaps; without it the stored
  passwords are lost.

## Admin access on the host

The server listens on a local admin socket inside its container, and opening
it grants `admin`, so no token is needed:

```bash
docker compose exec pgmanager pgmanager auth whoami
# token: local:uid=0,pid=42
# scopes: admin
```

Every request over the socket is still audited with the caller's uid and pid.

**Lost admin token.** Mint a new one over the socket, then revoke the old ones
by prefix:

```bash
docker compose exec pgmanager pgmanager auth create-token --name <who> --scope admin --expires 90d
docker compose exec pgmanager pgmanager auth list-tokens
docker compose exec pgmanager pgmanager auth revoke-token <prefix>
```

**Admin-UI users.** `docker compose exec pgmanager pgmanager users --help`.
`users set-password` is the forgotten-password path and signs that user out
everywhere.

**Audit log.** `docker compose logs pgmanager | grep audit` gives one line per
request with path, status, IP and token prefix; match prefixes to names with
`auth list-tokens`.

## Postgres extensions

`db create -x <name>` can only install extensions whose files the Postgres
image already ships. Check what the running image offers:

```bash
docker compose exec postgres psql -U postgres \
  -c "SELECT name, default_version FROM pg_available_extensions ORDER BY name;"
```

The stock `postgres` image ships the contrib set (pg_trgm, pgcrypto, uuid-ossp,
citext, hstore and others) but not pgvector, postgis, timescaledb, pg_cron or
pgaudit. To add one:

1. Back up (see Ground rules).
2. Pick an image on the **same Postgres major** as the running one, because the
   data directory is not readable across majors. Either a prebuilt image that
   bundles the extension (`pgvector/pgvector:pg<major>`,
   `timescale/timescaledb-ha:pg<major>`, a postgis image), or a small
   Dockerfile `FROM` the current image that `apt-get install`s
   `postgresql-<major>-<extension>`, referenced with `build:` in compose.
3. Extensions such as `pg_cron`, `pgaudit`, `timescaledb` and
   `pg_stat_statements` must also be loaded at startup. Add them to the
   `postgres` service, for example
   `command: postgres -c shared_preload_libraries=pg_stat_statements,pg_cron`
   (`timescaledb` first if present). Without it, `CREATE EXTENSION` fails with
   `must be loaded via shared_preload_libraries`.
4. Pull or build, then recreate only `postgres`.
5. Check that `pg_available_extensions` lists the extension and that existing
   databases still answer. Moving between Alpine (musl) and Debian (glibc)
   images can change collation versions; if the logs warn about it, run
   `ALTER DATABASE <db> REFRESH COLLATION VERSION` and reindex that database.

New databases then take `-x <name>`. Existing databases opt in one at a time:

```bash
docker compose exec postgres psql -U postgres -d <db> -c "CREATE EXTENSION IF NOT EXISTS vector;"
```

## Diagnosing

| Symptom | Cause and fix |
|---|---|
| Compose refuses to start, naming `PGMANAGER_ENCRYPTION_KEY` | The key is missing from `.env`. Restore the original key; a newly generated one cannot read passwords stored under the old one. |
| `db credentials` fails to decrypt after a change | `PGMANAGER_ENCRYPTION_KEY` changed. Put the original key back. |
| `docker compose pull` says `denied` | The ghcr package is private, or the registry login expired. See "Making the package public" in `examples/deploy/README.md`. |
| Clients get the wrong host in connection strings | The Deployment advertises `PGMANAGER_API_DOMAIN`. Set `POSTGRES_PUBLIC_HOST` (and `POSTGRES_PUBLIC_PORT`) in `.env` when Postgres is reached on another name. |
| Caddy serves an old config after a Caddyfile change | The single-file bind mount pins the old inode. `upgrade.sh` detects and restarts Caddy; see "Changing the Caddyfile" in the deploy README. |
| `/api/health` returns 502 through Caddy | `docker compose ps`, then `docker compose logs caddy pgmanager`. Check the Caddyfile upstream names the `pgmanager` service. |
| Upgrade needs rolling back | Pin the previous tag in compose and recreate `pgmanager`. Metadata migrations are additive, so an older image runs against the newer schema; restore from the backup if it does not. |

After any change, `pgmanager doctor` from a client confirms the server answers
and the token still works.
