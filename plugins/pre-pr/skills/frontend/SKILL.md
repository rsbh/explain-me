---
name: frontend
description: Verify a frontend change before opening a PR. Runs the app, drives it in a real browser, and checks every changed screen across states, inputs, errors, viewports, and keyboard use, not just the happy path.
argument-hint: [base branch, routes, or components to focus on]
disable-model-invocation: true
---

Verify the frontend change on this branch before a PR. Focus: $ARGUMENTS
(If the focus above is empty or literally "$ARGUMENTS", verify everything the branch changes.)

Prove it works in a real browser. Type checks and unit tests are not enough. Every claim in the report needs something you saw: a screenshot, page text, a console log, or a network request.

## Safety

- Run against a local dev server with a local or mocked backend. Do not submit forms or trigger writes against staging or production.
- Use test accounts only. Do not type real credentials or payment details.
- Do not click things that open native `alert`/`confirm` dialogs unless needed; they can block browser automation.
- Track every server and process you start. Stop only those at the end.
- Do not change application code unless the user asked you to fix things. Report failures instead.

## 1. Scope the change

1. Find the base: the argument if it names a branch, else the PR's target branch (`gh pr view --json baseRefName` if a PR exists), else `main` or `master`. Resolve it to a ref, preferring the remote so a stale local branch does not change the diff: run `git fetch origin <base>` if possible, use `origin/<base>` if it exists (`git rev-parse --verify`), else the local `<base>`. Call the result `<base-ref>`.
2. Read `git diff <base-ref>...HEAD` and the changed files in full.
3. List every affected route, page, component, and user flow. Include screens that use a changed shared component, hook, store, or style.

## 2. Run the app

