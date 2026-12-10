# Upstreams

Every external library, runtime and platform cancel-parity depends on, what the code assumes
about each, and where to check whether that assumption still holds. The biweekly
**Cancel-Parity Upstream Check** routine (`upstream/auto-*` PRs) works from this file. Keep it
current by hand too: a new dependency is a new row.

cancel-parity has no network calls of its own: it drives the browser a team's own flow functions
drive, against that team's own staging app, and reports nothing anywhere. There is no API to
track, so the upstreams are the browser automation library, the runtime and the build tools.

**Last checked** is filled in by the routine, and only with a date it actually read the source.
`—` means never checked.

## Runtime and browser automation

| Upstream | What the code assumes | Code | Check at | Last checked |
|:---|:---|:---|:---|:---|
| **Playwright** (`@playwright/test`, peer `>=1.40`, dev `^1.65.2`) | `chromium.launch()` and `Browser`/`Page` types imported from `@playwright/test`; per-run init script (`addInitScript`) and an exposed binding that takes a nonce; screenshots taken with a 5s timeout and masked over `input`, `textarea` and `[contenteditable]`; the `toHaveCancelParity()` matcher added with `expect.extend()`. Chromium is the only browser installed in CI | `src/runner.ts`, `src/matchers.ts`, `src/index.ts`, `.github/workflows/ci.yml`, `.github/workflows/pages.yml` | github.com/microsoft/playwright/releases; playwright.dev/docs/release-notes | 2026-12-10 |
| **Node.js** (`engines` `>=22.18`; CI and the Pages build on 22) | `node:util` `parseEnv` (the `.env` reader), `node:test`, `import.meta.url` for the package version, type-stripped `.ts` scripts run directly (`node scripts/demo.ts`); a `.ts` config file needs Node 22.18+. Node 20 reached end of life 2026-04-30 (nodejs/Release `schedule.json`), so `engines` is `>=22.18` since 2026-12-08 (Mike), the floor development and `.ts` configs already need; 22 is maintenance LTS to 2027-04-30 | `src/env.ts`, `src/config.ts`, `src/parity.ts`, `scripts/demo.ts`, `package.json`, `.github/workflows/ci.yml` | nodejs.org/en/about/previous-releases; nodejs.org/api/util.html#utilparseenvcontent | 2026-12-10 |

## Build and lint

| Upstream | What the code assumes | Code | Check at | Last checked |
|:---|:---|:---|:---|:---|
| **TypeScript** (`~6.0`) | `tsc -p tsconfig.build.json` emits `dist/`; `tsc --noEmit` is part of `npm run lint`; `.ts` import specifiers (`./matchers.ts`) compile. TypeScript 7.0 is out (7.0.2 latest, 7.1 in rc), but `typescript-eslint` 8.75.0 still peers `typescript >=4.8.4 <6.1.0`, so the `~6.0` pin holds | `package.json`, `tsconfig.json`, `tsconfig.build.json` | github.com/microsoft/TypeScript/releases | 2026-12-10 |
| **ESLint, `@eslint/js`, `typescript-eslint`** (`^10.16.0`, `^10.0.1`, `^8`) | ESLint 10 needs Node 20.19+, 22.13+ or 24+ (development already needs 22.18+), finds `eslint.config.js` by walking up from each linted file, and adds `no-unassigned-vars`, `no-useless-assignment` and `preserve-caught-error` to `recommended`. `typescript-eslint` 8.74.0 peers `eslint ^8.57 || ^9 || ^10`. Flat config in `eslint.config.js` lints `src/`, `tests/`, `scripts/` and `site/` and ignores `dist/`; `npm run lint` is `eslint . && tsc --noEmit` | `eslint.config.js`, `package.json` | eslint.org/docs/latest/use/migrate-to-10.0.0; eslint.org/blog; github.com/typescript-eslint/typescript-eslint/releases | 2026-12-10 |
| **minimatch** (npm `overrides` `^11.0.1`) | Pinned through `overrides` so eslint's and typescript-estree's copies resolve to one patched version (Dependabot alert #1). The lockfile must resolve 11.0.12 or later: 11.0.10 is inside GHSA-2mvf-44v5-7m6v and GHSA-49wm-jrhm-7jr8 | `package.json`, `package-lock.json` | github.com/isaacs/minimatch/releases; github.com/isaacs/minimatch/security/advisories; the repo's Dependabot alerts | 2026-12-10 |

## Platform

| Upstream | What the code assumes | Code | Check at | Last checked |
|:---|:---|:---|:---|:---|
| **GitHub Actions** (`actions/checkout@v7`, `actions/setup-node@v7`, `actions/upload-pages-artifact@v5`, `actions/deploy-pages@v5`) | The latest majors (v7.0.1, v7.2.0, v5.0.0 and v5.0.1 on 2026-12-10); `checkout`, `setup-node` and `deploy-pages` run on node24. `upload-pages-artifact` v4+ leaves dotfiles out of the artifact, and `site/` has none. `setup-node` keeps `cache: npm` explicit. CI runs `npm ci`, `npx playwright install --with-deps chromium`, lint, test and build on `ubuntu-latest`; the Pages workflow runs `npm run demo`, stamps `__BUILD_SHA__` into `site/index.html` and deploys `site/` | `.github/workflows/ci.yml`, `.github/workflows/pages.yml` | github.com/actions/checkout/releases; github.com/actions/setup-node/releases; github.com/actions/deploy-pages/releases; github.com/actions/upload-pages-artifact/releases | 2026-12-10 |
| **GitHub Pages** | The demo is served from this repo's Pages site on the custom domain `cancel-parity-demo.ai-automation-tools.dev`, published from the `github-pages` environment by the workflow above | `.github/workflows/pages.yml`, `site/` | docs.github.com/en/pages | 2026-12-10 |
