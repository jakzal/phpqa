# Lode Map — jakzal/phpqa

Index of all lode files.

## Top level
- `summary.md` — one-paragraph living snapshot of the project.
- `terminology.md` — domain vocabulary (flavour, rolling tags, toolbox, exclude-php, devkit, ...).
- `practices.md` — build/release/CI/Dockerfile patterns and invariants.
- `lode-map.md` — this index.

## Plans format
- `plans.md` — plan-board instructions copied from the warsztat project: markdown Kanban format (format v2), `#### History` lifecycle, full `warsztat-cli` command reference. Boards live in `plans/`.

## docker/
- `docker/summary.md` — image architecture: multi-stage Dockerfile, flavours, build args, toolbox install.

## ci-cd/
- `ci-cd/summary.md` — GitHub Actions workflows, Docker tag scheme, release bookkeeping, secrets, diagnose workflow.

## plans/
- Plan boards live here: markdown Kanban files (format v2), created and maintained via `warsztat-cli` — see `plans.md` for format and tooling.

## tmp/
- git-ignored session scraps and handover documents.
