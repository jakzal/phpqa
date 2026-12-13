# Terminology

- **toolbox** — `jakzal/toolbox` repo; defines every QA tool (download URL, install command, tags like `exclude-php:8.5`) and ships a `devkit` PHAR. The image runs tools via `/tools/toolbox`.
- **PIE** — PHP Installer for Extensions ([php/pie](https://github.com/php/pie)), the official pecl replacement. Pinned PHAR (`PIE_VERSION` + `PIE_SHA256`) in the builder stage; installs third-party extensions from Packagist (`pie install --no-cache <vendor>/<package>`) and enables them via `docker-php-ext-enable` on Docker PHP images. Requires PHP ≥ 8.1.
- **devkit** — PHAR downloaded from the toolbox release into `./devkit` (git-ignored); used by `make update-readme-tools` and release bookkeeping.
- **flavour** — OS base of the image: `debian` or `alpine`; selected by the `FLAVOUR` build arg and unified at the `php-base-${FLAVOUR}` / `builder-base-${FLAVOUR}` stage names.
- **rolling tags** — mutable Docker tags updated on every successful `master` build / daily cron: `latest`, `debian`, `alpine`, `php8.X`, `php8.X-alpine`, `debian`, `alpine`.
- **versioned tags** — tags pushed on GitHub release tags: `1.125.14`, `1.125` (minor), with `-php8.5` and/or `-alpine` suffixes; full-version tags are never republished once released.
- **legacy tags** — frozen latest tags for PHP versions that dropped out of support (e.g. `1.122.10-php8.2`); they live in README only, pointing at old git tags.
- **INSTALLATION_DATE** — build arg stamped into the image so daily rebuilds of unchanged content still produce fresh layers/metadata.
- **TOOLBOX_VERSION** — Dockerfile arg pinning which toolbox build installs the tools.
- **exclude-php:{version}** — toolbox tag that hides a tool from install for a given PHP version (drives the ❌/✅ table in README).
- **cookbook** — `docs/cookbook/`, usage recipes (GitHub Actions, GitLab CI, Bitbucket, xdebug, customising the image, etc.).
