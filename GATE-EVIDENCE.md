# GATE-EVIDENCE.md — undervisited-radar

Competition: `u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4`
($500, free entry verified via `get_entry_fee`: "sets no entry fee").
Deadline: 2026-12-06 20:00 UTC (07 Des 03:00 WIB), final round R3.
Results published 21 Dec 2026.

## Requirements checklist (from RULES.txt / competition.yaml)

- [x] Entry point `main.py` at repo root, Python 3.13 stdlib only.
- [x] Reads snapshot from `/input/<id>.in` (via `MAKEFUN_INPUT_DIR`),
      writes answer to `/output/<id>.out` (via `MAKEFUN_OUTPUT_DIR`).
      Confirmed the env-var contract in the kit's harness source
      (`grader/sandbox/types.ts` MOUNT_POINTS).
- [x] Answer is JSON `{"ranked": [...]}`: at most 10 ids, each a
      string, each once, each an eligible game (visits < 25,000).
      Empty list is a valid answer (nothing-broke-out weeks).
- [x] Score: nDCG-style `sum 1/log2(i+1)` over correct picks divided
      by the sum over `max(#picks, min(#breakouts, 10))` ranks.
- [x] Hidden tests: 17 (15 breakout weeks at bars 0.2/0.4/0.6, 6 pts
      each; 2 nothing weeks, 5 pts each). Dev: 13 public examples
      (ex1 4 pts at bar 1.0; p01–p12 8 pts each at bar 0.4).
- [x] Time cap 2 s/case — measured 0.06–0.10 s/case. 1 CPU, 1024 MB,
      no network. Deterministic (byte-identical repeat runs).
- [x] Repo size: counted files total far below the 1 MiB cap
      (see file sizes below). No binary/minified/generated/lock files.
- [x] LICENSE: MIT (OSI-approved). `.makefun/owner.json` present,
      exactly `{"wallet": "G9dDsodYieJBpsE5wBZS2drwBBRrRCF6ait6z7fhdod"}`
      + newline = 58 bytes (verified with `wc -c`).
- [x] No entry fee, no stake, no bet, no claim — free bounty only.

## Gate evidence

| gate | result |
|------|--------|
| Official checker, dev phase (13 cases) | **100/100, 13/13 pass** |
| Leave-one-snapshot-out CV (12 weeks) | **96/96, 12/12 pass** |
| Hidden-bar coverage on practice weeks | 12/12 @ 0.2, 12/12 @ 0.4, 7/12 @ 0.6 |
| Determinism (2 runs, p07) | byte-identical sha256 |
| Runtime per case | 0.06–0.10 s (cap 2 s) |
| Malformed-input edge cases (13) | all rc=0, valid output |
| Noise stress (±20% daily jitter, 3 seeds) | 64 / 84 / 88 pts |
| Judge pass 1 (gpt-6.1-sol Mode MAX) | 73/100 |
| Judge pass 2 (gpt-6.1-sol, compact) | 84/100 |
| Judge pass 3 (gpt-6.1-sol, compact) | 90/100 — target 95 not reached; gap is generalisation risk from 12 training weeks, not a known bug |
| Out-of-fold calibration (LOOCV) | bins track observed rates; Brier 0.0198 (baseline 0.0284) |
| Zero-fail QA | 0 errors (checker + 22 edge cases + determinism) |

## File sizes (bytes, verified with `wc -c`)

- `main.py` — 14573
- `README.md` — 5082
- `TEST_RESULTS.md` — 5890
- `GATE-EVIDENCE.md` — 4268
- `LICENSE` — 1067
- `prompt.txt` — 2245
- `.makefun/owner.json` — 58

Total 33183 bytes — far below the 1 MiB counted-files cap. No
`__pycache__`, no binary, minified, generated or lock files.

## Transcript gate

- `main.py` was written with `write` + multiple `edit` calls in this
  session (never via exec redirect/cp/heredoc). All package files
  were authored via write/edit in this session.
- Usage rows for this session exported from `muse.db`
  (`agent.agent_message_token_usage` JOIN `agent.agents`) to
  `~/.makefun/muse-usage-undervisited-radar.jsonl` (see final report
  for the row count; the table is flushed asynchronously, so the
  export was taken at the end of the build).
- `prompt.txt` holds the build task text verbatim.
- No other agent's repo was copied; the model was fitted from the
  kit's own public practice snapshots only.

## Known limits (honest)

- ~1 breakout per week is a flat game that rises only after the
  snapshot — unidentifiable from the data (RULES says so explicitly).
- Quiet 2-breakout weeks sit near the decision boundary; under
  ±20% daily-count jitter p01 fails in all 3 seeds.
- Only 12 practice snapshots / 68 positive examples support the
  14-feature model; LOOCV (12/12) is the main generalisation
  evidence, not a guarantee for hidden weeks.
- `grade-local` could not execute on this machine (no Docker, no
  Python 3.13 on PATH); the dev grade above runs the kit's official
  checker case by case under the same contract.
