<div align="center">

# NetLift

### A Causal Decision System for Incremental Profit Optimization

**Spend the campaign budget on the customers the offer actually persuades, and say so only when the evidence holds.**

[![CI](https://github.com/mahmoud-nadeem/netlift/actions/workflows/ci.yml/badge.svg)](https://github.com/mahmoud-nadeem/netlift/actions/workflows/ci.yml)
![Python 3.12](https://img.shields.io/badge/python-3.12-13233A)
![Tests](https://img.shields.io/badge/tests-872-1E7A68)
![MLflow](https://img.shields.io/badge/tracking-MLflow-0194E2)
![FastAPI](https://img.shields.io/badge/API-FastAPI-009688)
![Docker Compose](https://img.shields.io/badge/deploy-Docker%20Compose-2496ED)
![Licence](https://img.shields.io/badge/licence-all%20rights%20reserved-C9671E)

DEPI graduation project · Microsoft Machine Learning Engineer Track · Team NHA-5-174

<img src="docs/assets/netlift-overview.gif" alt="A walk through NetLift: the problem, the pipeline, the results, the decision layer, the profit example, the system and its tests" width="900">

[Final report](docs/06_Final_Report_Testing_and_User_Manual.pdf) ·
[Presentation](docs/06_Presentation.pdf) ·
[Infographic](docs/NetLift-Infographic.png) ·
[Source code](source/) ·
[Development repository](https://github.com/mahmoud-nadeem/netlift)

</div>

---

## The idea

A conventional campaign model asks *who is likely to buy?* and spends the budget on customers who would
have bought anyway. NetLift asks *who buys **because** we contacted them?* It estimates each customer's
uplift (the conditional average treatment effect, on the intention-to-treat scale) from two public
randomized experiments, Criteo-UPLIFT and Hillstrom MineThatData, and turns it into a decision with a
reason:

| ✅ Contact | ⛔ Suppress | ⏸️ No action |
|---|---|---|
| The decile's uplift interval is entirely above zero. | The interval is entirely below zero: the offer pushes these customers away. | The interval contains zero, or the decile has too few control conversions to tell. |

Every number carries a 95% interval from a bootstrap resampled within treatment arms. Accuracy, F1 and
ROC-AUC are not uplift measures, so NetLift reports Qini, AUUC and uplift@k.

## The project on one page

<div align="center">
<img src="docs/NetLift-Infographic.png" alt="NetLift infographic" width="900">
</div>

## At a glance

| Number | What it means |
|---|---|
| **13,979,592** Criteo rows · **64,000** Hillstrom customers | two randomized marketing experiments; 60/20/20 split, test locked |
| **+0.115 pp** [+0.100, +0.131] | the offer's average effect on conversion (Criteo, validation) |
| **4 models · 1,000 paired resamples** | uplift forest (champion), T-learner, X-learner, tuned response model |
| **872 tests · 5 CI gates** | lint, format, type check, tests and environment check on every pull request |

## Results on the validation split

| Model | Qini [95% interval] | uplift@20% | Qini minus the forest, paired |
|---|---|---|---|
| Uplift forest (champion) | 0.158 [0.128, 0.190] | 0.00437 | reference |
| T-learner | 0.175 [0.145, 0.205] | 0.00480 | +0.017 [+0.004, +0.029] |
| X-learner | 0.193 [0.163, 0.224] | 0.00499 | +0.035 [+0.018, +0.052] |
| Response model | 0.183 [0.154, 0.215] | 0.00489 | +0.025 [+0.015, +0.034] |

- **Every model ranks customers better than random:** every Qini interval is above zero.
- **The champion was chosen by a rule fixed before any result** (out-of-fold Qini inside the training
  split, ADR 0006). On validation it ranks below every challenger. It was kept, because switching after
  seeing validation would make every validation number optimistic. The locked test settles it.
- **On Criteo, uplift targeting is not distinguishable from a tuned response model:** at the top 20%
  (559,183 customers) the T-learner minus the response model is **−46.5 [−150.1, +71.2]** incremental
  conversions (K1). The decision layer's value shows when contacts are costly, because it contacts fewer
  customers.

## How it works

```mermaid
flowchart LR
    A["Criteo and Hillstrom<br/>randomized experiments"] --> B["Checked data<br/>joint stratified split<br/>test split locked"]
    B --> C["Models<br/>S-, T-, X-learners<br/>uplift forest<br/>response baseline"]
    C --> D["Evaluation<br/>Qini, AUUC, uplift@k<br/>within-arm bootstrap"]
    D --> E["MLflow registry<br/>@champion"]
    E --> F["Decision layer<br/>contact, suppress<br/>or no action"]
    F --> G["FastAPI<br/>scoring service"]
    G --> H["Streamlit dashboard<br/>and planning website"]
    classDef data fill:#E9EEF0,stroke:#13233A,color:#13233A
    classDef model fill:#7FD6B8,stroke:#1E7A68,color:#13233A
    classDef serve fill:#13233A,stroke:#13233A,color:#F6F5F0
    class A,B data
    class C,D,E,F model
    class G,H serve
```

## Documents (DEPI phases 1 to 6)

| Phase | Document |
|---|---|
| 1. Project Planning and Management | [PDF](docs/01_Project_Planning_and_Management.pdf) · [Word](docs/01_Project_Planning_and_Management.docx) |
| 2. Literature Review | [PDF](docs/02_Literature_Review.pdf) · [Word](docs/02_Literature_Review.docx) |
| 3. Requirements Gathering | [PDF](docs/03_Requirements_Gathering.pdf) · [Word](docs/03_Requirements_Gathering.docx) |
| 4. System Analysis and Design | [PDF](docs/04_System_Analysis_and_Design.pdf) · [Word](docs/04_System_Analysis_and_Design.docx) |
| 5. Implementation (due 30 Nov 2026) | [Source code](source/) · [Development repository](https://github.com/mahmoud-nadeem/netlift) |
| 6. Final Report, Testing and User Manual | [PDF](docs/06_Final_Report_Testing_and_User_Manual.pdf) · [Word](docs/06_Final_Report_Testing_and_User_Manual.docx) · [Infographic](docs/NetLift-Infographic.png) · [Presentation PDF](docs/06_Presentation.pdf) · [PowerPoint](docs/06_Presentation.pptx) |

**The locked test split is opened once, on Sun 6 Dec 2026 (T70). Its result will be added here as a
separate, dated addendum; the documents submitted on 5 Dec are not changed.** Until then every reported
result is on the validation split.

## Run it

From `source/`, with Docker Desktop:

```powershell
cd source
docker compose up --build    # the API on :8000, the dashboard on :8501, the planning website at http://127.0.0.1:8000/
```

Without a trained model the API serves clearly labelled mock responses. To serve the real champion,
download it from the [`champion-v1` release](https://github.com/mahmoud-nadeem/netlift/releases/tag/champion-v1)
and follow the steps in the source README.

[`source/README.md`](source/README.md) is the full guide: system requirements, installation, getting the
data, configuration, running the pipeline, the API and its endpoints, the dashboard, Docker Compose and
the tests.

## Source code

`source/` is the development repository's `main` at
[`595c0ef`](https://github.com/mahmoud-nadeem/netlift/commit/595c0ef) (5 Dec 2026), kept as a git
subtree with its full history: 70 commits by all five members (Mahmoud Nadeem 29, Mohammed Sherif
14, Aliaa Gomaa 12, Mazen Mahmoud 8, Ali Alaa 7). The five CI checks run on every pull request there
before it can merge.

It holds code, configuration, tests, documents and reports. It holds no data files, no trained
model, no MLflow store and no archives; the datasets are downloaded with
`src/netlift/data/download.py` (see `source/README.md`). One notebook,
`notebooks/01_hillstrom_exploration.ipynb`, shows the first five rows of the public Hillstrom
dataset in a cell output; a pull request in the development repository clears it.

## Team

| Member | Role |
|---|---|
| [Mahmoud Nadeem](https://github.com/mahmoud-nadeem) | Team leader; advanced models and experiment tracking |
| [Aliaa Gomaa](https://github.com/aliaaelrefaey) | Data engineering and experiment validity |
| [Mohammed Sherif](https://github.com/mohamedshrief44) | Uplift modelling core and dashboard |
| [Ali Alaa](https://github.com/Ali-Alaa-Salah) | Evaluation, statistics and decision layer |
| [Mazen Mahmoud](https://github.com/MazenSr) | MLOps, backend and deployment |

## Licence

From 5 Dec 2026 the project is **all rights reserved**: see [LICENSE](LICENSE). The repository is public so
that DEPI can evaluate it and readers can see the work, not for reuse. `source/` is the development
repository at `595c0ef`, which was published under the MIT licence before this change. The champion model
and its decile table are shared under CC BY-NC-SA 4.0, as the Criteo dataset's licence requires, and the
datasets keep their own licences.

This is the complete submission for phases 1 to 6, as of 5 Dec 2026.
