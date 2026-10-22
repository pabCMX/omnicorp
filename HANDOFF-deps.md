# Dependency update handoff

Updated on 2026-10-22 after the npm worm and Node.js security news. Every version is at least 3 days old, so no package published during an active attack got in. Node is now 24.22.1.

## Major updates
- `typescript` 6 -> 7
- `@babel/core` 7 -> 8. This is used through `@rolldown/plugin-babel` for the React compiler.
- `@eslint/js` 9 -> 10
- `@types/node` 24 -> 26. Node 26 types can describe APIs that Node 24 does not have. Change this to `^24` if you want the types to match the Node version you run.
- `oxfmt` 0.43 -> 0.74. Expect format diffs.

I also regenerated `bun.lock` to pull fixed versions of packages that come in through other packages.

## Status
Typecheck, lint, and build all pass. Before the update, `node_modules` was missing, so I had no earlier results to compare. Open the app in the browser and click through it once, because the React compiler now runs on Babel 8.

One audit item is left: `braces` 3.0.3 (high, DoS), which comes from the `shadcn` CLI. No fixed version exists yet. It is a dev tool and does not ship in the app.
