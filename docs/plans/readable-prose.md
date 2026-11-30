# Plan: readable prose in drupatch

**Spec:** `~/.claude/docs/prd/readable-prose.md`

The run order and the scan command are in `~/.claude/docs/plans/readable-prose.md`.
This plan's first commit copies it into the worktree as `docs/plans/readable-prose.md`.

## Architectural decisions

- **D1**: The rules are those at the dotfiles HEAD when this run starts.
- **D3**: The repo passes at 0 regex hits and at most 6 parser hits per 1,000 words.
  Each parser hit that stays goes on the list under `## False hits`.
- **D6**: File names, headings, commands, code blocks, table columns and link targets stay the same in a rewrite.
- **D7**: A file that code reads stays in the shape that its reader expects.
- **D8**: A banned word quoted as an example stays inside backticks.
- **D9**: One plan, one phase per group of files, and one merge after the last phase.

## Merge and push

- **D10**: The repo is public on GitHub, so the push of `main` publishes the rewrite and needs the owner's go.
- **D12**: The gate runs `composer test && composer cs:check && composer stan`, the steps of `.github/workflows/ci.yaml`, because the repo sets no `qa.command`.

## Commands

Every command runs from the root of the worktree.

- `SCAN` is `python3 ~/.claude/hooks/readability_scan.py`.
- `BASE` is `$(git merge-base HEAD main)`.
- `PLAN` is `docs/plans/readable-prose.md`.

Each phase rewrites only the files under its paths. The phase report lists
each parser hit that stays. The coordinator adds those hits to `## False hits`
and commits the plan file, so that two phases never edit the same file.

---

## Phase 1: README and changelog

**User stories**: 1, 3
**Decisions**: D1, D6

### What to build

Rewrite about 3,700 words of Markdown to the rules of D1, with the same facts.

### Acceptance criteria

- [ ] `SCAN --allow PLAN . README.md CHANGELOG.md` exits 0.
- [ ] `SCAN --against BASE . README.md CHANGELOG.md` exits 0.
- [ ] `git show --name-only --format= COMMIT`, run on the phase's commit, lists only files under this phase's paths.

---

## Phase 2: Repo gate

**User stories**: 1, 2, 3, 5
**Decisions**: D3, D9, D10, D12

### What to build

Run the scan on the whole repo after the other phases. Then run the suite.

### Acceptance criteria

- [ ] `SCAN --allow PLAN .` exits 0.
- [ ] `SCAN --against BASE .` exits 0.
- [ ] `composer test && composer cs:check && composer stan` passes, with its output in the phase report.
- [ ] The ledger has a fix or a ruling for each finding of the `design-auditor` on `BASE..HEAD`.

---

## False hits

Each line is one parser hit that stays, as `` - `PATH` FAMILY: `FOUND` ``.
- `CHANGELOG.md` noun-stack: `Drupal Patch Check`
- `README.md` noun-stack: `Très Bien Tech`
- `README.md` dropped-that: `files ... ship`
- `README.md` inanimate-subject: `patch holds`
- `README.md` dropped-that: `report ... contains`
- `README.md` dropped-that: `records ... came`
- `docs/plans/readable-prose.md` long-gaps: `mean link 2.95 > 2.94 over 2 sentences; longest link in: [ ] CODE exits 0. [ ] CODE exits 0. [ ] CODE, run on the phase's com`
- `docs/plans/readable-prose.md` noun-stack: `CODE-CODE FAMILY`
- `docs/plans/readable-prose.md` noun-stack: `CODE noun-stack`
- `README.md` dropped-that: `paths ... keep`
