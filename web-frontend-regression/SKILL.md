---
name: web-frontend-regression
description: |
  Review and test Web frontend behavior including JavaScript console errors, page errors, UI interactions, responsive layout, visible content, style regressions, and screenshot comparisons. Use this skill when the user asks to inspect page JS behavior, CSS/layout issues, broken interactions, viewport-specific problems, or frontend regression templates under TEST/templates/frontend.
---

# Web Frontend Regression

Use this skill for browser-facing frontend quality checks.

## Trigger

Use this skill when the user asks to:

- check JS errors on a page
- inspect CSS/layout issues
- verify modal, tab, dropdown, filter, search, pagination, responsive behavior
- compare screenshots or visually inspect regressions
- test a page component without needing a full business transaction

Do not use this skill as the primary skill for deep API verification.

## Inputs

Prefer:

1. A page URL plus what to inspect
2. A template under `TEST/templates/frontend/`

## Required execution flow

1. Open the target page in Playwright.
2. Capture console errors, page errors, and failed network requests relevant to frontend rendering.
3. Verify the key UI modules requested by the user.
4. Check at least desktop and mobile viewports unless the user narrowed the scope.
5. Save screenshots under `TEST/artifacts/`.
6. If a visual defect exists, describe it in concrete UI terms instead of vague wording.

## Standard implementation rules

- Put reusable page checks under `TEST/frontend/`.
- Prefer focused checks over giant catch-all tests.
- Use screenshot assertions only for stable areas; otherwise capture evidence screenshots without brittle pixel assertions.
- Always distinguish between:
  - rendering issue
  - interaction issue
  - JS runtime error
  - network/resource issue
- If a console error is third-party noise, say that explicitly and separate it from first-party breakage.

## Output contract

Always return:

- page checked
- viewports checked
- console/page error summary
- interaction summary
- screenshot/report paths
- clear defect list or explicit statement that no defect was observed

## Template support

If the user gives a template path, read these fields:

- `name`
- `base_url`
- `page_url`
- `viewports`
- `checks`
- `interactions`
- `console_policy`
- `artifacts`

Use the template as the source of truth.
