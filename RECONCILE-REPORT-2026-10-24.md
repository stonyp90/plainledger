# PlainLedger reconcile report — 2026-10-24

Branch: `reconcile/2026-10-24` (worktree `.claude/worktrees/reconcile-20261024`)
Base: `origin/main` @ `dcd25339`
Result: 2 commits ahead of origin/main — `db4097b0` (cherry-picked NestJS 11) + `513444a2` (scoped npmrc gate fix).

## 1. Divergence confirmed

After `git fetch origin` (2026-10-24):

- `git rev-list --left-right --count origin/main...merge-all-prs` → `64  15` (64 ahead / 15 behind), exactly as briefed.
- Merge base: `df0e5a6c568e3cb81108eef2ca144ccbaf576188` (= PR #38), confirmed.
- `origin/main` contains PR #64 "consolidate every open PR" as merge commit `cd46ed5d`; origin/main has since advanced to `dcd25339`.
- The dirty main checkout was not touched (no commits, no resets, no checkouts). Untracked feature code, `sam2.1_t.pt`, `yolo11n-seg.pt`, `tfdestroy.plan` and the Tablix `plan.md` were left exactly as found; none appear in this worktree.

## 2. Unique-commit analysis (merge-all-prs commits NOT ancestors of origin/main)

15 commits are not ancestors of origin/main: 13 merges + 2 non-merges.

| Commit | Content | Disposition | Evidence |
| --- | --- | --- | --- |
| `42f408b1` | feat(api): NestJS 10→11 + ecosystem, code/test fixes | **Cherry-picked as `db4097b0`** | origin/main still on `@nestjs/core ^10.4.15` (verified `git show origin/main:apps/api/package.json`); nothing equivalent in origin/main |
| `d846813a` | build(deps): actions/checkout 4→6 | **Dropped — superseded** | origin/main workflows already use `actions/checkout@v6` everywhere (`git grep` on origin/main) |
| `bb394145` | merge of `d846813a` | **Dropped — superseded** | carries only d846813a (p2 not ancestor, but content identical to above) |
| `0912bd7b` | merge `fix/admin-integration-stubs` | **Dropped — already in origin/main** | p2 `156cafc5` is ancestor of origin/main; identical tree for the touched controller (net diff empty for that file) |
| `b361c315` | merge `fix/admin-health-stubs` | **Dropped — already in origin/main** | p2 `bb30e1ec` ancestor of origin/main; remaining net diff on health-check.service.ts is origin/main's newer slack-alert block that merge-all-prs lacks (i.e. branch is behind, not ahead) |
| `e0c7c1f7` | merge `fix/typeorm-permissions-sync-crash` | **Dropped — already in origin/main** | p2 `65aeda20` ancestor of origin/main; `admin-permission.entity.ts` net diff empty |
| `a83db8e1` | merge dependabot sagemaker 3.985.0 | **Dropped — already in origin/main** | p2 `3bdc0ef3` ancestor of origin/main |
| `3b49a20d` | merge dependabot bedrock-agent-runtime 3.985.0 | **Dropped — already in origin/main** | p2 `0a4a8cdc` ancestor |
| `3b126269` | merge dependabot posthog-js 1.343.1 | **Dropped — already in origin/main** | p2 `bc0dac79` ancestor; origin/main lock has posthog-js 1.343.1 |
| `6a5b3c6e` | merge dependabot lucide-react 0.563.0 | **Dropped — already in origin/main** | p2 `27d0f25f` ancestor |
| `1f1e6f81` | merge dependabot types/react 19.2.13 | **Dropped — already in origin/main** | p2 `e72ec4f8` ancestor |
| `8276e3ec` | merge dependabot aws-sdk client-s3 3.995.0 | **Dropped — already in origin/main** | p2 `3ce7127c` ancestor |
| `b99f5125` | merge dependabot testcontainers 11.12.0 | **Dropped — already in origin/main** | p2 `8c0ba506` ancestor |
| `c0bf5b37` | merge dependabot playwright/test 1.58.2 | **Dropped — already in origin/main** | p2 `222eb64f` ancestor |
| `5b86fe77` | merge dependabot configure-aws-credentials 6 | **Dropped — already in origin/main** | p2 `67486be2` ancestor |

Note: the brief expected `fix/admin-*-stubs`, `fix/typeorm-permissions-sync-crash` and newer dependabot bumps to be unique local work. Measured evidence contradicts this for the *commits*: every one of those branch tips is an ancestor of origin/main (verified with `git merge-base --is-ancestor`). The only genuinely unique content on merge-all-prs is the NestJS 11 upgrade and the (already-equivalent) actions/checkout bump.

## 3. Cherry-pick of `42f408b1` → `db4097b0`

Conflicts (3 files) and resolutions — conservative, origin/main behavior kept unless the commit clearly intended the change:

- `apps/api/package.json`: one hunk (`@nestjs/cli`, `@nestjs/testing` devDeps) → took incoming (11.x), per commit intent.
- `apps/api/package-lock.json`: 6 hunks.
  - h1 devDeps pins → incoming (NestJS 11).
  - h2 `@nestjs/cli` v10 nested subtree (comment-json, webpack, typescript 5.7.2, …) → incoming (deleted; cli 11 flattens it).
  - h3 `@nestjs/schematics` v10-era nested `@angular-devkit` subtree + `@nestjs/swagger` 8.1.1 entry → incoming (deleted); swagger 11.2.6 entry verified present once after resolution.
  - h4 `fast-uri` 3.1.8 (origin/main) vs 3.1.0 → **kept HEAD 3.1.8** (origin/main-reviewed, satisfies `^3.0.1`, unrelated to NestJS).
  - h5 `fast-xml-parser` 5.3.4 vs `fast-xml-builder` 1.1.4 → took incoming; auto-merged `@aws-sdk/xml-builder` exact pin is `5.4.1` and parser 5.4.1 (which requires builder `^1.0.0`) auto-merged, so this is the only consistent resolution; `^5.3.4` range requirer also accepts 5.4.1.
  - h6 `reflect-metadata` license + `repeat-string` removal → incoming (repeat-string's only requirer was the deleted cli-v10 `comment-json`; verified no orphan).
- `apps/web/package-lock.json`: 4 hunks, all posthog regeneration drift (@posthog/core, @posthog/types, posthog-js 1.360.2 vs origin/main's reviewed 1.343.1 set) → took origin/main's file wholesale (`--ours`), since the commit does not intend posthog changes and origin/main's 1.343.1 set is the reviewed state.

Source files (`main.ts`, two graphql spec files) auto-merged cleanly; three-way merge correctly kept origin/main's newer security-hardening block and `app.` CORS variant alongside the NestJS 11 `health/{*path}` syntax change.

Gate fix commit `513444a2`: `apps/api/.npmrc` with `legacy-peer-deps=true`.

- Why: plain `npm ci` (the documented CI install, `.github/workflows/ci.yml` "Install API dependencies") fails with ERESOLVE — `nest-keycloak-connect@1.10.1` peers `@nestjs/common >=6.0.0 <11.0.0`; the package is unmaintained (no release allowing NestJS 11). The same failure exists on the original merge-all-prs branch (its own lockfile pairs 11.1.17 with 1.10.1), so the upgrade never passed a strict `npm ci` as authored.
- Scoped to `apps/api/` only; no other install semantics changed. Runtime compatibility of nest-keycloak-connect under NestJS 11 is exercised by the jest suite (570/570, incl. gql-auth guard and Keycloak-adjacent specs).

## 4. Gate results (all run in the worktree, committed lockfile, no dependency upgrades)

| Gate | Result |
| --- | --- |
| `apps/api` `npm ci` (strict) | **FAIL (ERESOLVE)** → **PASS with scoped `.npmrc`** (exit 0) |
| `apps/api` `npm run build` (nest build) | PASS (exit 0) |
| `apps/api` `npm run typecheck` (`tsc --noEmit`) | PASS (exit 0) |
| `apps/api` `npm test` (jest, integration excluded, as CI) | **PASS — 22/22 suites, 570/570 tests** |
| `apps/api` eslint (no --fix; CI runs `npm run lint \|\| true`) | 0 errors, 105 warnings (exit 0) |
| `apps/web` `npm ci --include=optional` | PASS (exit 0) |
| `apps/web` `node design-system/build-tokens.mjs --check` | PASS |
| `apps/web` `npx tsc --noEmit` (CI-tolerated) | 4 pre-existing errors in `StrategicPlanning.tsx` (x2), `TaxCredits.tsx`, `test-utils.tsx` — none touched by this change (zero web src files in the cherry-pick diff); present on origin/main |
| `apps/web` `npm run test:run` (vitest) | **PASS — 17/17 files, 249/249 tests** |
| `apps/web` `npm run build` (vite build) | PASS (exit 0, PWA precache 59 entries) |
| `npm run check:class-sizes` | exit 0; flags 2 pre-existing web files >1000 lines (BoardMeeting.tsx 3164, AnomalyDashboard.tsx 1143) — CI echoes a warning and continues |

Not run (need Docker services / not part of push-time CI): Playwright E2E (`npm run test:e2e`), testcontainers/datalake integration jobs. GitHub Actions cannot run regardless — the stonyp90 account has a billing block that fails every Actions run pre-start; local gates above are the effective gate.

## 5. PR triage (owner review; nothing closed or commented)

Current versions measured on `reconcile/2026-10-24` (= origin/main + NestJS 11).

| PR | Change | Triage | Evidence |
| --- | --- | --- | --- |
| #65 | concurrently 9.2.1→10.0.5 | keep | root still on ^9.1.2 (lock 9.2.1) |
| #66 | ts-loader 9.5.4→9.6.2 | keep | api still on ^9.5.2 |
| #67 | powerbi-client 2.23.9→2.25.0 | keep | web still on ^2.23.1 |
| #68 | mongodb 6.21.0→7.6.0 | keep | api still on ^6.14.0 (major; owner weighs) |
| #69 | eslint 9.39.2→10.11.0 (web) | keep | web still on ^9.19.0 (major; owner weighs) |
| #70 | @aws-sdk/client-s3 3.995.0→3.1140.0 | keep | root still on ^3.995.0 |
| #71 | @typescript-eslint/parser 8.54.0→8.70.1 (web) | keep | web still on ^8.23.0 |
| #72 | @playwright/test 1.58.2→1.63.0 | keep | root still on ^1.58.2 |
| #73 | @typescript-eslint/parser 8.54.0→8.70.1 (api) | keep | api still on ^8.23.0 |
| #74 | @dnd-kit/sortable 8.0.0→10.0.0 | keep | web still on ^8.0.0 (major; owner weighs) |
| #75 | @nestjs/platform-express 10.4.22→12.1.0 | **close — superseded/outdated** | reconcile branch already on ^11.1.17 from the NestJS 11 upgrade; v12 targets NestJS 12 and the PR is based on the pre-upgrade state. Dependabot will open a fresh ^11 bump after merge |
| #76 | axios 1.13.4→1.20.0 (web) | keep | web still on ^1.7.9 (lock 1.13.4) |
| #77 | @types/node 22.19.7→26.6.2 (api) | keep | api still on ^22.13.0 (CI uses Node 20/22; owner weighs) |
| #78 | docker/build-push-action 6→7 | keep | workflows still on v6 |
| #79 | docker/setup-buildx-action 3→4 | keep | workflows still on v3 |
| #80 | actions/cache 5→6 | keep | workflows still on v5 |
| #82 | draft: SEO / AI discoverability | keep (owner draft) | draft by stonyp90; needs owner review, not dependabot |
| #83 | draft: production readiness 20261019 | keep (owner draft) | draft by stonyp90; needs owner review, not dependabot |

## 6. Blockers / decisions for the owner

1. **nest-keycloak-connect vs NestJS 11** (must decide before merging `reconcile/2026-10-24`): accept the scoped `legacy-peer-deps=true` (`513444a2`), or replace the unmaintained package (non-trivial auth refactor). The strict documented gate (`npm ci`) cannot pass otherwise.
2. **Post-merge PR noise**: after merging, dependabot will rebase ~14 bumps; #75 should be closed in favor of a fresh platform-express ^11 PR.
3. **merge-all-prs branch**: once this reconcile branch merges, `merge-all-prs` (64 ahead / 15 behind) contains zero unique wanted content beyond this branch and can be deleted. The dirty main checkout's untracked feature work (eligibility matcher, GrantQuiz, GrantsDashboard, BusinessProfile, model weights, tfdestroy.plan, Tablix plan.md) is intentionally uncommitted and was not assessed here.
4. Not pushed, no PRs opened/closed/commented, per constraints. Local gate evidence only; GitHub Actions remains billing-blocked.
