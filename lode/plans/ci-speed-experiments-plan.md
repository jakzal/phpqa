# Speed up phpqa CI multi-arch builds (kill the QEMU tax)

`build.yml` builds a 6-way matrix (debian/alpine × PHP 8.3/8.4/8.5) for `linux/amd64,linux/arm64` on x86 runners, with the arm64 legs running under QEMU emulation. This plan trials two independent fixes in A/B fashion — one Dockerfile-only, one workflow-only — measures both against the same baseline, and lands the winner. The dominant cost is the `toolbox-installer` stage (`php toolbox install` → dozens of PHP process startups, composer solving, phive GPG verification, `php toolbox test` booting every tool) — all CPU-bound and 10–30x slower emulated.

## Context

### Background

Established facts:

- Everything `toolbox install` puts in `/tools` is arch-independent (PHP PHARs / composer packages). The tool list in the README confirms it — no tool ships arch-specific binaries.
- Arch-dependent parts of the image: apt/apk packages and compiled PHP extensions (ast, pcov + 6 `docker-php-ext-install` builds).
- The Dockerfile already runs downloaders on `--platform=${BUILDPLATFORM}` (pie-downloader, toolbox-downloader) — precedent for the BUILDPLATFORM installer pattern.
- Each Build job currently does 3 buildx invocations (Build multi-arch → Load amd64 → Push multi-arch), sharing the GHA cache.

### Conventions & invariants

- The board lives on branch **`ci-speed-experiments`** (this branch holds the plan file; it is the base for all work).
- Each experiment gets **its own branch created from `ci-speed-experiments`**:
  - `experiment/buildplatform-installer` (Dockerfile-only)
  - `experiment/native-arm-runners` (workflow-only)
- The **owner opens the PRs** (one per experiment branch) to get CI builds; PR numbers are recorded in the cards.
- One variable per experiment: experiment branches must not touch files outside their scope.
- There is no docker in the dev env — CI is the acceptance gate for image changes.
- Board is kept moving via warsztat-cli only (never hand-edit the markdown).
- Experiments are independent; PERF-003's implementation may proceed while PERF-002 measures,
  but measurements must use the same inputs (same `TOOLBOX_VERSION` commit) to be comparable.

### Measurement protocol (shared by all measurement work)

- Numbers to pull per run: total workflow duration, per-job durations, and the arm64 segment
  (job wall time; the emulated stages are the bulk of it).
- Cold = fresh GHA cache (after a toolbox bump or `cache-from` miss); warm = second run / daily-cron-like.
  To get a warm number, re-run the workflow without changing the commit.
- Every result table states: run date, commit, cache state (cold/warm), and trigger (PR / master / cron).

### Board-level risks

- **Fork PRs may not get arm runners** (Experiment A) → the PR-arm64 flag doubles as the mitigation; verify with a test PR early.
- **Push-by-digest needs Hub login in build jobs** (A) → condition the login step on the push output (already exists).
- **GHA cache 10GB limit** with 12 per-arch scopes (A) → monitor eviction; scopes per php-flavour+platform, keep `mode=max` initially.
- **Silent arch-specific binary in a future toolbox tool** (only if B ships) → per-arch CI tests catch it; record invariant in lode.
- **Losing `php toolbox test` from the build stage** (B) → coverage intentionally moves to CI Test (amd64) + Verify (arm64); do not remove those.

### Execution order

1. PERF-001 baseline (on-card)
2. PERF-002 Experiment B branch → owner PR → measure → on-card results
3. PERF-003 Experiment A branch → owner PR → measure → on-card results (implementation may overlap with 2)
4. PERF-004 compare & decide → land winner
5. PERF-005 lode update

## Backlog

### PERF-001 Record the CI baseline

Baseline numbers from recent `Build` runs on master, recorded on this card — they are the
reference point every experiment is judged against.

#### Results

##### Cold runs

| Run | Commit | Trigger | Total | Heaviest job | arm64 segment |
|-----|--------|---------|-------|--------------|---------------|

##### Warm runs

| Run | Commit | Trigger | Total | Heaviest job | arm64 segment |
|-----|--------|---------|-------|--------------|---------------|

#### Observations

(anything that could skew comparisons: cache evictions, flaky jobs, outlier runs)

#### History

- 2026-12-13T17:14 registered

### PERF-002 Experiment B — BUILDPLATFORM tools-installer stage (Dockerfile-only)

Branch: `experiment/buildplatform-installer` (from `ci-speed-experiments`). PR opened by owner.

#### Hypothesis

Installing the tools once on the build platform and copying `/tools` into both arch images removes
the heaviest QEMU work (tool install + tool test under emulation) with a small Dockerfile-only change.

#### Changes

- New stage `tools-installer`: `FROM --platform=${BUILDPLATFORM} php-base-debian` (inherits git/unzip/gpg tool deps).
  Replicate the composer/toolbox/phpqa.ini setup from `php-configured` (composer PHAR, toolbox PHAR,
  `phar.readonly=0`, `memory_limit=-1`, env: `TOOLBOX_TARGET_DIR`, `COMPOSER_HOME`, `PATH`,
  `TOOLBOX_EXCLUDED_TAGS`, `TOOLBOX_VERSION`), then `RUN --mount=type=secret... --mount=type=cache... php toolbox install`
  + `chmod 644 ${COMPOSER_HOME}/config.json`.
