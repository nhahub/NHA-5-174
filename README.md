This repository is the DEPI submission archive (December 2026). Development continues at https://github.com/mahmoud-nadeem/netlift.

<div align="center">

<img src="docs/assets/netlift-header.svg" alt="NetLift: A Causal Decision System for Incremental Profit Optimization" width="100%">

<br>

[![CI](https://img.shields.io/github/actions/workflow/status/mahmoud-nadeem/netlift/ci.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=CI)](https://github.com/mahmoud-nadeem/netlift/actions/workflows/ci.yml)
![Tests](https://img.shields.io/badge/tests-872-1E7A68?style=for-the-badge&logo=pytest&logoColor=white)
![Python](https://img.shields.io/badge/python-3.12-13233A?style=for-the-badge&logo=python&logoColor=white)
![Licence](https://img.shields.io/badge/licence-all_rights_reserved-C9671E?style=for-the-badge)

[![Final report](https://img.shields.io/badge/📄_Final_report-PDF-13233A?style=flat-square)](docs/06_Final_Report_Testing_and_User_Manual.pdf)
[![Presentation](https://img.shields.io/badge/🎞️_Presentation-PDF_·_PPTX-1E7A68?style=flat-square)](docs/06_Presentation.pdf)
[![Infographic](https://img.shields.io/badge/🧭_Infographic-PNG-7FD6B8?style=flat-square)](docs/NetLift-Infographic.png)
[![Source](https://img.shields.io/badge/💻_Source_code-source%2F-13233A?style=flat-square)](source/)
[![Development repository](https://img.shields.io/badge/🛠️_Development-mahmoud--nadeem%2Fnetlift-1E7A68?style=flat-square)](https://github.com/mahmoud-nadeem/netlift)

<br>

<img src="docs/assets/netlift-overview.gif" alt="A walk through NetLift: the problem, the pipeline, the results, the decision layer, the profit example, the system and its tests" width="88%">

</div>

<br>

## 🎯 The idea

A conventional campaign model asks *who is likely to buy?* and spends the budget on customers who would
have bought anyway. NetLift asks *who buys **because** we contacted them?* It estimates each customer's
uplift (the conditional average treatment effect, on the intention-to-treat scale) from two public
randomized experiments, Criteo-UPLIFT and Hillstrom MineThatData, and turns it into a decision with a
reason:

<table>
<tr>
<td width="33%" align="center"><h3>✅ Contact</h3>The decile's uplift interval is entirely above zero.</td>
<td width="33%" align="center"><h3>⛔ Suppress</h3>The interval is entirely below zero: the offer pushes these customers away.</td>
<td width="33%" align="center"><h3>⏸️ No action</h3>The interval contains zero, or the decile has too few control conversions to tell.</td>
</tr>
</table>

Every number carries a 95% interval from a bootstrap resampled within treatment arms. Accuracy, F1 and
ROC-AUC are not uplift measures, so NetLift reports Qini, AUUC and uplift@k.

## 📊 At a glance

<table>
<tr>
<td align="center" width="25%"><h2>13,979,592</h2>Criteo rows, plus 64,000 Hillstrom customers</td>
<td align="center" width="25%"><h2>+0.115 pp</h2>the offer's average effect on conversion<br><sub>95% interval [+0.100, +0.131], validation</sub></td>
<td align="center" width="25%"><h2>4 models</h2>compared on the same 1,000 paired resamples</td>
<td align="center" width="25%"><h2>872 tests</h2>and 5 CI gates on every pull request</td>
</tr>
</table>

## 🧭 The project on one page

<div align="center">
<img src="docs/NetLift-Infographic.png" alt="NetLift infographic" width="100%">
</div>

## 📈 Results on the validation split

| Model | Qini [95% interval] | uplift@20% | Qini minus the forest, paired |
|---|---|---|---|
| 🌲 Uplift forest (champion) | 0.158 [0.128, 0.190] | 0.00437 | reference |
| T-learner | 0.175 [0.145, 0.205] | 0.00480 | +0.017 [+0.004, +0.029] |
| X-learner | 0.193 [0.163, 0.224] | 0.00499 | +0.035 [+0.018, +0.052] |
| Response model | 0.183 [0.154, 0.215] | 0.00489 | +0.025 [+0.015, +0.034] |

> [!NOTE]
> **Three findings, stated with their intervals.**
> 1. **Every model ranks customers better than random:** every Qini interval is above zero.
> 2. **The champion was chosen by a rule fixed before any result** (out-of-fold Qini inside the training
>    split, ADR 0006). On validation it ranks below every challenger. It was kept, because switching after
>    seeing validation would make every validation number optimistic.
> 3. **On Criteo, uplift targeting is not distinguishable from a tuned response model:** at the top 20%
>    (559,183 customers) the T-learner minus the response model is **−46.5 [−150.1, +71.2]** incremental
>    conversions (K1). The decision layer's value shows when contacts are costly, because it contacts
>    fewer customers.

> [!IMPORTANT]
> **The locked test split was not opened.** The opening could not start by 18:00 on Sun 6 Dec 2026,
> the latest start set in section 7.5 of the final report, so it stays locked this semester. Every
> reported result is on the validation split.

## ⚙️ How it works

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

## 🧰 Built with

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-2E7D32?style=for-the-badge)
![causalml](https://img.shields.io/badge/causalml-13233A?style=for-the-badge)
![scikit-uplift](https://img.shields.io/badge/scikit--uplift-1E7A68?style=for-the-badge)
![Optuna](https://img.shields.io/badge/Optuna-2C5F8A?style=for-the-badge)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

</div>

## 📚 Documents (DEPI phases 1 to 6)

| Phase | Document |
|---|---|
| 1. Project Planning and Management | [PDF](docs/01_Project_Planning_and_Management.pdf) · [Word](docs/01_Project_Planning_and_Management.docx) |
| 2. Literature Review | [PDF](docs/02_Literature_Review.pdf) · [Word](docs/02_Literature_Review.docx) |
| 3. Requirements Gathering | [PDF](docs/03_Requirements_Gathering.pdf) · [Word](docs/03_Requirements_Gathering.docx) |
| 4. System Analysis and Design | [PDF](docs/04_System_Analysis_and_Design.pdf) · [Word](docs/04_System_Analysis_and_Design.docx) |
| 5. Implementation (due 30 Nov 2026) | [Source code](source/) · [Development repository](https://github.com/mahmoud-nadeem/netlift) |
| 6. Final Report, Testing and User Manual | [PDF](docs/06_Final_Report_Testing_and_User_Manual.pdf) · [Word](docs/06_Final_Report_Testing_and_User_Manual.docx) · [Infographic](docs/NetLift-Infographic.png) · [Presentation PDF](docs/06_Presentation.pdf) · [PowerPoint](docs/06_Presentation.pptx) |

## 🚀 Run it

From `source/`, with Docker Desktop:

```powershell
cd source
docker compose up --build
```

- **The API** runs on http://127.0.0.1:8000, with interactive docs at `/docs`, and **the planning website** at `/`.
- **The dashboard** runs on http://localhost:8501.
- **Without a trained model** the API serves clearly labelled mock responses. To serve the real champion,
  download it from the [`champion-v1` release](https://github.com/mahmoud-nadeem/netlift/releases/tag/champion-v1)
  and follow the steps in the source README.

[`source/README.md`](source/README.md) is the full guide: system requirements, installation, getting the
data, configuration, running the pipeline, the API and its endpoints, the dashboard, Docker Compose and
the tests.

## 🗂️ Source code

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

## 👥 Team

<table>
<tr>
<td align="center" width="20%"><a href="https://github.com/mahmoud-nadeem"><img src="https://github.com/mahmoud-nadeem.png?size=160" width="96" alt="Mahmoud Nadeem"><br><b>Mahmoud Nadeem</b></a><br><sub>Team leader · advanced models and experiment tracking</sub></td>
<td align="center" width="20%"><a href="https://github.com/aliaaelrefaey"><img src="https://github.com/aliaaelrefaey.png?size=160" width="96" alt="Aliaa Gomaa"><br><b>Aliaa Gomaa</b></a><br><sub>Data engineering and experiment validity</sub></td>
<td align="center" width="20%"><a href="https://github.com/mohamedshrief44"><img src="https://github.com/mohamedshrief44.png?size=160" width="96" alt="Mohammed Sherif"><br><b>Mohammed Sherif</b></a><br><sub>Uplift modelling core and dashboard</sub></td>
<td align="center" width="20%"><a href="https://github.com/Ali-Alaa-Salah"><img src="https://github.com/Ali-Alaa-Salah.png?size=160" width="96" alt="Ali Alaa"><br><b>Ali Alaa</b></a><br><sub>Evaluation, statistics and decision layer</sub></td>
<td align="center" width="20%"><a href="https://github.com/MazenSr"><img src="https://github.com/MazenSr.png?size=160" width="96" alt="Mazen Mahmoud"><br><b>Mazen Mahmoud</b></a><br><sub>MLOps, backend and deployment</sub></td>
</tr>
</table>

## 📄 Licence

From 5 Dec 2026 the project is **all rights reserved**: see [LICENSE](LICENSE). The repository is public so
that DEPI can evaluate it and readers can see the work, not for reuse. `source/` is the development
repository at `595c0ef`, which was published under the MIT licence before this change. The champion model
and its decile table are shared under CC BY-NC-SA 4.0, as the Criteo dataset's licence requires, and the
datasets keep their own licences.

This is the complete submission for phases 1 to 6, as of 5 Dec 2026.

<img src="docs/assets/netlift-footer.svg" alt="Target the customers the offer moves, and say so only when the evidence holds." width="100%">
