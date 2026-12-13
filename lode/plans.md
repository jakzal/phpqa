# Plans

- Plans are Markdown files, one plan per file.
- At session start, read the plan file directly. After that, every change goes through `warsztat-cli`; never edit the Markdown.
- A task card's lifecycle lives in its `#### History` section (the last section of the card): `YYYY-MM-DDTHH:MM registered` and `YYYY-MM-DDTHH:MM → <column> (actor)` bullets, append-only, owned by the tool. The time is optional (format v2.2) — the tool writes UTC timestamps, hand-written entries may keep the date-only form. Dated bullets anywhere else are plain content (Reviewer notes carry dates freely).
- Every plan is modelled as a Kanban board where every second-level header is a column while every third-level header is a card.
  - Every second-level header is a column, i.e. `## Backlog`
  - Every third-level header is a card, i.e. `### Conventions`
- Cards store information and can be assigned task numbers, i.e. `### T-004 Fix race conditions`.
- Each board (plan) may define its own workflow and conventions.
- Every task card carries a `warsztat-cli` tool owned `#### History` section. It is automatically generated
  when moving or adding a card, the agent's --note is appended to the move's history line.

The following example is the specification:

```markdown
# Payments service plan

Anything before the first `##` is plan intro, rendered above the board.

## Context

### Conventions

An info card: `### Title` without an ID prefix. It carries context, references, and assumptions; it is never picked up.

## Backlog

### T-004 Retry failed webhook deliveries

References the retry policy in [docs/retries.md](docs/retries.md).

#### History

- 2026-11-18 registered

## Planning

### T-003 Switch payouts to the new provider

#### Plan

Break the migration into: adapter for the provider API, sandbox tests, cutover behind a flag.

#### History

- 2026-11-17 registered
- 2026-11-18 → Planning (agent)

## In Progress

### T-002 Webhook signature verification

- Blocker: waiting on sandbox credentials

#### Handover

Credentials requested (ticket #92); run `make test-payouts` once granted.

#### History

- 2026-11-15 registered
- 2026-11-16 → Planning (agent)
- 2026-11-17 → In Progress (agent)

## In Review

### T-001 Board scaffolding

- PR: #12

#### History

- 2026-11-14 registered
- 2026-11-15 → Planning (agent)
- 2026-11-15 → In Progress (agent)
- 2026-11-16 → In Review (agent) — tests green

## Done

### T-000 Board format spec

#### History

- 2026-11-13 registered
- 2026-11-14 → Done (human) — approved
```

## Interacting with the planning board

warsztat-cli provides operations on Markdown planning boards.

Usage: `warsztat-cli <command> [args...]`

Run `warsztat-cli <command> --help` for command details.

The plan file is given per command as a full path — the file is the
address.

### Create board

Creates a new plan file. The parent directory must already exist.

```
warsztat-cli create-board <plan-file> [--title TITLE ] [--column NAME ... | --from-plan PATH] [-m BODY | --body-file FILE]
```

Example:

```
warsztat-cli create-board docs/plans/foo-plan.md --column Context --column Backlog --column "In Progress" --column Done
```

### Add card

Add a task or info card.

```
warsztat-cli add-card <plan-file> "<Title>" <column> [--info] [--top | --before <card> | --after <card> | --bottom] [-m BODY | --body-file FILE] [--prefix P] [--dry-run]
```

Example:

```
warsztat-cli add-card docs/plans/foo-plan.md "Create registration form" Backlog
warsztat-cli add-card docs/plans/foo-plan.md "Practices" Context --info
```

### Move card

Move a card to a column or reorder it within its column.

```
warsztat-cli move-card <plan-file> <card> <column> [--top | --before <card> | --after <card> | --bottom] [--to-plan PATH] [--actor NAME] [--note NOTE] [--dry-run]
```

Example:

```
warsztat-cli move-card docs/plans/foo-plan.md "T-001" "In Progress" --note "plan approved by Human"
```

### Remove card

Delete one card. This is a pure delete: the whole block (heading, body, and a task card's `#### History` section) is cut and the surrounding bytes joined verbatim. There is no tombstone, history bullet, or undo — the column stays intact even when it becomes empty, and adding the card back gives a task card a new id. `--dry-run` prints the would-be cut as `-` lines and writes nothing.

```
warsztat-cli remove-card <plan-file> <card> [--dry-run]
```

Example:

```
warsztat-cli remove-card docs/plans/foo-plan.md "T-001"
```

### Update card

Update a card's title and/or its above-headers content.

```
warsztat-cli update-card <plan-file> <card> [--title TITLE] [-m BODY | --body-file FILE] [--append | --prepend | --replace-match NEEDLE] [--dry-run]
```

The `-m`/`--body-file` payload is applied to the above-headers region under one mode (mutually exclusive; default is whole-region replace):

- *(no flag)* — `-m`/`--body-file` replaces the whole region.
- `--append` — the body is added after the region's current content.
- `--prepend` — the body is added before the region's current content.
- `--replace-match NEEDLE` — the single occurrence of the literal `NEEDLE` in the region is replaced with the body; zero or multiple matches are an error. The needle is case-sensitive and may span lines.

Replace and `--replace-match` are idempotent; `--append`/`--prepend` are not (each call adds the block again).

Example:

```
warsztat-cli update-card docs/plans/foo-plan.md "T-001" -m "Card introduction"
warsztat-cli update-card docs/plans/foo-plan.md "T-001" -m "extra context" --prepend
```

### Update card section

Create-or-replace one section of card body; `--title` renames it.

```
warsztat-cli update-card-section <plan-file> <card> <section> [--title TITLE] [-m BODY | --body-file FILE] [--append | --prepend | --replace-match NEEDLE] [--dry-run]
```

The `-m`/`--body-file` payload is applied to that section under one mode (mutually exclusive; default is whole-region replace). `--append`/`--prepend`/`--replace-match` apply to an existing section only; creating a section uses the default replace mode.

Example:

```
warsztat-cli update-card-section docs/plans/foo-plan.md "T-001" "Acceptance Criteria" --title "Test List" -m "Test lists..."
warsztat-cli update-card-section docs/plans/foo-plan.md "T-001" Notes -m "- PR: #12" --append
warsztat-cli update-card-section docs/plans/foo-plan.md "T-001" Notes --replace-match "old text" -m "new text"
```

### Get card

Prints one card verbatim. Use it to get card's content.

```
warsztat-cli get-card <plan-file> <card>
```

Example:

```
warsztat-cli get-card docs/plans/foo-plan.md "T-001"
```

### Get card section

Prints one `####` section body (no heading line) — the read-side counterpart of `update-card-section`; the output fed back as `-m` reproduces the section exactly.

```
warsztat-cli get-card-section <plan-file> <card> <section>
```

Example:

```
warsztat-cli get-card-section docs/plans/foo-plan.md "T-001" "Plan"
```

### List cards

Lists cards one line per card (id, title, column), optionally filtered.
A plan file lists one board; a directory lists every `*.md` plan in it
with stem-prefixed lines.

```
warsztat-cli list-cards <plan-file|directory> [--column C]
```

Example:

```
warsztat-cli list-cards docs/plans/foo-plan.md --column "In Progress"
```

### List card sections

Lists a card's `####` section titles, one per line, in document order.

```
warsztat-cli list-card-sections <plan-file> <card>
```

Example:

```
warsztat-cli list-card-sections docs/plans/foo-plan.md "T-001"
```

