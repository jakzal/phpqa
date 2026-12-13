# Migrate jakzal/phpqa from pecl to PIE

Makes PIE (https://github.com/php/pie) the single installer for third-party PHP extensions in the phpqa image, replacing pecl consistently for all PHP versions this repo supports. PIE requires PHP >= 8.1, so it covers 8.3-8.5 today; this unblocks PR #499 (PHP 8.6), whose 8.6 jobs fail because pecl was removed from the php:8.6 base images.

## Context

### Background

- Official `php:8.6` images no longer ship `pecl`/PEAR — docker-library/php#1654, "adopt PIE, deprecate PECL" RFC. Intentional; 8.2–8.5 still ship pecl, but PECL is deprecated everywhere (hence "replace the old way" on all versions, not just 8.6).
- PR #499 (branch `php8.6`) adds PHP 8.6 to the matrix; its two 8.6 Build jobs fail: `pecl install pcov` → exit 127 (pecl not found).
- PIE (https://github.com/php/pie, docs https://php.github.io/pie/) requires PHP ≥ 8.1 → runs on 8.3, 8.4, 8.5, 8.6.
- pcov: stable v1.0.12 (2024) installs fine via PIE on 8.3–8.5, but does NOT compile on PHP 8.6; the fix (krakjoe/pcov#134) is only on `develop` (head `3795c08561d69ca7f55f693492de59a65a6a182d`, merged 2026-11-24), untagged; Packagist `pecl/pcov` is `dev-develop` only.
- Scope of THIS plan: master, PHP 8.3–8.5 (6 Build jobs), mergeable independently of #499. The 8.6-specific pcov resolution happens in PR #499 after it rebases onto this work.

### Conventions & invariants

- Branch `pie-migration` off **master**. This PR must not touch the `php:` matrix or add 8.6.
- Pin external tool versions (repo convention, cf. `TOOLBOX_VERSION`): `ARG PIE_VERSION` pinned to an exact php/pie release; fetch `pie.phar` from that release in a downloader stage; verify the release checksum if one is published. Extension install commands stay version-unpinned: stable extensions float on the latest compatible stable (owner decision 2026-12-13), consistent with how OS packages and the ast source float. Pins are reserved for the PIE PHAR itself (ARG PIE_VERSION + asset sha256), dev-branch installs (commit-locked, e.g. the 8.6 pcov develop pin), or temporary rollback of a known-bad release.
- Must hold for debian + alpine × amd64 + arm64 (6 Build jobs on master); keep buildkit cache mounts and the `--platform=${BUILDPLATFORM}` downloader pattern.
- Build-time network (Packagist/GitHub) goes through the buildx secret pattern already used for `composer.auth`/`phive.auth` (see build.yml).
- Never reintroduce pecl/pear. `php --re pcov` in the `all-extensions` stage must keep passing.
- Done = all 6 Build jobs + Verify green; `php /tools/toolbox test` passes inside the image.
- Lode must be updated on the PR branch (`docker/summary.md`, `practices.md`); keep this board moving via warsztat-cli only (never hand-edit the markdown).
- Decisions (2026-12-13, owner): PIE replaces pecl on ALL supported versions via a separate PR; php:8.6 ZTS default accepted (no NTS pin — relevant to #499, recorded here for reference).

### Follow-up: PR #499 after this merges

Rebase `php8.6` onto master-with-PIE. Remaining 8.6-specific work:

1. pcov on 8.6 — prefer a PIE dev-version pin (`pecl/pcov:dev-develop` locked to commit `3795c08…`) if PIE pins dev versions reproducibly; otherwise an 8.6-only pinned-source build fallback (krakjoe/pcov develop), revisited when upstream tags 1.0.13.
2. mbstring builder stage (8.6 no longer ships it): `libonig-dev` / `oniguruma-dev` in lib deps, stage guarded with `php -r 'exit(extension_loaded("mbstring") ? 0 : 1);' || docker-php-ext-install mbstring` (8.3–8.5 skip — mbstring is compiled in upstream there), plus the two `COPY --link --from` lines and `php --re mbstring`.
3. ~~Fix lode drift (`lode/summary.md` mentions the non-existent `Dockerfile-light`).~~ Fixed in PR #501.

May warrant its own plan board once this one is Done.

### Follow-up: xdebug cookbook pecl → PIE

- `docs/cookbook/xdebug.md` teaches users `pecl install xdebug` (3 recipes). Deprecated everywhere, broken for 8.6-based images. xdebug is PIE-supported (`xdebug/xdebug`). Open decision: snippets fetch pie.phar themselves vs ship pie.phar in the final image (e.g. /tools/pie). Not a #501 merge blocker.

## Backlog

## In Progress

## In Review

## Done

### T-001 Create the pie-migration branch

Branch off **master**. Scope check: no matrix changes, no 8.6.

#### History

- 2026-12-13T13:42 registered
- 2026-12-13T13:56 → Done (agent) — branched pie-migration off master; scope check passed (no matrix changes, no 8.6)

### T-002 Add pinned PIE downloader stage

Add `ARG PIE_VERSION="<latest release from https://github.com/php/pie/releases>"` next to `TOOLBOX_VERSION`. Create a `pie-downloader` stage mirroring `toolbox-downloader` (alpine, `--platform=${BUILDPLATFORM}`) fetching `pie.phar` from that exact release; verify checksum if published. Make the PHAR available in `builder-base`.

Acceptance: builder stage runs `pie --version`, both flavours.

#### History

- 2026-12-13T13:42 registered
- 2026-12-13T13:56 → In Progress (agent) — PIE 1.6.4; ARG PIE_VERSION + asset sha256 (digest independently verified against the release)
- 2026-12-13T13:57 → In Review (agent) — code done; no docker in dev env — acceptance (pie --version, both flavours) pending CI
- 2026-12-13T15:19 → Done (agent) — 6/6 Build jobs green on 821ecb0 (pie --version in builder-base, both flavours); Verify skipped pre-merge by design

### T-003 Replace pecl with PIE for pcov

Replace `RUN pecl install pcov && docker-php-ext-enable pcov` with a pinned PIE install (e.g. `pie install pecl/pcov:1.0.12`; confirm exact syntax against `pie install --help` and the PIE docs, including how enabling is handled). Applies to ALL PHP versions in the Dockerfile.

Acceptance: `php --re pcov` passes and all 6 Build jobs are green.

#### History

- 2026-12-13T13:42 registered
- 2026-12-13T13:56 → In Progress (agent) — owner decision: stable extensions float on latest compatible stable; no PCOV_VERSION pin
- 2026-12-13T13:57 → In Review (agent) — code done, pcov floats latest compatible stable; acceptance (php --re pcov + 6 Build jobs) pending CI
- 2026-12-13T15:19 → Done (agent) — 6/6 Build jobs green on 821ecb0; php --re pcov gate passed in every build; Verify runs post-merge

### T-004 Update lode, verify, open PR

`lode/docker/summary.md`: PIE stage + `PIE_VERSION` arg + pinned pcov install. `lode/practices.md`: third-party extension installs go through PIE; no pecl anywhere; PIE requires PHP ≥ 8.1 (note for future version support decisions).

Verify: full CI green (6 Build jobs + Verify); optional local `docker run --rm <tag> php /tools/toolbox test`.

Open PR referencing docker-library/php#1654 and the PIE docs, and noting that PR #499 follows with the 8.6-specific resolution.

#### History

- 2026-12-13T13:42 registered
- 2026-12-13T14:34 → In Review (agent) — PR open + lode updated; awaiting CI on 248845f — 6 Build jobs in progress (Verify only runs post-merge)
- 2026-12-13T15:19 → Done (agent) — PR #501 open; lode updated + audited (drift fixed); 6/6 Build jobs green on 821ecb0; Verify post-merge

#### Notes

- PR: #501 (opened by owner; head 248845f)

