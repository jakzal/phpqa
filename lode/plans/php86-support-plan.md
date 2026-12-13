# Add PHP 8.6 support to jakzal/phpqa

Adds PHP 8.6 to the build matrix on top of the PIE migration (plan: pie-migration-plan). Blocked by the pie-migration PR: start after it merges. The branch was reset, so re-implementing the matrix bump itself is part of this plan (T-006); PR #499 covers this work.

## Context

### Background

- PR #499 (branch `php8.6`) originally added PHP 8.6 to the build matrix; its two 8.6 Build jobs failed because `pecl` was removed from the `php:8.6` base images (docker-library/php#1654, "adopt PIE, deprecate PECL" RFC — intentional and permanent; 8.2–8.5 keep pecl).
- The branch has been reset to latest master; this plan re-implements the 8.6 work on top of the PIE migration.
- Precondition: the `pie-migration` plan (branch `pie-migration`) must land first — it replaces `pecl install pcov` with `pie install pecl/pcov:1.0.12` on master (PHP 8.3–8.5).
- php:8.6 differences vs older versions: no pecl, no compiled-in mbstring (it was upstream a PECL prerequisite), ZTS default build.
- pcov on 8.6: stable v1.0.12 does not compile; the fix (krakjoe/pcov#134) is only on `develop` (head `3795c08561d69ca7f55f693492de59a65a6a182d`, merged 2026-11-24, untagged); Packagist `pecl/pcov` is `dev-develop` only.

### Conventions & invariants

- Branch: `php8.6`, rebased onto master after the pie-migration PR merges. Existing PR: #499 (force-pushed to contain only this plan; the discarded commits were 9faba3b "Add PHP 8.6 to the build matrix" and b8e0894 "Update lode to reflect PHP 8.6 support" — their diffs are re-implemented by T-006/T-009).
- Must hold for debian + alpine × amd64 + arm64 (8 Build jobs after T-006); keep buildkit cache mounts and the `--platform=${BUILDPLATFORM}` downloader pattern; build-time network via the buildx secret pattern (`composer.auth`/`phive.auth`, see build.yml).
- Tools incompatible with 8.6 are excluded in toolbox via `exclude-php:8.6` (phpunit, phpcpd, phpcpd-next, phpcov, roave-backward-compatibility-check already are) — never worked around in this repo's Dockerfile.
- `php --re <ext>` validation in the `all-extensions` stage must pass for every extension, on every matrix version.
- Done = all 8 Build jobs + Verify green; `php /tools/toolbox test` passes inside the image.
- Lode must be updated on this branch (`summary.md`, `docker/summary.md`, `ci-cd/summary.md`, `practices.md`); keep this board moving via warsztat-cli only (never hand-edit the markdown).
- Decision (2026-12-13, owner): php:8.6 ZTS default accepted — do not pin NTS.

### PR #499 review mapping

From the PR #499 review (2026-12-13) and where each item is handled:

- 🔴 `pecl` missing on 8.6 (`pecl install pcov` exit 127) → root fix via the pie-migration plan; the 8.6 remainder is T-007 here.
- 🔴 mbstring no longer compiled into `php:8.6` (was upstream a PECL prerequisite) → T-008.
- 🟡 php:8.6 defaults to ZTS (NTS only via `-nts` tags) → decided: accepted, no NTS pin (see Conventions).
- 📝 toolbox already excludes phpunit, phpcpd, phpcpd-next, phpcov, roave-backward-compatibility-check on 8.6 via `exclude-php:8.6` — no action.
- 📝 lode drift: `lode/summary.md` mentions the non-existent `Dockerfile-light` → T-009.
- ✅ matrix/tag/README work of the original PR matched precedent exactly → re-applied by T-006.

## Backlog

## In Progress

## In Review

## Done

### T-005 Rebase onto master after the PIE migration merges

Rebase `php8.6` onto master once the pie-migration PR merges. Master then contains the PIE downloader stage and floating `pie install pecl/pcov` installs with no pecl tool usage anywhere.

Verify before moving on: `grep -ri pecl Dockerfile` matches only the `pecl/pcov` Packagist vendor name; `pie --version` runs in the builder stage.

#### History

- 2026-12-13T13:48 registered
- 2026-12-13T15:30 → Done (agent) — rebased onto 1651448 (PIE master); grep -ri pecl matches only the pecl/pcov Packagist vendor (no pecl tool usage); pie --version wired in builder-base

### T-006 Add PHP 8.6 to the build matrix and tags

Re-apply the matrix bump (previously reviewed as complete in PR #499, commit 9faba3b):

- `.github/workflows/build.yml`: build and verify job matrices `php: ['8.3', '8.4', '8.5', '8.6']`; `LATEST_PHP_VERSION="8.6"`.
- `Dockerfile`: `ARG PHP_VERSION=8.6`.
- `Makefile`: `PHP_VERSIONS := 8.3 8.4 8.5 8.6`.
- `README.md`: `php8.6` / `php8.6-alpine` tag lines in the Debian and Alpine tables; re-point the "Updated daily / on patch version change / never updated" examples to `php8.6`.

Acceptance: CI matrix renders 8 Build jobs; `make build` defaults to 8.6.

#### History

- 2026-12-13T13:48 registered
- 2026-12-13T20:12 → In Progress (agent) — owner approved plan: Dockerfile-only pcov pin, git switch php8.6
- 2026-12-13T20:12 → In Review (agent) — committed 7822fa8; acceptance (8 Build jobs) pending final push
- 2026-12-13T21:07 → Done (agent) — 8/8 Build jobs green (incl. debian+alpine 8.6) on c9ce85c, run 49158854676; Verify skipped pre-merge by design

### T-007 Resolve pcov on php:8.6 (dev-stability)

On php:8.6, stable pcov 1.0.12 cannot compile. Prefer a PIE dev-version pin (`pecl/pcov:dev-develop` locked to krakjoe/pcov commit `3795c08561d69ca7f55f693492de59a65a6a182d`, which contains the 8.6 build fix krakjoe/pcov#134) if PIE pins dev versions reproducibly (check `pie install --help` + https://php.github.io/pie/). Otherwise: an 8.6-only pinned-source fallback — downloader stage cloning krakjoe/pcov at that commit, phpize build mirroring `ast-builder` — while 8.3–8.5 keep the PIE stable install. Revisit when upstream tags 1.0.13.

Acceptance: `php --re pcov` passes on all matrix versions.

#### History

- 2026-12-13T13:48 registered
- 2026-12-13T20:12 → In Progress (agent) — PIE docs confirm dev-<branch>#<sha> pinning; pcov develop php constraint is >=7.1.0 (no --force needed)
- 2026-12-13T20:12 → In Review (agent) — committed; dev-develop pinned to 3795c08 in pcov-builder (Dockerfile-only); acceptance (php --re pcov on all matrix versions) pending CI
- 2026-12-13T21:07 → Done (agent) — php --re pcov passed in all 8 builds on c9ce85c (run 49158854676); dev-develop#3795c08 pin works on php:8.6 both flavours; revert pin when pcov 1.0.13 tags

### T-008 Add the mbstring builder stage

`php:8.6` no longer compiles mbstring in (it was upstream a PECL prerequisite). Add `libonig-dev` to `DEBIAN_LIB_DEPS` and `oniguruma-dev` to `ALPINE_LIB_DEPS`. New builder stage guarded with `php -r 'exit(extension_loaded("mbstring") ? 0 : 1);' || docker-php-ext-install mbstring` so 8.3–8.5 (mbstring compiled in upstream) skip it — avoids double-loading the module. Add the two `COPY --link --from` lines in `all-extensions` and `RUN php --re mbstring`.

Acceptance: `php -m | grep mbstring` inside images of all matrix versions; CI green.

#### History

- 2026-12-13T13:48 registered
- 2026-12-13T20:12 → In Progress (agent)
- 2026-12-13T20:12 → In Review (agent) — committed; guarded mbstring-builder + oniguruma deps; acceptance (php -m | grep mbstring on all matrix versions) pending CI
- 2026-12-13T21:07 → Done (agent) — php --re mbstring passed in all 8 builds on c9ce85c (run 49158854676); guarded stage built mbstring on 8.6, skipped on 8.3-8.5

### T-009 Update lode, verify, push

Lode on this branch: `summary.md` (PHP 8.3/8.4/8.5/8.6, 8-way matrix, drop the stale `Dockerfile-light` mention), `docker/summary.md` (`PHP_VERSION` default 8.6, the 8.6 pcov resolution, mbstring stage + oniguruma deps, ZTS-default note), `ci-cd/summary.md` (matrix, newest-version tag examples), `practices.md` (guard shared-extension rebuilds with `extension_loaded`; check base-image feature drift per new PHP version — pecl, mbstring, ZTS are this cycle's examples).

Verify: full CI green (8 Build jobs + Verify); optional local `docker run --rm <tag> php /tools/toolbox test`. Push to PR #499.

#### History

- 2026-12-13T13:48 registered
- 2026-12-13T20:12 → In Progress (agent)
- 2026-12-13T21:07 → Done (agent) — lode updated on branch (summary/docker/ci-cd/practices); pushed to PR #499 as c9ce85c after rebase onto master (7d2dabc + v1.127.0); 8/8 Build jobs green, run 49158854676; Verify post-merge

#### Notes

- Pushed 7822fa8 / 3b17e8e / 18f8688 / cf164f3 to PR #499 (php8.6 -> master)
- cf164f3 got no check-suite (GitHub hiccup); rebased onto origin/master (7d2dabc + v1.127.0 release, conflict in README resolved keeping 1.127.0 numbering) and force-pushed as c9ce85c — run created 20:19Z, 8 Build jobs in progress

