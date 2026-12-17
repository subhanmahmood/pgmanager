---
name: pgmanager
description: Use the pgmanager CLI to create, renew, list or delete project databases, get connection strings, mint or revoke API tokens, set up PR or scratch databases in CI, or switch between pgmanager servers. For work on the server itself (deploying, upgrading, Postgres extensions the image lacks, a lost admin token), use the `pgmanager-server` skill.
argument-hint: "[command] [args]"
allowed-tools: Bash(pgmanager *), Bash(jq *)
---

# pgmanager (CLI)

`pgmanager <command> --help` is the command reference, and `README.md` covers
install, login and configuration. This skill covers the choices those leave to
you.

## Before you start

Run `pgmanager doctor`. It reports the active profile, whether a token is set,
server reachability and the token's scopes. With no profile, ask the user for
the API URL and run `pgmanager login <url>`; it prints a one-time code that
someone with admin access must approve. When you are the approver, check the
client name and IP in `pgmanager auth devices` first, because approving a code
someone else started hands them a token; `pgmanager auth deny <code>` turns it
down. On a host running a compose Deployment, use the `pgmanager-server` skill:
the admin socket is inside the container, not on the host.

Add `--json` to any command whose output you parse.

## Choosing an env

- `prod`, `dev`, `staging`: one per project, permanent. Create them once.
- `pr <number>`: one per pull request, leased.
- `scratch <label>`: throwaway databases for agents and experiments, leased.
  The label matches `^[a-z][a-z0-9_]*$`.

A leased database is dropped by `pgmanager cleanup` once its lease lapses. Pass
`--ttl` on create to set the first lease, and call
`pgmanager db renew <project> <env> <key> --ttl <d>` from whatever loop keeps
using it. `--ttl` on a permanent env is an error.

Nothing runs cleanup on its own. A lapsed database is dropped only when
`pgmanager cleanup` runs, which needs a `project:*` or `admin` token, so set it
up on a schedule (a nightly CI job, for example) wherever leases are used.

## Tokens

Grant the narrowest scope that does the job, because a leaked token can do
everything its scope allows:

- CI that creates PR databases: `project:<name>:pr:*`
- An agent that needs throwaway databases: `project:<name>:env:scratch`
- One environment: `project:<name>:env:<env>`
- `admin` only for people administering the server.

The plaintext token is shown once, at creation. The 16-character prefix is the
handle for `auth list-tokens` and `auth revoke-token`. Prefer approving a
device code (`auth approve`) to sending a token over chat, because no secret
then leaves the server.

## CI

CI sets `PGMANAGER_API_URL` and `PGMANAGER_API_TOKEN`, which bypass the profile
file. Write the create step as get-or-create so a re-run of the job reuses the
database instead of failing:

```bash
pgmanager db credentials myapp pr "$PR" --json > db.json 2>/dev/null \
  || pgmanager db create myapp pr "$PR" --json > db.json
echo "DATABASE_URL=$(jq -r .connection_string db.json)" >> "$GITHUB_ENV"
```

On PR close, run `pgmanager db delete myapp pr "$PR" || true`; the `|| true`
covers a database that cleanup already removed.

## Extensions

`pgmanager db create … -x vector -x pg_trgm` installs extensions right after
creation and drops the new database if any of them fails. An
`extension "x" is not available` error means the server's Postgres image does
not ship it; that is an operator change, covered by the `pgmanager-server`
skill.

## Deleting

`pgmanager project delete` drops every database in the project, so it is
blocked for agents in this repo's `.claude/settings.json`; give the user the
command to run. `pgmanager db delete` on a permanent env drops data that has no
other copy: run it only when the user has named that exact database in this
conversation.
