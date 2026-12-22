# Package Update Notes

Last updated: 2026-12-22

Read by every dependency update of this repository. The scheduled run updates only this repository's
own workspaces (the root and `packages/*`); the `nzyme` submodule keeps its own notebook in
`nzyme/docs/package_update.md`, and a constraint there binds this repository's run too.

## General Rules

Persistent constraints that hold whatever the version: couplings ("update only together with Y",
"must match the version X bundles"), the reason behind each root `overrides` entry, and the
project's own procedures — how to collapse duplicate dependency trees, which bumps need a rebuild or
a restart. A version pinned outside the package manager and how to bump it goes in `UPDATES.md`,
not here. One `###` per package. Remove an entry only when its constraint is gone.

### @types/node — the version nzyme locks

nzyme's packages declare `@types/node` as a range, and its root and `bun.lock` hold the version it is
verified with. A different version here installs a second copy of Node's global declarations next to it,
in programs that read nzyme's emitted `.d.ts`. Move `@types/node` in `packages/*` and the root only to
the version in `nzyme/bun.lock`, after nzyme moves, and check that `bun.lock` keeps one copy.

### @types/bun / `packageManager` — one version, three places

The root `overrides` entry for `@types/bun`, the root `devDependencies` pin and `packageManager` (which CI
reads through `bun-version-file`) move together, to the version nzyme's root `package.json` declares, in
the same commit as the nzyme pin: nzyme 0.26 does not compile against `bun-types` 1.4.5 (TS2345 on
`Response` in `packages/fetch-utils`). `bun-types` needs no patch since 1.5.0.

### rollup — the root override is nzyme's wall

The root `overrides` entry pins `rollup` to the last version nzyme's `packages/pulumi` compiles with.
Move it only when nzyme lifts its `rollup 4.62.3 through …` Known Issue.

### nx — through `nx migrate`

Follow `nzyme/docs/package_update.md` → "nx — through `nx migrate`, and keep `nx.json`'s comments",
with two differences seen at 24.1.1:

- **`nx migrate --run-migrations` starts a stepped run** (`.nx/migrate-runs/<id>/`, gitignored): each
  call prints the next command; run them until `complete`. Its last step waits for a validation
  handoff — run the full `verify`, write
  `{ "status": "success", "summary": "…" }` to the `handoffs/step-<n>.json` it names, and call the
  run's `next` command once more.
- **`nx migrate` commits on its own** (`chore: [nx migration] checkpoint before running migrations`,
  with `package.json` and `bun.lock`). Reword that commit to the Conventional Commits title before
  pushing.

The root keeps `nx` as a `^` range; `nx migrate` writes an exact version.

### Moving a locked version inside a published range

`packages/flaneur` is published, so its external dependencies are ranges and a run does not raise
their lower bounds. To move the lockfile only: pin the exact version in each workspace that declares
it, `bun install`, restore the manifests, `bun install` again, and compare the lockfile's keys before
and after for a nested second copy.

### playwright — together with nzyme's `@playwright/test`

nzyme's `packages/trace` declares `@playwright/test`, which depends on `playwright` at its own exact
version. Moving `playwright` alone leaves a nested second copy under `@playwright/test`. Move the
locked `@playwright/test` to the same version in the same batch, with the procedure above, pinning it
temporarily in `nzyme/packages/trace/package.json` and restoring that manifest. Before the tests, run
`bun x playwright install chromium` from `packages/flaneur`, so the Chromium of the new version is
there.

### connectOwnChrome.extension.test.ts — one test fails on the owner's Mac when its screen is locked

Seen 2026-12-22 on a run started with the screen locked: `stock Playwright drives agent tabs` times out in
`fill`, because the agent tab gets no `requestAnimationFrame` callbacks (0 in 2 s, also after
`bringToFront()`). An unchanged `main` failed the same way, so no update caused it. The lock as the cause is
an inference: the test was not run on that machine unlocked. CI runs the test on Linux and Windows; on this
failure alone, check `main` the same way, then let CI decide.

## Known Issues

Version-specific failures from past attempts. Never retry a listed version; delete the entry when a
newer version fixes it. One `###` per package and attempted version.
