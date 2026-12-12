# pre-pr

Verify a change before opening a PR by running it, not just reading it.
Covers edge cases and failure paths, not only the happy path.
Works with Claude Code and OpenAI Codex.

| Skill | What it does |
|---|---|
| `check` | Detects backend/frontend changes on the branch and runs the matching checks. Tests end to end when both changed. |
| `backend` | Runs the DB in Docker or locally, starts the service, and calls every changed endpoint with `curl` or `grpcurl`. |
| `frontend` | Runs build, lint, format check, `tsc`, React Doctor, and tests if the project has them, then drives every changed screen in a real browser. |

Each run ends with a verdict (`Ready for PR`, `Ready with notes`, `Not ready`) and a table of cases with the result of each.

It also writes sections to paste into the PR description, so reviewers can check the change without rerunning it:
- **Backend**: `## How to verify` with setup commands and copy-pasteable `curl`/`grpcurl` calls, each with its expected status and response.
- **Frontend**: `## Screenshots` with captioned screenshots, before/after pairs, and GIF or video recordings of multi-step flows. Files are saved outside the repo; drag them into the PR description to upload.

**Safety:** it uses only local or Docker databases and local dev servers, cleans up only what it started, and does not change your code unless you ask.

## Claude Code

```bash
claude plugin marketplace add rsbh/skills
claude plugin install pre-pr@rsbh
```

| Command | Verifies |
|---|---|
| `/pre-pr:check [base or focus]` | Whatever the branch changed |
| `/pre-pr:backend [base or endpoints]` | Backend: DB, curl/grpcurl, edge cases |
| `/pre-pr:frontend [base or routes]` | Frontend: browser, states, viewports |

The frontend check needs a browser tool (Claude in Chrome, a Playwright MCP server) or Playwright installed (`npx playwright install chromium`).

## Codex

```bash
codex plugin marketplace add rsbh/skills
```
Then install `pre-pr` from the Plugins directory. Use: `$check`, `$backend`, `$frontend`.

## Requirements

- Docker, or a local DB, for backend checks
- `curl`, and `grpcurl` for gRPC services
- A browser tool or Playwright for frontend checks

## License

MIT
