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

## Phase 5: the source snapshot

`source/` is a snapshot of the development repository,
[mahmoud-nadeem/netlift](https://github.com/mahmoud-nadeem/netlift), taken on 1 Dec 2026: `main`
at `1a63079`, with three pull requests that were still in review merged locally, in this order:

- [#122](https://github.com/mahmoud-nadeem/netlift/pull/122): T57, the uplift-model search, the
  champion and the champion–challenger table (`e12ae5e`, with `main` merged in);
- [#131](https://github.com/mahmoud-nadeem/netlift/pull/131): T55/T59, the decision layer, the
  scoring service against the champion, and Docker Compose (`a04b0f4`);
- [#133](https://github.com/mahmoud-nadeem/netlift/pull/133): T67, the README (`76f0328`).

The five CI checks pass on the merged snapshot (612 tests).

Still in review in the development repository:

- #122, #131 and #133, above;
- [#135](https://github.com/mahmoud-nadeem/netlift/pull/135): T44, the K1 comparison (not in the
  snapshot: its numbers predate the tie-aware uplift@k fix);
- [#136](https://github.com/mahmoud-nadeem/netlift/pull/136): T70, the procedure for opening the
  locked test split (not in the snapshot).

The snapshot holds code, configuration, tests, documents and reports only. It holds no data, no
trained model, no MLflow store and no archives. One change from the source: the output of the
Hillstrom notebook's `head()` cell is cleared, because it shows dataset rows. The datasets are
downloaded with `src/netlift/data/download.py` (see `source/README.md`).

The documents and source code for the later phases are added here according to the DEPI schedule.