1. Find how the project runs (`package.json` scripts, README, `.env.example`). Install dependencies if needed.
2. If it needs a backend, start it locally (the `backend` skill's setup applies) or use the project's mocks (MSW, fixtures, Storybook).
3. Run the static checks (next section) before opening the browser.
4. Start the dev server in the background, logging to a file. Wait until the URL responds.

## 3. Run static checks

Run each check the project has. Prefer the project's own script (`package.json` scripts, `Makefile`), run with the project's package manager (look at the lockfile: `pnpm-lock.yaml`, `yarn.lock`, `bun.lockb`, `package-lock.json`). When there is no script, call the tool with `npx`, which uses the project's installed version. Exception: in a Yarn PnP project (a `.pnp.cjs` file, no `node_modules`), `npx` cannot find installed tools, so use `yarn exec <tool>` instead.

| Check | Look for | Run |
|---|---|---|
| Build | a `build` script | the production build. Note new warnings, e.g. bundle size. |
| Lint | `lint` script, ESLint, Biome, or oxlint config | lint without `--fix`, e.g. `npx eslint .`, `npx biome lint .`, `npx oxlint` |
| Format | `format:check` script, Prettier or Biome config | check mode only: `npx prettier --check .`, `npx biome format .` (no `--write`) |
| Types | `typecheck` / `tsc` script, or a `tsconfig.json` | `npx tsc --noEmit` (`npx vue-tsc --noEmit` / `npx svelte-check` for Vue or Svelte) |
| React Doctor | a React project (`react` in dependencies) | `npx -y react-doctor@latest .`, even if the project does not list it. Report its score and the issues in changed files. |
| Tests | `test` script | the tests for the changed code, in CI mode (no watch) |

- A check is available when the project has its config, script, or dependency (React Doctor: any React project). Skip a check that is not, and list it under Not tested. Do not add new tools or config to the repo.
- Never run a fixing variant (`--fix`, `--write`). Report what would change instead.
- Separate new problems in files this branch changed from problems that were already there on the base branch.
- If the build or type check fails, report it and stop before browser testing unless the dev server still runs.

## 4. Pick the browser

Use the first one available:
1. A browser automation tool in this session (e.g. Claude in Chrome, a built-in browser, a Playwright MCP server). Open a new tab; do not take over the user's existing tabs.
2. Playwright as a library: make a temp directory outside the repo, install it there (`npm init -y && npm i playwright && npx playwright install chromium`), write a short script that imports `playwright`, and run it with `node script.mjs`. (`npx playwright` runs the test runner, not a script.) Save screenshots outside the repo and read them.

If none works, stop and say so. Do not report the UI as verified without a browser.

## 5. Write the case list before testing

For each affected screen or flow, write the cases first, then run them. Cover every row that applies:

| Area | Cases |
|---|---|
| Happy path | The main flow end to end, with the expected result on screen and in the network request |
| Data states | Loading, empty, one item, many items (scroll, pagination), very long text, missing optional fields |
| Errors | API returns 400, 401/403, 404, 500; network offline or slow; the UI shows a clear message and can recover |
| Forms | Required fields empty, invalid formats, max length, unicode/emoji, paste, leading/trailing spaces, server-side validation errors shown in the right place |
| Actions | Double click / double submit, cancel midway, back button, refresh mid-flow, deep link straight to the page |
| Auth | Logged out, session expired, user without permission |
| Layout | Mobile (375px), tablet (768px), desktop (1440px); no overflow, overlap, or cut-off text |
| Keyboard and a11y | Tab order, visible focus, Enter/Escape behave, labels on inputs, images have alt text, dialogs trap focus |
| Theme and locale | Dark mode, and RTL or long translations if the app supports them |
| Console | No new errors or warnings; no failed or duplicate network requests |

To force error and edge states, use the project's mocks, route interception (`page.route` in Playwright), the browser's offline mode, or seeded data. Say which you used.

## 6. Check each case

For every case: do the steps, take a screenshot, read the console, and check the network requests the change makes (URL, method, payload, status). Compare against what the code and the PR intent say should happen.

## 7. Capture evidence for reviewers

Reviewers must be able to see the change without running it.

1. Save evidence to a folder outside the repo, e.g. `$TMPDIR/pre-pr-<branch>/`. Do not commit images or videos to the repo unless the user asks.
2. **Screenshots**: one per changed screen and per important state (happy path, empty, error, validation, mobile width). Name them by case: `01-checkout-happy.png`, `04-checkout-card-declined.png`, `07-checkout-mobile.png`.
3. **Before and after**: if the change alters existing UI, also capture the same screen on the base branch (or the deployed version), and pair them.
4. **Recording**: for any flow with more than one step, animation, or interaction (drag, hover, transitions), record it: a GIF with the browser tool's recorder if it has one, or a Playwright video (`recordVideo` in the browser context, saved as `.webm`). Keep each under about 30 seconds and 10 MB.
5. Write a `## Screenshots` section, ready to paste into the PR description: a short caption per file, before/after pairs side by side in a table, and the file path to drag in. GitHub uploads images and videos (`.png`, `.gif`, `.mp4`, `.webm`) dropped into the PR description box. `gh` cannot attach them, so tell the user to drag the files in.
6. Add a short `## How to verify` with the commands to run the app and the steps to reproduce each case by hand.

If a PR already exists for this branch (`gh pr view`), ask before editing its description.

## 8. Clean up

Stop the dev server and anything else you started. Close the tabs you opened. Delete temp scripts. Keep the evidence folder and tell the user its path.

## Report

Start with one line: `Ready for PR`, `Ready with notes`, or `Not ready`.

Then:

1. **Setup**: how the app and backend were run, and which browser tool was used
2. **Static checks**: a table of build, lint, format, types, React Doctor, and tests with ✅ / ❌ / skipped, and the errors in changed files
3. **Cases**: a table with `#`, `Screen`, `Case`, `Expected`, `Actual`, `Result` (✅ / ❌ / ⚠️). Reference the screenshot for every ❌ and ⚠️.
4. **Failures**: for each, the likely cause with `file:line` and a suggested fix
5. **Not tested**: anything you could not run, and why
6. **Evidence**: the folder path, and the `## Screenshots` and `## How to verify` sections from step 7

Keep it short.
