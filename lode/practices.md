# Practices & Patterns

## Build
- Always build through `make build` / `make build-debian` / `make build-alpine` rather than raw `docker build`: the Makefile wires in `--secret=id=composer.auth` (local `composer config --global home`/auth.json) and `--build-arg PHP_VERSION=...`.
- `make devkit` downloads the latest `devkit.phar` from the toolbox GitHub release into `./devkit`; `make clean` removes it. `devkit` is git-ignored — never commit it.
- `make update-readme-tools` rewrites the tools table in `README.md`; run it after toolbox tool changes, and commit the README together with the code change.

## Release
- Version numbers live in the README tags table; `make release` (or `NEXT_RELEASE=x make release`) bumps it, commits, tags `vX.Y.Z`, pushes, and creates a GitHub release. `make auto-release` does the same but only if the last `Build` run on `master` succeeded.
- Ship a release only after a green build — the image publish and the tag share this invariant.

## CI
- Build matrix = flavour × PHP version, plus a `verify` job that re-tests pushed images on amd64 and arm64 (arm64 via QEMU).
- CI passes secrets (`composer.auth`, `phive.auth`) as buildx secrets — never bake tokens into image layers.
- GHA cache is scoped per workflow-flavour-php (`type=gha,scope=Build-8.5-debian`); keep new jobs consistent with this scheme.
- `.github/diagnose-prompt.md` is a prompt-contract for AI triage of failed builds: classify failures as `broken-install`, `signature-change`, `transient`, or `other`, quoting exact log lines. When editing build steps, keep its assumptions (matrix naming "Build (debian, <php>)") accurate.

## Docs
- User-facing docs go in `docs/cookbook/` as separate topic files, linked from `docs/cookbook/README.md`.

## Dockerfile
- Multi-stage: `php-base-*` (runtime deps) → `builder-base-*` (compile deps) → tool-builder stages → final stage. Flavour is switched by stage-name suffix (`-debian` / `-alpine`), not by duplicated files.
- Buildkit cache mounts (`type=cache` for apt/apk, keyed by `$TARGETARCH`) are used for all package managers — preserve them when touching install steps.
- `docker-php-source extract` in `builder-base` is required before building PHP extensions (e.g. php-ast downloaded from `nikic/php-ast`).
- Third-party extensions install via PIE (`pie install --no-cache <vendor>/<package>`); the PHAR itself is pinned (`PIE_VERSION` + `PIE_SHA256`, mirroring `TOOLBOX_VERSION`) and requires PHP ≥ 8.1. Extension versions float on the latest compatible stable — pin only dev-branch installs (commit-locked, e.g. `pecl/pcov:dev-develop#<sha>` for php:8.6 until pcov 1.0.13) or as temporary rollback of a known-bad release. Never reintroduce `pecl`/pear.
- Guard shared-extension builder stages with `php -r 'exit(extension_loaded("<ext>") ? 0 : 1);' || docker-php-ext-install <ext>` so versions where the base image already ships the extension skip the build (avoids double-loading) — the `mbstring-builder` pattern.
- Each new PHP minor: check base-image feature drift before assuming parity — pecl removal, mbstring de-compilation, and the ZTS default were php:8.6's examples. Feature gaps are handled in this Dockerfile; tool incompatibilities are not (they belong to toolbox via `exclude-php:X.Y`).
