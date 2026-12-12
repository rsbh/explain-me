---
name: check
description: Verify a whole change before opening a PR. Detects whether the branch touches backend, frontend, or both, and runs the matching verification for each, including edge cases.
argument-hint: [base branch or area to focus on]
disable-model-invocation: true
---

Verify the change on this branch before a PR. Focus: $ARGUMENTS
(If the focus above is empty or literally "$ARGUMENTS", verify everything the branch changes.)

## 1. Classify the change

1. Find the base: the argument if it names a branch, else the PR's target branch (`gh pr view --json baseRefName` if a PR exists), else `main` or `master`. Resolve it to a ref, preferring the remote so a stale local branch does not change the diff: run `git fetch origin <base>` if possible, use `origin/<base>` if it exists (`git rev-parse --verify`), else the local `<base>`. Call the result `<base-ref>`.
2. List the changed files with `git diff --name-only <base-ref>...HEAD`.
3. Sort them:
   - **Backend**: servers, handlers, services, DB code and migrations, protos, workers, API schemas
   - **Frontend**: pages, components, styles, client state, client API calls
   - **Other**: docs, CI, config only. Say these need no runtime check, unless config changes how the app runs.

## 2. Verify

- Backend changed: follow the `backend` skill in this plugin. If you cannot load it, apply its rules: local or Docker DB only; exercise every changed entry point (endpoints with curl or grpcurl, plus changed jobs, consumers, and migrations, and endpoints affected by changed shared code); cover validation, auth, not-found, conflicts, idempotency, lists, limits, parallel writes to the same row when the change writes data, dependency failures, and side effects. After each write, query the DB directly to confirm the state, and check the service log for errors. Stop and remove only the containers and processes you started.
- Frontend changed: follow the `frontend` skill in this plugin. If you cannot load it, apply its rules: run build, lint, format check, type check, React Doctor, and tests if the project has them, then run the app against a local or mocked backend (never send test writes to staging or production), use test accounts only, drive it in a real browser, cover data states, API errors, forms, repeated actions, auth, three viewport widths, keyboard use, and console errors. Stop the app server and anything else you started before the report.
- Both changed: do the backend first but skip its cleanup step and keep it running. Point the frontend at it and test the flows end to end. Also check that the frontend handles the new backend errors and response shapes. When the frontend and end-to-end cases are done, stop the backend and remove the containers and volumes this run started.

Write the case list before testing. Do not stop at the happy path.

## Report

Start with one line: `Ready for PR`, `Ready with notes`, or `Not ready`.

Then one section per area (Backend, Frontend, End to end), each with its setup, case table, failures with `file:line`, and what was not tested.

Finish with one block ready to paste into the PR description:
- `## How to verify`: setup commands, then copy-pasteable `curl`/`grpcurl` commands with expected status and response for backend changes, and manual steps for frontend changes
- `## Screenshots`: captioned screenshots, before/after pairs, and recordings for multi-step flows, with the evidence folder path so the user can drag the files into the PR
- `## Notes`: migrations, new env vars, breaking API changes

If a PR already exists for this branch, ask before editing its description.
