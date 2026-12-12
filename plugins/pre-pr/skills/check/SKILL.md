---
name: check
description: Verify a whole change before opening a PR. Detects whether the branch touches backend, frontend, or both, and runs the matching verification for each, including edge cases.
argument-hint: [base branch or area to focus on]
disable-model-invocation: true
---

Verify the change on this branch before a PR. Focus: $ARGUMENTS
(If the focus above is empty or literally "$ARGUMENTS", verify everything the branch changes.)

## 1. Classify the change

1. Find the base: the argument if it names a branch, else `main` or `master` (`git merge-base HEAD origin/<base>`).
2. List the changed files with `git diff --name-only <base>...HEAD`.
3. Sort them:
   - **Backend**: servers, handlers, services, DB code and migrations, protos, workers, API schemas
   - **Frontend**: pages, components, styles, client state, client API calls
   - **Other**: docs, CI, config only. Say these need no runtime check, unless config changes how the app runs.

## 2. Verify

- Backend changed: follow the `backend` skill in this plugin. If you cannot load it, apply its rules: local or Docker DB only, call every changed endpoint with curl or grpcurl, cover validation, auth, not-found, conflicts, idempotency, lists, limits, dependency failures, and side effects.
- Frontend changed: follow the `frontend` skill in this plugin. If you cannot load it, apply its rules: run build, lint, format check, type check, React Doctor, and tests if the project has them, then run the app, drive it in a real browser, cover data states, API errors, forms, repeated actions, auth, three viewport widths, keyboard use, and console errors.
- Both changed: do the backend first, keep it running, then point the frontend at it and test the flows end to end. Also check that the frontend handles the new backend errors and response shapes.

Write the case list before testing. Do not stop at the happy path.

## Report

Start with one line: `Ready for PR`, `Ready with notes`, or `Not ready`.

Then one section per area (Backend, Frontend, End to end), each with its setup, case table, failures with `file:line`, and what was not tested.

Finish with one block ready to paste into the PR description:
- `## How to verify`: setup commands, then copy-pasteable `curl`/`grpcurl` commands with expected status and response for backend changes, and manual steps for frontend changes
- `## Screenshots`: captioned screenshots, before/after pairs, and recordings for multi-step flows, with the evidence folder path so the user can drag the files into the PR
- `## Notes`: migrations, new env vars, breaking API changes

If a PR already exists for this branch, ask before editing its description.
