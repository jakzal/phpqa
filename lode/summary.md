# Project Summary

**jakzal/phpqa** is a Docker image (published to Docker Hub as `jakzal/phpqa`) that bundles PHP static-analysis and quality-assurance tools so CI pipelines can run them with a single `docker run`. There is no PHP application source here — the "product" is the image itself.

The set of tools and their installers is **not maintained in this repo**; it lives in the sibling repository [`jakzal/toolbox`](https://github.com/jakzal/toolbox), which is baked into the image at `/tools/toolbox` and pinned via `TOOLBOX_VERSION` in the Dockerfile. This repo owns the image build (Dockerfile), the CI/CD automation (GitHub Actions + Makefile targets), and the user documentation (`docs/cookbook/`).

Key facts:

- Two OS flavours — **debian** (default, `Dockerfile`) and **alpine** — and currently PHP **8.3 / 8.4 / 8.5 / 8.6**, built as an 8-way matrix for `linux/amd64` + `linux/arm64` from a single `Dockerfile`.
- Third-party PHP extensions (currently pcov) install via **PIE** — a `PIE_VERSION`-pinned, sha256-verified PHAR fetched in the `pie-downloader` stage. pecl/pear is gone; extension versions float on the latest stable compatible with the target PHP (one exception: on php:8.6 pcov is commit-locked to a develop build — see `docker/summary.md`).
- `make build` builds both flavours locally via `docker buildx`; `make update-readme-tools` regenerates the tools table in README.md using the `devkit` PHAR downloaded from the toolbox release.
- Releases are patch bumps of a README-embedded version number (`make release` commits + tags + creates a GitHub release). `master` pushes rolling tags (`latest`, `debian`, `alpine`, `php8.6`, ...); tags push versioned tags (`1.125`, `1.125.14`, ...).
- Daily builds run on cron and keep the rolling tags fresh. A `diagnose.yml` workflow runs an AI build-failure triage prompt (`.github/diagnose-prompt.md`) over failed runs.

Related lode files: `docker/summary.md` (image build), `ci-cd/summary.md` (workflows & release flow), `practices.md`, `terminology.md`, `lode-map.md`.
