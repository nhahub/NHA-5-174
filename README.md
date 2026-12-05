# NetLift: A Causal Decision System for Incremental Profit Optimization

DEPI graduation project, Microsoft Machine Learning Engineer Track. Team NHA-5-174.

NetLift estimates, for each customer, how much a marketing contact changes that customer's
behaviour (uplift, or the conditional average treatment effect), and uses the estimate to spend a
fixed campaign budget on the customers the contact actually persuades. It is built on two public
randomized marketing experiments, Criteo-UPLIFT and Hillstrom MineThatData, and is evaluated with
Qini, AUUC and uplift@k with bootstrap confidence intervals, against a response-model baseline.

## Team

| Member | Role |
|---|---|
| Mahmoud Nadeem | Team leader; advanced models and experiment tracking |
| Aliaa Gomaa | Data engineering and experiment validity |
| Mohammed Sherif | Uplift modelling core and dashboard |
| Ali Alaa | Evaluation, statistics and decision layer |
| Mazen Mahmoud | MLOps, backend and deployment |

## Documents

| Phase | Document |
|---|---|
| 1. Project Planning and Management | [PDF](docs/01_Project_Planning_and_Management.pdf) · [Word](docs/01_Project_Planning_and_Management.docx) |
| 2. Literature Review | [PDF](docs/02_Literature_Review.pdf) · [Word](docs/02_Literature_Review.docx) |
| 3. Requirements Gathering | [PDF](docs/03_Requirements_Gathering.pdf) · [Word](docs/03_Requirements_Gathering.docx) |
| 4. System Analysis and Design | [PDF](docs/04_System_Analysis_and_Design.pdf) · [Word](docs/04_System_Analysis_and_Design.docx) |
| 5. Implementation (due 30 Nov 2026) | [Source code](source/) · [Development repository](https://github.com/mahmoud-nadeem/netlift) |
| 6. Final Report, Testing and User Manual | [PDF](docs/06_Final_Report_Testing_and_User_Manual.pdf) · [Word](docs/06_Final_Report_Testing_and_User_Manual.docx) · [Infographic](docs/NetLift-Infographic.png) · [Presentation PDF](docs/06_Presentation.pdf) · [PowerPoint](docs/06_Presentation.pptx) |

Development repository: [mahmoud-nadeem/netlift](https://github.com/mahmoud-nadeem/netlift).

**The locked test split is opened once, on Sun 6 Dec 2026 (T70). Its result will be added here as
a separate, dated addendum; the documents submitted on 5 Dec are not changed.** Until then every
reported result is on the validation split.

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

This is the complete submission for phases 1 to 6, as of 5 Dec 2026.
