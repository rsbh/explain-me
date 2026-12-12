---
name: backend
description: Verify a backend change before opening a PR. Runs the service against a local or Docker database, calls every changed endpoint with curl or grpcurl, and tests edge cases and failure paths, not just the happy path.
argument-hint: [base branch or endpoints to focus on]
disable-model-invocation: true
---

Verify the backend change on this branch before a PR. Focus: $ARGUMENTS
(If the focus above is empty or literally "$ARGUMENTS", verify everything the branch changes.)

Prove it works by running it. Reading the code is not verification. Every claim in the report needs a command and its real output.

## Safety

- Use only a local or Docker database. Never connect to a shared, staging, or production database, even if the config points there. If the only DB config you find is remote, stop and ask.
- Do not put real secrets in commands or the report. Use local test credentials.
- Track every container, process, and port you start. Stop and remove only those at the end.
- Do not change application code unless the user asked you to fix things. Report failures instead.

## 1. Scope the change

1. Find the base: the argument if it names a branch, else the PR's target branch (`gh pr view --json baseRefName` if a PR exists), else `main` or `master`. Resolve it to a ref, preferring the remote so a stale local branch does not change the diff: run `git fetch origin <base>` if possible, use `origin/<base>` if it exists (`git rev-parse --verify`), else the local `<base>`. Call the result `<base-ref>`.
2. Read `git diff <base-ref>...HEAD` and the changed files in full.
3. List every changed entry point: HTTP routes, gRPC methods, GraphQL resolvers, jobs, consumers, CLI commands, migrations. Include unchanged endpoints whose behavior changes because of shared code you changed.

## 2. Bring up dependencies

1. Look for how the project runs locally, in this order: `docker-compose*.yml` / `compose*.yaml`, `Makefile` / `justfile` / `Taskfile`, `package.json` scripts, README or CONTRIBUTING, `.env.example`.
2. Start the database and other dependencies (cache, queue) with the project's own setup. If there is none, start a throwaway container, e.g. `docker run -d --rm --name prepr-postgres -e POSTGRES_PASSWORD=test -p 127.0.0.1:55432:5432 postgres:16`, using a free port. Always bind published ports to `127.0.0.1` so the DB is not reachable from the network.
3. Wait until it is healthy (`pg_isready`, `mysqladmin ping`, `redis-cli ping`, or the compose healthcheck). Do not use fixed sleeps when a readiness check exists.
4. Run migrations, then seed the minimum data the cases need. Note what you seeded.
5. If a migration changed, also check that it applies to a fresh DB and, if the project supports it, that it rolls back.

## 3. Run the service

1. Start it the way the project does, in the background, logging to a file you can read.
2. Wait for the health endpoint or the port to open.
3. Run the existing test suite for the changed packages. Note pass/fail.

## 4. Write the case list before testing

For each changed entry point, write the cases first, then run them. Cover every row that applies:

| Area | Cases |
|---|---|
| Happy path | Valid request, expected response body, status, and DB state |
| Input validation | Missing required field, empty string, null, wrong type, out-of-range number, too long, unicode/emoji, leading/trailing spaces, extra unknown fields, malformed JSON/proto |
| Auth | No token, invalid token, expired token, valid token for the wrong user or tenant, missing role/permission |
| Not found | Unknown ID, deleted resource, ID in wrong format |
| Conflicts | Duplicate create, unique-constraint violation, stale update/version mismatch |
| Idempotency | Same request twice (POST, PUT, DELETE); retry after partial failure |
| Lists | Empty result, one item, page boundaries, page size 0 / negative / huge, invalid cursor, sort and filter combinations |
| Limits | Large payload, many items, rate limits if any |
| Concurrency | Two parallel writes to the same row (run with `&` and `wait`) when the change touches writes |
| Dependencies | DB down or slow, downstream service erroring: does it return a clean error, not hang or 500 with a stack trace |
| Side effects | Rows written, events published, cache invalidated, nothing written on failure (transaction rolled back) |
| Compatibility | Old clients: removed or renamed fields, changed status codes, changed defaults |

## 5. Call it

HTTP: use `curl -sS -i` (or `-w '\n%{http_code}\n'`) so status and headers show. Pass JSON with `-H 'Content-Type: application/json' -d '…'`.

gRPC: use `grpcurl`. Try reflection first (`grpcurl -plaintext localhost:PORT list`). If reflection is off, pass the protos: `grpcurl -plaintext -import-path <dir> -proto <file> -d '{…}' localhost:PORT pkg.Service/Method`. Check the gRPC status code (`InvalidArgument`, `NotFound`, `PermissionDenied`, `Unauthenticated`, `AlreadyExists`, …), not only the message. Send metadata with `-H 'authorization: Bearer …'`.

After each write, query the DB directly (`psql`, `mysql`, `mongosh`, …) to confirm the state. Check the service log for errors and stack traces after each case.

If a tool is missing (`grpcurl`, a DB client), say so and suggest the install command. Do not skip the cases silently.

## 6. Write the reviewer section

Write a `## How to verify` section, ready to paste into the PR description, so a reviewer can rerun the checks without reading this session:

1. **Setup**: the exact commands to start the DB, run migrations, seed data, and start the service, in order.
2. **Requests**: one copy-pasteable `curl` or `grpcurl` command per case that matters: the happy path, every case that changed behavior, and the main error cases. Under each, the expected status (HTTP code or gRPC status) and a trimmed expected response.
3. Make every command runnable as-is on a fresh checkout: `localhost` URLs, local ports, seeded IDs. Put tokens and secrets in env vars (`$TOKEN`), and say how to get them locally. Never paste a real secret.
4. Use a `bash` code block per step. Keep it to the cases a reviewer needs, not the full matrix.

If a PR already exists for this branch (`gh pr view`), ask before editing its description. Otherwise give the section in the report for the user to paste.

## 7. Clean up

Stop the service and remove the containers and volumes you started. Leave anything that was already running alone.

## Report

Start with one line: `Ready for PR`, `Ready with notes`, or `Not ready`.

Then:

1. **Setup**: how the DB and service were run, and the commands used
2. **Tests**: the existing suite result
3. **Cases**: a table with `#`, `Entry point`, `Case`, `Expected`, `Actual`, `Result` (✅ / ❌ / ⚠️). Put the exact command and trimmed output for every ❌ and ⚠️ under the table.
4. **Failures**: for each, the likely cause with `file:line` and a suggested fix
5. **Not tested**: anything you could not run, and why
6. **How to verify**: the reviewer section from step 6

Keep it short. Do not paste full outputs for passing cases.
