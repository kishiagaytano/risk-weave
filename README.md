<div align="center">

# Risk Weave: Which Auto Loans Should a Bank Approve?

A model that estimates how likely each applicant is to default,
then approves a loan only when the interest it should earn is worth more than the money it could lose.
Built in SAS Viya for Learners on 100,000 past loans.

[![Tests](https://img.shields.io/github/actions/workflow/status/kishiagaytano/risk-weave/tests.yml?branch=main&style=flat-square&label=tests)](https://github.com/kishiagaytano/risk-weave/actions/workflows/tests.yml)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![SAS Viya](https://img.shields.io/badge/Platform-SAS_Viya_for_Learners-0766D1?style=flat-square)
![scikit-learn](https://img.shields.io/badge/Models-scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/Models-XGBoost-475569?style=flat-square)
[![Licence: MIT](https://img.shields.io/badge/Licence-MIT-7C3AED?style=flat-square)](LICENSE)

*SAS Hackathon 2026, Student Track · iLink Capital Bank auto-loan challenge*

</div>

---

## Overview

| | |
|---|---|
| **The problem** | A bank has 100,000 new auto-loan applications. Approve too many and defaults eat the profit. Approve too few and good customers are turned away. |
| **The solution** | Estimate each applicant's **probability of default (PD)**, then compare expected interest with expected loss, loan by loan. |
| **The model** | An equal-weight average of a logistic regression and two shallow XGBoost models, on **57 inputs**. |
| **Left out on purpose** | Race, gender, age, marital status, interest rate, and fields that could stand in for them. Leaving them out cost almost no accuracy. |
| **Testing** | 5-fold cross-validation on 100,000 labelled loans: **AUC 0.7987**, with well-calibrated probabilities. |
| **Result** | Public leaderboard score **54.463** for the best of the two final files, with 83.51% of loans approved. |
| **What it is not** | A lending system. The profit formula was inferred, because the competition does not publish its own. |

Diagram colours:
![Data](https://img.shields.io/badge/Data-475569?style=flat-square)
![Models](https://img.shields.io/badge/Models-2563EB?style=flat-square)
![Decision](https://img.shields.io/badge/Decision-16A34A?style=flat-square)
![Checks](https://img.shields.io/badge/Checks-7C3AED?style=flat-square)
![Output](https://img.shields.io/badge/Output-BE185D?style=flat-square)

---

## How it works

```mermaid
flowchart TB
    D[("100,000 labelled loans<br/>SAS Viya CAS tables")] --> F["57 clean inputs<br/>no protected or proxy fields"]

    subgraph M[" "]
        direction LR
        L["Logistic regression"]
        X2["XGBoost<br/>depth 2"]
        X3["XGBoost<br/>depth 3"]
    end

    F --> M
    M --> P["Average probability<br/>of default"]
    P --> R{"Expected interest more<br/>than expected loss?"}
    R -->|yes| A["Approve"]
    R -->|no| N["Do not approve"]
    P --> V{{"5-fold validation<br/>and calibration"}}
    A --> G{{"Fairness report<br/>by group"}}
    N --> G
    A --> S["Validated<br/>submission file"]
    N --> S

    classDef data fill:#475569,stroke:#1E293B,color:#FFFFFF
    classDef model fill:#2563EB,stroke:#1E40AF,color:#FFFFFF
    classDef rule fill:#16A34A,stroke:#166534,color:#FFFFFF
    classDef test fill:#7C3AED,stroke:#5B21B6,color:#FFFFFF
    classDef out fill:#BE185D,stroke:#831843,color:#FFFFFF
    class D,F data
    class L,X2,X3,P model
    class R,A,N rule
    class V,G test
    class S out
    style M fill:transparent,stroke:#94A3B8
```

### The decision rule

```text
approve when   (1 − PD) × interest earned  >  PD × loss if the loan defaults
```

A single cutoff such as "decline above 25%" treats a small loan and a large loan the same. This rule looks at what each loan could earn and lose. The two final files use the same probabilities and differ only in the loss they assume:

| File | Loss if the loan defaults | Approved | Public score |
|---|---|:-:|:-:|
| **`fit70m18`** | 70% of what is left after 18 payments | 83.51% | **54.463** |
| **`rule50`** | Half the loan | 82.47% | 54.429 |

They disagree on 1.6% of applicants. Submitting both covers either version of the hidden formula.

---

## Results

### Model accuracy

Measured on loans the model had not seen, using the 57 clean inputs.

| Model | AUC |
|---|:-:|
| Logistic regression | about 0.797 |
| XGBoost, depth 2 | about 0.798 |
| XGBoost, depth 3 | 0.7975 |
| **Average of the three** | **0.7987** |

### Public leaderboard

![Public score against share of loans approved, for the ten submitted files](docs/figures/public-scores.svg)

<details>
<summary><b>All ten submitted files</b></summary>

| File | Rule | Approved | Public score |
|---|---|:-:|:-:|
| `cand_clean_fit70m18` | Per-loan rule, loss 0.7 × (loan − 18 payments) | 83.51% | **54.463** |
| `cand_clean_rule50` | Per-loan rule, loss 0.5 × loan | 82.47% | 54.429 |
| `cand_clean_fitA80k23` | Per-loan rule, loss 0.8 × (loan − 23 payments) | 83.67% | 54.373 |
| `cand_clean_rule50_bag` | Same as `rule50`, average of 10 seeds | 82.42% | 54.370 |
| `cand_clean_t25` | PD under 0.25 | 84.43% | 54.290 |
| `cand_clean_unc1` | Per-loan rule with a more cautious PD | 80.23% | 54.265 |
| `cand_clean_t20` | PD under 0.20 | 78.59% | 53.935 |
| `cand_clean_t28` | PD under 0.28 | 87.03% | 53.924 |
| `cand_clean_t12` | PD under 0.12 | 62.55% | 47.159 |
| `cand_clean_t07` | PD under 0.07 | 43.98% | 34.812 |

Differences under about 1 point are within sampling noise. The reasons for the final pair are in [`docs/final-submissions.md`](docs/final-submissions.md).
</details>

### Fairness

Protected fields were never model inputs. They were used afterwards to check the outcome.

| Check | Result |
|---|---|
| Default rate among approved loans | 6.2% to 10.2% across every group |
| Default rate among declined loans | 38.0%, against 8.2% for approved loans |
| Approval, women and men | 82.3% each |
| Lowest approval ratio | **Education, 0.77** (less than high school against advanced degree) |

Education falls below the common four-fifths guideline. It is reported here and was not corrected. The full tables are in [`docs/fairness-and-explainability.md`](docs/fairness-and-explainability.md).

---

## Getting started

The competition data cannot be shared, so the tests run on made-up loans.

<details open>
<summary><b>1. Install</b></summary>

You need Python 3.12 or newer.

```bash
git clone https://github.com/kishiagaytano/risk-weave.git
cd risk-weave
python -m venv .venv
.venv/Scripts/python -m pip install -r requirements-lock.txt
```

On Linux or macOS, use `.venv/bin/python`.
</details>

<details open>
<summary><b>2. Run the tests</b></summary>

```bash
.venv/Scripts/python -m pytest -q
```

Expected: **20 passed, 1 skipped**. The skipped test needs the competition's sample files.
</details>

<details>
<summary><b>3. Run the pipeline on your own copy of the data</b></summary>

Run this from the `src` folder, or add `src` to `PYTHONPATH`.

```python
from risk_weave import data, pipeline

train = data.load_csv("train.csv")
score = data.load_csv("score.csv")
result = pipeline.run_all(train, score, out_dir="out/")

print(result["cv"], result["approval"])
```

It audits the data, runs the cross-validation, fits the final models and writes checked submission files.
</details>

<details>
<summary><b>4. Run it in SAS Viya for Learners</b></summary>

```bash
python tools/pack_for_vfl.py --install
```

This packs the code into a one-line installer to paste into SAS Studio. The full steps are in [`docs/vfl-usage.md`](docs/vfl-usage.md).
</details>

---

## How SAS Viya was used

| Part | What ran there |
|---|---|
| **CAS tables** | Held the training and scoring data. Only the final submission files left the platform. |
| **SAS Studio (Python)** | All modelling, through `PROC PYTHON` and `SAS.sd2df`. |
| **Model Studio** | A baseline project with gradient boosting and stepwise logistic regression on the same 57 inputs. |
| **SAS procedures** | Data exploration, saved in [`docs/sas-viya-commands.sas`](docs/sas-viya-commands.sas). |

---

## Limits

| Limit | What it means |
|---|---|
| **The profit formula is inferred** | It was worked out from public scores and matches them to within about 1 point. The real formula is not published. |
| **No dates in the data** | The model could not be tested on later loans, only on held-out ones. |
| **Some timing is unknown** | A few banking fields may not be available when a real decision is made. |
| **Approval gaps remain** | Some groups are approved less often, mostly where default rates are higher. A credit-policy owner should review this. |
| **Exact files need the exact software** | Package versions in SAS Viya were recorded after the modelling runs. |

---

## Project structure

```text
risk-weave/
├── src/risk_weave/     Data checks, features, models, validation, decision rule, submission files
├── tests/              Tests on made-up loans
├── tools/              Installer for SAS Viya for Learners
├── docs/               Solution, model card, fairness report, experiment log, rerun steps
├── requirements.txt    Compatible package ranges
└── requirements-lock.txt   Exact versions used for local tests
```

| Start here | For |
|---|---|
| [`docs/SOLUTION.md`](docs/SOLUTION.md) | The whole approach and evidence |
| [`docs/model-card.md`](docs/model-card.md) | Data, features, validation and limits |
| [`docs/experiment-log.md`](docs/experiment-log.md) | Every experiment, including the ones that did not help |
| [`docs/REPRODUCIBILITY.md`](docs/REPRODUCIBILITY.md) | What can be reproduced, and how |
| [`docs/INDEX.md`](docs/INDEX.md) | Reading order for everything else |

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `No module named risk_weave` | Run from `src`, or add `src` to `PYTHONPATH`. The tests set this up for you. |
| One test is skipped | Expected. The competition's sample files are not in this repository. |
| Submission hash does not match | Use the package versions in [`docs/vfl-environment.md`](docs/vfl-environment.md) and seed 20261028. |

---

<div align="center">

**Built with** Python · scikit-learn · XGBoost · pandas · SAS Viya for Learners

Code and documentation: [MIT](LICENSE). The competition data and submission files are not covered and are not included.

</div>
