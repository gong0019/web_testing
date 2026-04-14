---
name: web-e2e-testing
description: |
  Run end-to-end tests for Web user flows such as login, search, form submission, cart, checkout, and multi-step business operations. Use this skill when the task requires Playwright-based browser automation, route-to-route flow verification, account-based testing, screenshots, videos, traces, or reusable E2E templates under TEST/templates/e2e.
---

# Web E2E Testing

Use this skill for real user-path testing in the browser.

## Trigger

Use this skill when the user asks to:

- test a Web flow end to end
- verify login, registration, order, payment-precheck, form submit, workflow submit
- automate clicks, input, navigation, browser assertions
- run or create Playwright E2E cases

Do not use this skill for pure API validation or pure CSS review unless they are part of a user flow.

## Inputs

Prefer one of these two input modes:

1. Direct instruction
- URL or environment
- account source
- target flow
- expected result

2. Template-driven instruction
- read one file under `TEST/templates/e2e/`
- execute exactly against that template

## Required execution flow

1. Read existing test assets under `TEST/` first.
2. If a matching template exists, use it instead of inventing steps.
3. Confirm whether the flow is safe to submit for real.
4. Keep generated code and test artifacts inside `TEST/`.
5. Prefer `Playwright + TypeScript`.
6. Save screenshots, traces, videos, and reports under `TEST/artifacts/`.
7. Report whether the browser flow passed, where it failed, and what evidence was captured.

## Standard implementation rules

- Put reusable specs under `TEST/e2e/`.
- Put flow fixtures under `TEST/data/`.
- Put helper code under `TEST/scripts/` only if the browser test would otherwise become brittle.
- Prefer stable locators: role, label, placeholder, visible text, data attributes.
- If the page is unstable, capture request and response evidence around the critical action.
- If the site redirects in a non-standard way, adapt the navigation strategy instead of forcing brittle waits.
- For authenticated flows, keep credentials in env vars when possible.
- If the test needs a real account but the user provided credentials in chat, use them only for the current task and do not persist them to repo files.

## Output contract

Always return:

- flow tested
- environment used
- result: pass or fail
- evidence paths under `TEST/artifacts/`
- if failed: the exact broken step and the strongest observed signal

## Template support

If the user gives a template path, read it and use these fields:

- `name`
- `base_url`
- `start_url`
- `auth`
- `preconditions`
- `steps`
- `assertions`
- `artifacts`
- `safety`

If a field is missing, make the minimum safe assumption and state it.
