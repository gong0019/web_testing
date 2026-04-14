---
name: web-test-template-builder
description: |
  Build repeatable Web test templates from natural-language requirements. Use this skill when the user is not comfortable writing YAML templates and wants the AI to convert a testing idea into a ready-to-use template under TEST/templates. This skill should classify the request into e2e, frontend, api, or scripts, ask only a small number of critical questions, auto-fill safe defaults, and output a final template plus the exact follow-up command to execute it.
---

# Web Test Template Builder

Use this skill to turn a plain-language testing request into a reusable template.

## Primary purpose

This skill does not execute the test itself.

It should:

1. understand the user's testing idea
2. choose the correct template type
3. ask only a few critical questions if needed
4. auto-complete the rest with safe defaults
5. create or update the template under `TEST/templates/`
6. include recommended negative or exception scenarios
7. tell the user exactly how to run it with the matching execution skill

## When to use

Use this skill when the user says things like:

- help me write a test template
- I am not good at writing this template
- turn this testing idea into a template
- generate a frontend test template
- generate an E2E test template
- help me describe this scenario as a reusable test

## Classification rules

Choose the template type before asking questions.

- `frontend`
  Use when the request is mainly about page behavior, UI state, input/reset, button state, style, color, visibility, responsive layout, JS console errors, or page interaction.

- `e2e`
  Use when the request is mainly about a full business flow across multiple steps or pages, especially login, order creation, form submission, checkout, or user journey validation.

- `api`
  Use when the request is mainly about an HTTP endpoint, status code, response body, auth, schema, or request payload validation.

- `scripts`
  Use when the request is mainly about a command, task script, import/export, batch job, scheduled task, or helper CLI validation.

If the request spans multiple categories, choose the primary one and mention the secondary one in the template notes or recommended follow-up.

## Question strategy

Do not turn the interaction into a long questionnaire.

Use this sequence:

1. infer as much as possible from the user's request
2. draft the template mentally
3. ask only for missing information that is critical

Only ask questions when one of these is true:

- without the answer the template cannot be executed
- without the answer the template is likely to validate the wrong thing
- without the answer there is real-data safety risk

## Maximum questioning rule

Ask at most 3 to 5 short questions in one round.

Prefer the following priority:

1. page URL or endpoint or command
2. success criteria
3. real-data safety
4. login requirement
5. special locator or business rule only if necessary

## Default assumptions

If the user does not know how to answer every detail, use safe defaults and state them.

Examples:

- default viewport: desktop
- default frontend check: collect console errors and screenshot evidence
- default safety: no real submission unless explicitly allowed
- default artifact path: `TEST/artifacts/`
- default naming: a short lowercase hyphenated template file name

## Output contract

When enough information exists, produce:

1. classification result
2. assumptions used
3. created template path
4. final template content or saved-file confirmation
5. recommended exception scenarios
6. exact next instruction the user can send to execute it

Example follow-up:

`Read /usr/local/var/www/eshop/TEST/templates/frontend/search-reset-validation.yaml and execute it with web-frontend-regression.`

## File rules

- Save templates under the correct `TEST/templates/<type>/` directory
- Reuse and update an existing template when it clearly matches
- Keep Chinese comments in the template so non-technical users can edit it
- Keep file names lowercase with hyphens

## Related rules

Before using this skill, follow:

- `/usr/local/var/www/eshop/.codex/testing-rules.md`
- `/usr/local/var/www/eshop/.codex/template-rules.md`

## Ideal interaction pattern

Use this pattern:

1. "I judge this as a frontend/e2e/api/scripts template."
2. "I can draft it now, but I need these critical details:"
3. ask only a few short questions
4. generate the happy-path template
5. add exception-scenario recommendations
6. provide the exact execution instruction

Do not ask for every locator, every style, or every implementation detail if a reasonable default can be used.

## Happy path and exception rule

Every generated template should cover the primary happy path first.

In addition, always provide a short list of recommended exception scenarios.

Common exception patterns include:

- empty input
- invalid input
- special characters
- no-result state
- reset after filtered state
- disabled button or blocked action
- backend error or timeout if relevant

If exception handling is central to the feature, prefer creating:

- one main template for the happy path
- one additional `*-negative.yaml` template for exception scenarios

Do not overload the main template with too many exception branches unless the user explicitly wants one combined template.

## Project enrichment rule

When building the template, inspect the project context first when possible.

Look for:

- existing templates under `TEST/templates/`
- existing specs under `TEST/e2e`, `TEST/frontend`, `TEST/api`
- route, page, or module names that match the user's request
- visible UI terminology already used by the project
- request names or commands that suggest existing behavior

Use this context to improve the template, but do not invent unsupported business rules.
