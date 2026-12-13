# CI/CD & Release Flow

Source of truth: `.github/workflows/`, `Makefile`.

## Workflows

```mermaid
flowchart TD
    CRON[daily cron 00:00] --> BUILD
    MASTER[master push] --> BUILD
    TAG[git tag v* / release] --> BUILD
    PR[pull request] --> BUILD

    BUILD[Build matrix:<br/>debian/alpine × PHP 8.3/8.4/8.5/8.6<br/>build amd64+arm64, load, test, push]
    BUILD -->|push only| VERIFY[Verify:<br/>docker run pushed image<br/>amd64 + arm64 via QEMU]
    MASTER --> AUTO[auto-release job / cron<br/>if last Build green → make release]
    TAG --> RELEASE[release.yml: creates GH release]
    UPSTREAM[toolbox changes] --> UPDATE[update-toolbox.yml<br/>bumps TOOLBOX_VERSION PR]
    BUILD -.failed run.-> DIAG[diagnose.yml: AI triage of failed jobs<br/>prompt: .github/diagnose-prompt.md]
```

## Tag scheme (computed in build.yml)

- `master` push or daily cron: `php8.3-debian`, ..., `php8.6-debian`, `php8.6` (per-version tags; `debian`, `alpine`, `latest` go only to the newest PHP on the newest flavour).
- Git tag `vX.Y.Z`: `X.Y.Z-{flavour}`, `X.Y-{flavour}`, `X.Y.Z-php{V}`, `X.Y-php{V}`, `X.Y.Z-php{V}-{flavour}`, ... plus plain `X.Y.Z` for newest combo. Patch tags are immutable once published.
- Push condition: tag ref or master, and repository owner is `jakzal` (forks never push).

## Release bookkeeping (Makefile)

- The current version number is embedded in the README tags table; `make readme-release` extracts it.
- `make next-patch-release` bumps the patch digit; `make release` rewrites README, commits, tags, pushes, creates the GH release (`hub release create`, "🤖 Automagically created release.").
- `make auto-release` gates the release on the newest `Build` run on `branch=master` having `conclusion: success`. It checks nothing else: no sha/tag correlation, and an in-progress build (null conclusion) counts as not-success. The API check authenticates with `GITHUB_TOKEN` when set (`${GITHUB_TOKEN:+…}` header, 5000 req/hr; unauthenticated fallback locally), prints `Newest Build run on master concluded: …`, and aborts loudly on API errors (`curl --fail-with-body` + `set -e`). Rationale: the previous unauthenticated, silent pipeline intermittently got error responses from shared runner IPs and skipped releases with make's opaque exit code 2.

### Version-detection contract (README ⇄ Makefile)

- `readme-release` greps the **first** `jakzal/phpqa/blob/v…` link in README.md and extracts the tag — the `v` prefix is load-bearing.
- `update-readme-release` rewrites only `*`-bullet lines (`/^*/`); the current-tags tables use `*` bullets, the Legacy section uses `-` bullets and keeps its old `v…` links.
- Invariant: current-tags links must read `blob/vX.Y.Z/Dockerfile`. If the `v` is dropped, the first `blob/v` match falls through to a Legacy entry, the sed targets a version that doesn't exist on `*` lines, `git commit` has nothing to commit, and the Release workflow fails with GNU make's exit code 2.
- Rationale/lesson: hand-edit 498fa1c (fixing the doubled-`v` release cdefcf5 "Release vv1.126.0") rewrote current links as `blob/1.126.0/…`, silently breaking version detection — every Release run since failed with exit code 2 without creating anything.

## Test step in CI

`docker run --rm --pull never $BUILD_TAG php /tools/toolbox test` — toolbox runs its own smoke test for every installed tool; `docker run ... $BUILD_TAG` with no args lists tools.

## Secrets

- `DOCKER_HUB_TOKEN` (docker/login-action), `GITHUB_TOKEN` passed as buildx secrets `composer.auth` and `phive.auth` so PHAR/composer installs can hit api.github.com.

Related: `../docker/summary.md`, `../practices.md`.
