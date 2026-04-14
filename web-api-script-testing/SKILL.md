---
name: web-api-script-testing
description: |
  Test Web-facing APIs and Web-related scripts such as request validation, auth checks, response assertions, background helper scripts, import/export flows, and command-driven verification. Use this skill when the user asks for HTTP/API testing, request-response checks, token/session validation, script execution, CLI verification, or template-based API/script work under TEST/templates/api and TEST/templates/scripts.
---

# Web API And Script Testing

Use this skill for non-visual validation around a Web system.

## Trigger

Use this skill when the user asks to:

- test an API endpoint
- verify status code, body, schema, auth, permissions
- run or validate a Web-related script
- test import, export, sync, batch job, helper command, scheduled script
- check request and response correctness outside the browser UI

## Inputs

Prefer:

1. Direct endpoint or script request
2. Template under `TEST/templates/api/` or `TEST/templates/scripts/`

## Required execution flow

1. Identify whether the task is API-first or script-first.
2. Reuse any template before inventing a request shape.
3. For APIs, capture method, URL, headers, payload, status, and body evidence.
4. For scripts, capture command, inputs, logs, exit code, and generated outputs.
5. Keep any generated helper files inside `TEST/`.
6. If the task can mutate real data, state that clearly before running.

## Standard implementation rules

- Put API specs under `TEST/api/`.
- Put script runners and diagnostics under `TEST/scripts/`.
- Prefer `Playwright request` or `Axios` for APIs.
- Prefer structured assertions over string-only matching when the shape is known.
- For scripts, report both stdout/stderr summary and exit status.
- If DB or downstream verification is not available, state that gap.

## Output contract

Always return:

- target tested
- request or command used
- result: pass or fail
- strongest evidence
- artifact paths if created
- mutation risk if applicable

## Template support

If the user gives a template path, read these fields:

- `name`
- `base_url`
- `request` or `command`
- `auth`
- `input`
- `assertions`
- `artifacts`
- `safety`

Follow the template literally unless the user overrides it.