- Keep `php toolbox --version` validation; drop `php toolbox test` from the build (per-arch coverage
  stays in CI Test + Verify).
- Per-arch chain: `php-configured` keeps extensions, ini files, env, composer/toolbox binaries;
  delete the `toolbox-installer` stage.
- `final`: `COPY --link --from=tools-installer ${TOOLBOX_TARGET_DIR} .`

#### Watch-outs

- Check whether `INSTALLATION_DATE` is actually consumed; preserve existing behavior.
- `php toolbox test` no longer runs inside the build — do not remove the CI Test (amd64) and Verify
  (arm64) steps that replace it.
- The installer stage hardcodes the debian base regardless of `FLAVOUR` (PHAR output is flavour-agnostic).

#### Acceptance

- `docker buildx build --platform linux/amd64,linux/arm64 .` builds clean.
- amd64 image's `/tools` tree unchanged vs master; arm64's `/tools` content identical to amd64's.
- `php toolbox test` passes on amd64 (CI Test) and arm64 (CI Verify).

#### Results

(to be filled after the PR runs, per Measurement protocol)

#### History

- 2026-12-13T17:14 registered

### PERF-003 Experiment A — native per-arch builds (workflow-only)

Branch: `experiment/native-arm-runners` (from `ci-speed-experiments`). PR opened by owner.

#### Hypothesis

Building each arch natively on GitHub's free arm64 runners (public repo) removes QEMU entirely and
gives arm64 pre-push test coverage — without touching the Dockerfile.

#### Job graph (target)

```mermaid
flowchart LR
    subgraph buildJob["build × 12 (flavour × php × platform)"]
        B[build single-arch natively<br/>load + test in-job]
    end
    B -->|push events| PD[push per-arch by digest<br/>digest as job output]
    PD --> MJ[manifest job × 6 (flavour × php)<br/>buildx imagetools create<br/>joins digests, applies tags]
    MJ --> V[verify × 12<br/>post-push smoke, native arch]
```

#### Changes

- Matrix & runners: `platform: [linux/amd64, linux/arm64]` added → 12 jobs;
  `runs-on: ${{ matrix.platform == 'linux/arm64' && 'ubuntu-24.04-arm' || 'ubuntu-latest' }}`.
- Build: remove `setup-qemu`; single build step with `platforms: ${{ matrix.platform }}`, `load: true`,
  same build-args/secrets/labels; cache scope suffixed with platform.
- Test: runs in-job, natively, for the job's own arch (both arches get pre-push coverage).
- Push: per-arch by digest (`push-by-digest: true`, no tags, `name=jakzal/phpqa`), digest exported as
  a job output keyed by platform; login step stays conditioned on the push output.
- Manifest job (needs: build; matrix flavour×php): recomputes the tag list (reuse the version-step
  script), joins both digests with `docker buildx imagetools create` + all tags.
- Verify: drop QEMU; arm64 verify runs natively on an arm runner.
- PR-arm64 flag: workflow input (or env) to skip the arm64 legs on `pull_request` — PR feedback is
  measured both ways.

#### Acceptance

- Pushed multi-arch tag lists both platforms with correct provenance (`docker buildx imagetools inspect`).
- Tests pass natively on both arches pre-push.
- Fork PRs behave (arm leg runs, or skips cleanly per flag).

#### Results

(to be filled after the PR runs, per Measurement protocol; include PR feedback time with/without arm64 legs)

#### History

- 2026-12-13T17:14 registered

### PERF-004 Compare, decide, land the winner

#### Comparison

| Metric | Baseline | Exp B | Exp A |
|--------|----------|-------|-------|
| Total workflow (warm) | | | |
| Heaviest job (warm) | | | |
| arm64 segment | | | |
| PR feedback | | | |

#### Decision

(expected: A ≥ B, since native arm64 makes per-arch install cheap and A subsumes B;
B stays as fallback if fork PRs lack arm runners. Loser PR gets closed, branch parked.)

#### Follow-ups

- Only if A wins and native arm64 install still hurts: layer B's shared installer across arch jobs
  via cross-job artifact exchange (GH artifact + build-context tarball).
- If B ships standalone, fold the QEMU-removal follow-ups here.

#### History

- 2026-12-13T17:14 registered

### PERF-005 Update the lode to the new CI shape

#### Lode files

- `lode/ci-cd/summary.md` — workflows shape, matrix, manifest join, verify (both experiments' outcomes).
- `lode/docker/summary.md` — only if B ships: BUILDPLATFORM installer invariant.
- `lode/practices.md` — QEMU-free multi-arch pattern, per-arch cache scopes; if B ships:
  toolbox tools must never ship arch-specific binaries, plus the composer platform-check caveat
  (installer runs build-platform PHP; same version/ext set ⇒ equivalent).

All current-state wording, no changelog.

#### Acceptance

- Lode matches post-change reality; drift check done (no stale QEMU / workflow-shape mentions).

#### History

- 2026-12-13T17:14 registered

## In Progress

## In Review

## Done
