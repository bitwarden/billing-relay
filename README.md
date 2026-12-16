# Billing Relay

A service for relaying billing events.

## Local tooling

The repository uses Node.js only for local developer tooling: [husky](https://typicode.github.io/husky/) runs [lint-staged](https://github.com/lint-staged/lint-staged) and [Prettier](https://prettier.io/) as a pre-commit hook. Dependencies are managed with [pnpm](https://pnpm.io/). The exact version is pinned in the `packageManager` field of `package.json` and installed through [Corepack](https://github.com/nodejs/corepack).

Requirements:

- Node.js 22.22.1 or later
- Corepack. It is bundled with Node.js 22 and 24. On Node.js 25 and later, install it with `npm install -g corepack`.

Setup:

```bash
corepack enable
pnpm install --frozen-lockfile
```

`pnpm install` also installs the git hooks.
