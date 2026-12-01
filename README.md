# Smart Campus Room Availability Checker — Practice #13: team workflow

AI-Driven Software Engineering, Practice #13: Git, issue tracking and code review.

A small static page that tells a student whether study room A204 is free for a start time and a
duration. All data is fictional. A check never creates, changes or deletes a booking.

This repository starts from the final code-based project of Practice #12
([merelymerey/smart-campus-p12](https://github.com/merelymerey/smart-campus-p12), tag `final-p12`,
folder `code-based/` plus `contract/`).

## Setup

Requires Node.js 22 or newer and npm.

```sh
git clone https://github.com/merelymerey/smart-campus-p13.git
cd smart-campus-p13
npm ci            # installs Vitest and ESLint (development only)
```

## Test

```sh
npm test          # Vitest: frozen rule tests (booking.test.js) + contract tests (contract.test.js)
npm run lint      # ESLint
```

The same two commands run in GitHub Actions (`.github/workflows/ci.yml`, job `test`) on every
pull request and on `main`.

## Run

```sh
npm run serve     # http://127.0.0.1:8770/  (dependency-free static preview server)
```

## Files

| File | Role |
|---|---|
| `validation.js` | frozen rule engine `validateAvailability`, unchanged since Practice #06 |
| `contract.js` | input validation, then the decision delegated to the rule engine; returns `{ available, reasonCode, message }` |
| `data.js` | fixed fictional data: room `A204`, one booking 10:00–11:00 |
| `app.js`, `format.js`, `index.html`, `style.css` | display only |
| `serve.js` | local preview server (127.0.0.1 only) |
| `contract/` | acceptance criteria AC1–AC6, rules and the common test inputs |
| `AGENTS.md` | rules for AI agents and the team workflow |

## Team workflow

1. Create an issue with current behaviour, expected behaviour and acceptance criteria.
2. Create a branch for the issue. Nobody pushes to `main`.
3. Open a pull request that links the issue and shows the test evidence.
4. A teammate who did not write the change reviews it.
5. Merge only when the review is approved and the `test` check is green.

## Secrets and generated files

There are no secrets in this project. `.gitignore` excludes `node_modules/`, tool caches, logs,
`.env*` and key files.
