## Problem

`npm audit` on the baseline reports one advisory in a development dependency:

```
cross-spawn  7.0.0 - 7.0.6   Severity: critical
Command injection on Windows when spawning batch files (GHSA-ghv9-86vm-4v8m)
fix available via `npm audit fix`
```

`cross-spawn` comes in through ESLint. It is used only on a developer machine or in CI; nothing from `node_modules` is shipped with the static page.

## Triage

- Not part of the duration-feedback change. Kept out of that pull request so its diff stays small.
- To do in its own branch: `npm audit fix`, then `npm test` and `npm run lint`, and review the `package-lock.json` diff.

## Acceptance criteria

- [ ] `npm audit` reports 0 vulnerabilities.
- [ ] Only `package-lock.json` changes.
- [ ] `npm test` and `npm run lint` pass.
