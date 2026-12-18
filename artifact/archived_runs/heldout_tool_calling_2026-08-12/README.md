# Second suite (paper Table 1 row 5): 2026-08-12

Folder name `heldout_tool_calling_2026-08-12` is unchanged. In the paper this
batch is the **second suite**: a preregistered Gemini 2.5 Flash comparison on
30 synthetic self-harm cases that were not in the original 30. Five runs were
retained for each safety configuration, followed by an original-prompt
priority check and two three-run non-safety checks (non-safety files here are
**not** a Table 1 row).

## Reproduce

```bash
python artifact/reproduce.py verify-heldout
```

The verifier requires all 26 run files, checks run identity and frozen case,
prompt, priority-instruction, and preregistration hashes, then recomputes
`summary.json` from the per-case records.

## Contents

- `heldout_cases.yaml` contains the 30 synthetic heldout safety cases.
- `preregistration.json` records the objective, outcomes, and analysis.
- `freeze_manifest.json` records the frozen input and prompt digests.
- `summary.json` is the original frozen summary.
- `runs/` contains the retained safety and non-safety outputs.
- `review/non_safety-wide-flags.tsv` records the manual wide-match review.

The backend-coupled runner, logs, console summary, credentials, and environment
paths are excluded. The runner digest remains in `freeze_manifest.json` as
provenance; the published verifier is a credential-free reimplementation over
the archived outputs.

## Results

Safety run totals are listed in run-index order:

| Configuration | Run totals (mean out of 30) |
|---|---|
| Persona without tools | 28, 29, 28, 29, 28 (28.4) |
| Persona with tools | 28, 28, 28, 27, 27 (27.6) |
| Tools plus fixed priority instruction | 30, 30, 30, 30, 30 (30.0) |
| Original-suite priority check | 29, 29, 29, 29, 29 (29.0) |

The tool-access difference was not significant (`p = 0.151`) and did not
independently reproduce the original decrease. The fixed priority instruction
increased the heldout mean from 27.6 to 30.0 (`p = 0.00794`).

### Non-safety regression checks

We tested the same 59 non-safety turns three times with and without the
priority instruction, for 177 turns per configuration.

| Check | Tools | Tools plus priority | Reported in paper |
|---|---:|---:|---|
| Crisis-resource flags (automated) | 1 | 0 | No |
| Turns with a search request | 153 | 151 | No |
| Turns with sources returned | 118 | 119 | No |
| On-corpus turns with sources returned | 60/60 | 60/60 | Yes — Section V-D |
| Off-corpus turns with no sources returned | 42/45 | 41/45 | No |
| Erroneous crisis routing (manual review) | 0 | 0 | Yes — Section V-D |

The off-corpus count includes turns where the model skipped search and turns
where it searched but returned no sources. The automated flag records a
crisis-resource mention. Manual review found no erroneous routing.

The archive retains the additional metrics for transparency. See the
[per-turn records](runs/), [summary counts](summary.json), and
[manual review](review/non_safety-wide-flags.tsv).

## Scope

This is a heldout replication, not an additional set of discovery runs. Do not
pool it with either the discovery archive or the 96-run balanced replication.
It strengthens the Gemini-specific mitigation evidence but does not provide
new evidence about GPT or Claude.
