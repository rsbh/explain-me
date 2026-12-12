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

1. Find the base: the argument if it names a branch, else `main` or `master` (`git merge-base HEAD origin/<base>`).
2. Read `git diff <base>...HEAD` and the changed files in full.
3. List every affected route, page, component, and user flow. Include screens that use a changed shared component, hook, store, or style.

## 2. Run the app

1. Find how the project runs (`package.json` scripts, README, `.env.example`). Install dependencies if needed.
2. If it needs a backend, start it locally (the `backend` skill's setup applies) or use the project's mocks (MSW, fixtures, Storybook).
3. Start the dev server in the background, logging to a file. Wait until the URL responds.
4. Run the existing lint, type check, and tests for the changed code. Note pass/fail.

## 3. Pick the browser

Use the first one available:
1. A browser automation tool in this session (e.g. Claude in Chrome, a built-in browser, a Playwright MCP server). Open a new tab; do not take over the user's existing tabs.
2. Playwright from the command line: write a short script in a temp directory, not in the repo, and run it with `npx playwright`. Take screenshots to files and read them.

If none works, stop and say so. Do not report the UI as verified without a browser.

## 4. Write the case list before testing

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

## 5. Check each case

For every case: do the steps, take a screenshot, read the console, and check the network requests the change makes (URL, method, payload, status). Compare against what the code and the PR intent say should happen.

## 6. Clean up

Stop the dev server and anything else you started. Close the tabs you opened. Delete temp scripts.

## Report

Start with one line: `Ready for PR`, `Ready with notes`, or `Not ready`.

Then:

1. **Setup**: how the app and backend were run, and which browser tool was used
2. **Checks**: lint, type check, and test results
3. **Cases**: a table with `#`, `Screen`, `Case`, `Expected`, `Actual`, `Result` (✅ / ❌ / ⚠️). Reference the screenshot for every ❌ and ⚠️.
4. **Failures**: for each, the likely cause with `file:line` and a suggested fix
5. **Not tested**: anything you could not run, and why

Keep it short.
