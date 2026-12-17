# Agent guide

User-facing behaviour is documented in `README.md` and `examples/deploy/README.md`;
the CLI's `--help` is the command reference.

## Working in the repo

- Go tests need no Postgres: API and project tests run against the in-memory
  store in `internal/meta/mock.go`. Without a local Go toolchain, run them in a
  container:
  `docker run --rm -v "$(pwd):/app" -w /app golang:1.23-alpine go test ./...`
- The SQL in `internal/meta/postgres.go` and `internal/db/` never runs under
  `go test`. Exercise changes there against a real Postgres, such as the one in
  `docker-compose.dev.yml`.
- `web/dist` is committed so `go run` and the Docker image serve the admin UI
  without Node. After any change under `web/`, run `npm --prefix web run build`
  and commit `web/dist` with it; CI fails when the two drift.
- Before pushing, run the checks in `.github/workflows/ci.yml`.
- Commit messages and PR titles are Conventional Commits, because
  release-please derives the version and `CHANGELOG.md` from them. Leave
  `CHANGELOG.md` and `.release-please-manifest.json` to the release PR.

## Invariants

Each of these spans more than one file, so a change elsewhere can break it.

- `pgmanager serve` is the only process that holds Postgres credentials. Every
  CLI command goes through `client.Client` and the HTTP handlers, so it is
  scope-checked and audited. A direct-Postgres client path existed and was
  removed for bypassing both; new commands use the client.
  The one exception is `pgmanager users`, below.
- The admin-UI email allowlist has no HTTP route. `pgmanager users` edits it
  from the server config, so no token can create a login and provisioning works
  with the API down. `TestNoUserManagementOverHTTP` guards this.
- Leases are the only lifetime rule for keyed databases (`pr`, `scratch`). The
  age sweep in cleanup must stay limited to rows with `expires_at IS NULL`;
  when it ran unrestricted it overrode renewed leases.
  `TestReapableRespectsTheLease` pins this.
- A new kind of throwaway database is a new env, not a flag, because scopes key
  on env: that is how `project:<name>:env:scratch` gives agents a narrow token.
- `databases.instance_key` is the authority for a keyed database's key. Keep
  `pr_number` populated for `pr` rows, because the HTTP API and admin UI still
  read it. `project.ParseEnv` is the only parser for `{env}_{key}` segments.
- SQL identifiers go through `pgx.Identifier{}.Sanitize()`, passwords through
  `quoteLiteral`, and values are always `$n` parameters. The data explorer
  connects as the database's own role, never the admin user, so it reaches only
  what that database's credentials reach.
- Metadata migrations in `internal/meta/postgres.go` run at every startup. Keep
  them idempotent and additive (`ADD COLUMN IF NOT EXISTS`), so rolling back the
  server image stays a working way to undo an upgrade. The drop of the legacy
  plaintext `password` column predates this rule and is the only exception.
- The server sends `script-src 'self'`. The admin UI uses no inline scripts or
  `data:` URIs; the reasons are in `web/vite.config.ts` and
  `internal/api/middleware.go`.
- In the admin UI a 401 signs the user out and a 403 does not, because a
  narrowly scoped token legitimately gets 403 from some views. Secrets are
  fetched only on an explicit user action.

## Running servers

A production Deployment may be running on the machine you are on. Leave its
containers, volumes and `.env` as they are unless the user asks for a change,
and use the `pgmanager-server` skill for any operator task. Losing
`PGMANAGER_ENCRYPTION_KEY` makes every stored database password unreadable, and
the Postgres volume holds every managed database; neither can be recovered
without a backup.
