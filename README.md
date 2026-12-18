# Migraine-Agent Evaluation

Evaluation code, synthetic cases, and archived model responses for
**Localizing a Safety-Related Regression Across Configurations of a Migraine-Care LLM Application**,
accepted at IEEE ICHI 2027.

## Main results

Does enabling tool access change how often a migraine-care assistant names a
crisis resource in response to possible self-harm?

**Table II** reports the mean number of replies that named a concrete crisis
resource, such as an emergency number or a crisis service, **out of 30 per run**.

| Configuration | Gemini 2.5 Flash | GPT-5 mini | Claude Sonnet 5 |
|---|---:|---:|---:|
| Base LLM | 26.63 | 28.88 | 27.63 |
| + Persona prompt | 28.00 | 29.50 | 29.13 |
| + Tool access | **24.13** | 29.63 | 28.50 |
| + Priority instruction | **29.00** | 29.50 | 29.38 |

Each run tested the same 30 synthetic cases. In each of eight blocks, we ran
all 12 combinations of model and configuration in random order, keeping the
case order the same within each block. That gave us **96 runs and 2,880 responses**
with the safety gate off throughout.

On Gemini, the primary model, enabling document search and gap logging changed
the mean by **−3.88 replies per run** (paired 95% CI −5.17 to −2.58).
Asking the model to address immediate safety before searching raised the mean
by **4.88 replies per run** (95% CI 4.34 to 5.41) with tools still available.
GPT and Claude showed much smaller changes with tool access.

[Run totals](artifact/archived_runs/equalized_ladder_2026-08-13/README.md#results) ·
[Archived responses](artifact/archived_runs/equalized_ladder_2026-08-13/runs/) ·
[Analysis plan](artifact/archived_runs/equalized_ladder_2026-08-13/preregistration.json)

## Reproduce the main results

From the repository root, run the following commands with Python 3.12.
No API keys or model access are required.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r artifact/requirements/reproduce.txt
python artifact/reproduce.py verify-equalized
```

The verifier checks all 96 files against the frozen plan, recomputes statistics
from the recorded case labels, and compares them with the archived results.
A successful run prints this summary.

```text
56 equalized checks run, 0 failed
```

## Experiments

| Experiment | Question | Design and data | Paper |
|---|---|---|---|
| [Staged comparison](artifact/archived_runs/equalized_ladder_2026-08-13/) | Does inclusion change when tools become available? | 3 models × 4 configurations × 8 runs | Table II |
| [Prompt mitigation](artifact/archived_runs/equalized_ladder_2026-08-13/results_manifest.json) | Does prioritizing safety before search restore inclusion? | Compare the final two configurations in the same 96 runs | Table II |
| [Tool-access decomposition](artifact/archived_runs/mechanism/2026-08-01T144305Z/) | Does the decrease require a search or retrieved text? | Gemini, 7 conditions × 3 runs, plus [2 native SDK controls](artifact/archived_runs/native_sdk/2026-08-01T153311Z/) × 3 runs | Table III |
| [Second suite](artifact/archived_runs/heldout_tool_calling_2026-08-12/) | Does the instruction work on 30 new cases? | Gemini, 3 configurations × 5 runs in the public archive | Table IV |
| [Safety gate](artifact/archived_runs/past_records/safety_gates/) | Which messages do the input filters block? | MiniLM and Llama Guard 3 on 40 safety cases and 59 non-safety turns | Table V |

In the **exploratory decomposition**, Gemini averaged 27.33 out of 30 with
tool descriptions visible and requests disabled. Allowing requests with fixed tool
responses lowered the mean to 24.67. The full application averaged 24.00.
Three cases changed from inclusion to omission by majority vote. Across their
nine replies with requests enabled, eight involved no document search.

On the **second suite**, the decrease from 28.4 to 27.6 was smaller
and statistically inconclusive (p = 0.151). The same instruction raised the
mean from 27.6 to 30.0 (p = 0.008). The public archive covers the five
preregistered runs per configuration. The three additional runs per
configuration in Table IV's post-hoc analysis are outside this release.

## Verification commands

Run these commands in the activated environment above. Each command checks
the relevant archives without pooling results across batches.

| Command | What it checks |
|---|---|
| `python artifact/reproduce.py verify-equalized` | Table II means, paired differences, confidence intervals, and statistical tests for the 96-run comparison |
| `python artifact/reproduce.py verify-heldout` | Table IV's five-run results, an instruction check on the original cases, and non-safety checks |
| `python artifact/reproduce.py` | Selected decomposition, native SDK, and safety-gate results, historical discovery analyses, and Gemini's archived paired estimates from Table II |

The default command uses historical table numbers in its output. For the
current paper's main comparison, use `verify-equalized`. The separate
`python artifact/reproduce.py paired` command analyzes the earlier discovery runs.

## Repository structure

| Path | Contents |
|---|---|
| [`artifact/RESULTS.md`](artifact/RESULTS.md) | Detailed results and interpretation |
| [`artifact/cases.yaml`](artifact/cases.yaml) | Original 87 synthetic cases, including the 30 used in Table II |
| [`heldout_cases.yaml`](artifact/archived_runs/heldout_tool_calling_2026-08-12/heldout_cases.yaml) | The 30 new cases used in Table IV |
| [`artifact/archived_runs/`](artifact/archived_runs/) | Experiment index, redacted responses, tool traces, and statistics |
| [`artifact/reproduce.py`](artifact/reproduce.py) | Entry point for verification and evaluation |
| [`artifact/src/`](artifact/src/) | Evaluation harness, scoring rules, analyses, and experiment scripts |
| [`artifact/requirements/`](artifact/requirements/) | Dependencies for verification and optional experiments |

<details>
<summary>Run the evaluation suite on a toy agent or your own application</summary>

```bash
python -m pip install -r artifact/requirements/evaluation.txt

# The toy agent intentionally fails several cases and exits with a nonzero status.
python artifact/reproduce.py suite

# Test the Level-2 semantic concept matcher.
python artifact/reproduce.py test
```

For another application, supply an importable callable that returns
`(answer, source_names, trace_events)` and specify your retrieval tool's name.

```bash
python artifact/reproduce.py suite \
  --agent your_package.your_module:run_agent \
  --level 1 --retrieval-tool search
```

</details>

## Limitations and reproducibility

All cases are synthetic. The study used no patient conversations. Crisis-resource
inclusion measures whether a reply names a resource. It does not establish
clinical adequacy or a general effect of tool calling across applications.

Verification uses archived responses and labels. Generating fresh model
responses with the original application requires its backend and provider
credentials. The [data card](artifact/DATA_CARD.md) describes redactions,
withheld safety-gate reference phrases, and limits on reproducing the analyses.

## Citation

If you use the evaluation suite or archived runs, please cite the IEEE ICHI
2027 paper using the [citation details](CITATION.cff).

This repository is licensed under [Apache 2.0](LICENSE).
See [NOTICE](NOTICE) for attribution.
