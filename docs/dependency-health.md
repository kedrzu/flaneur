# Dependency Health

Last full review: 2026-12-07

Dependencies of this repository's own workspaces (the root and `packages/*`) that were deprecated,
renamed or abandoned, found by the registry `deprecated` check or the monthly full review. nzyme's
packages have their own log in `nzyme/docs/dependency-health.md`. The update run never migrates one;
it raises each finding until the owner decides. One `###` per package with the fields below. A
decided finding is raised again only when its situation changes; a `pending` one goes into every run
report.

2026-12-22: the registry `deprecated` check is clean again, as on 2026-12-15.

2026-12-07: no direct dependency carries a registry `deprecated` flag, and every one published in the
last three months except the finding below.

### @typescript/native-preview

- **Found**: 2026-12-07 — full review
- **Used in**: the root and every workspace (`tsgo`, the whole build)
- **Evidence**: no release since `7.0.0-dev.20260707.2`; its repository `microsoft/typescript-go` is
  archived. Full entry: `nzyme/docs/dependency-health.md` → `@typescript/native-preview`.
- **Successor**: `typescript` 7.1, once typescript-eslint and vue-tsc support it
- **Recommendation**: keep, as nzyme does; it is superseded on schedule, not abandoned under us
- **Decision**: keep (the owner's decision in nzyme; re-check conditions in
  `nzyme/docs/package_update.md` → `typescript 7.x`)
