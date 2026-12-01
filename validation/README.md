# validation/ — what this folder is

This folder holds the evidence behind the README's claims: run records,
frozen preparation packages, and the scoring that was done on them. It is a
research record, not polished documentation. Nothing in here has been
rewritten for appearance; where a file is out of date, this note explains
why instead of editing the file.

## Frozen pre-run records

`v2-case/README.md` and `v3-case/README.md` are frozen pre-run records, not
current status reports:

- `v2-case/README.md` was written before any run (preparation around
  2026-10-29). Its line "尚未运行验证" ("not yet run") describes the state
  at writing time. Runs and results were added to the folder afterwards:
  `run-codex-raw.md`, `run-web-raw.md`, `run-work-raw.md`, and the three
  v0.3 regression runs/results. Its last line ("run 1 模型/界面/设置仍
  未知；不可拿 VM 当时的模型设置代填") is likewise a pre-run instruction,
  not a standing statement about the folder's current contents.
- `v3-case/README.md` ("Status: frozen 2026-11-09, pre-coding confirmed by
  Nix. No run yet.") is the same kind of record. Runs and results were
  added afterwards: `run-codex-raw.md`, `run-chat-raw.md`,
  `run-work-raw.md`, and three result files.

Do not "fix" those status lines in place: the two files are covered by
`v2-case/manifest.json` and `v3-case/manifest.json`, which lock their
SHA-256 hashes as the frozen preparation version. This note is the
annotation; the records stay byte-identical.

## Contents

- `run-1.md`: the first check (v0.1 FAIL, in-sample).
- `ground-truth.md`: B1 facts and scoring rules.
- `v2-case/`: decision-record case. `SKILL.md` is the frozen **v0.2** copy
  from the user-supplied ZIP, unmodified; the v0.3 regression runs are in
  the same folder.
- `v3-case/`: Hume case. `SKILL.md` is a frozen **v0.3** copy.
- `v4-baseline/`: blind-scored with/without comparison (skill v0.3 vs
  control). The length leak is disclosed in `result.md`.
- `v5-examples/`: matched with/without examples for the README cases
  (skill v0.3). `pm2s-skill.md` is a frozen **v0.3** test copy with the
  PM2S task prompt appended below the skill text; it is not the current
  skill. See its own README for the run numbering.

The current skill is always `skills/proportionate-writing/SKILL.md`
(version v0.3, labelled in the file). Do not copy a `validation/` SKILL.md
as the current skill.

## Names used in these files

- **Nix** — the author (copyright holder).
- **C** — Claude, the skill designer/scorer. "(draft by C; the author
  rules)" means C drafted the scoring and Nix's judgment governs
  (see `EVIDENCE.md`: Annotator 1 is Claude, who proposed the design).
- **G** — GPT, the blind scorer
  (see `validation/v4-baseline/blind-scoring-raw.md`: "Scorer: G (GPT)").
- **Sol** — model label used in the runs (GPT-6.1 Sol; see `EVIDENCE.md`).
- **Astra** — model label for the ChatGPT work-mode configuration (Astra 6;
  see `CONFIGURATIONS.md`).
