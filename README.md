# Anirudh Venkatesh

**Product & Solutions Architecture · Quantitative Finance · Production Data & ML Systems**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anirudh-venkatesh-a11b3271/)
[![Behance](https://img.shields.io/badge/Behance-1769FF?style=flat-square&logo=behance&logoColor=white)](https://www.behance.net/An8roK)
[![Live Apps](https://img.shields.io/badge/Google_Cloud_Run-5_Live_Systems-4285F4?style=flat-square&logo=googlecloud&logoColor=white)](#flagship-architecture--gcp-hub-and-spoke-quantitative-investment-lakehouse)

Enterprise product owner, functional consultant, and solutions builder with 6+ years across CRM, ERP, banking/credit unions, and order management systems (`MBA, XLRI` · `Passed CFA Level III Exam` · `B.Arch`). I build financial, macroeconomic, and spatial decision engines from first principles—pairing leakage-free statistical modeling with lean, production cloud deployments.

---

## Flagship Architecture — GCP Hub-and-Spoke Quantitative Investment Lakehouse

A live 4-repository cloud-native investment platform on **Google Cloud Run (`us-west1`)**, **BigQuery (`US`)**, and **Cloud SQL PostgreSQL 16**. Three automated weekly signal-producer spokes publish typed Gold BigQuery contracts (`signals_macro`, `signals_equity`, `signals_credit`, `signals_market`) into a decoupled **Central Hub** (`portfolio-optimizer` `v1.0.1`).

### Central Hub: [Institutional Portfolio Optimizer Hub (`v1.0.1`)](https://portfolio-optimizer-371024701820.us-west1.run.app) · [Repository](https://github.com/An8roK/portfolio-optimizer)
* **Stage 1 — IPS Studio (`/`):** PostgreSQL-backed RRTTLLU policy intake, 7 pre-seeded institutional personas, 7-rule policy conflict audit, 5-stage **Subtractive Universe Funnel** (`220 bus assets → active Core ETFs + Satellites`), horizon Risk Glidepath, Goal-Funding Monte Carlo, and corridor drift rebalancing.
* **Stage 2 — 4-Spoke BigQuery Signal Bus (`/signals`):** Read-only glass-box telemetry across all 4 Gold datasets with live freshness/DQ monitoring and client-mandate filtering.
* **Stage 3 — 6-Method `cvxpy` Multi-Solver & BL Bridge (`/optimizer`):** Transparent `Reverse MVO (Pi) → 4-Spoke Signal Views → Black-Litterman Posterior (mu_BL)` engine (`CLARABEL` + Ledoit-Wolf shrinkage) with a 6-method **Solver Horse Race** (`BL-MVO`, `Classic MVO`, `GMV`, `Risk Parity`, `HRP`, `Reverse MVO`), friction-aware trade sheet, and PM Discretionary Override governance.
* **Stage 4 — Decision Ledger & Causal Walk-Forward Replay (`/ledger`):** Immutable Cloud SQL Decision Journal & Paper Trade Blotter, **3-Curve Mark-to-Market Shadow NAV** decomposing `Total Active Alpha = System Signal Alpha + Human Override Alpha`, **Zero-Look-Ahead Causal Walk-Forward Replay** (enforced 30-day macro publication lag), and lightweight pure-`fpdf2` **4-Page Executive Dossier PDFs** (zero Chromium/Kaleido bloat).

### Hub & Spokes Ecosystem (Live on Google Cloud Run)

| Role & System | Access | Gold BigQuery Contract (`an8rok-labs`, `US`) | Core Modeling & Verified Proof Points |
| :--- | :--- | :--- | :--- |
| **Central Hub**<br>**Portfolio Optimizer (`v1.0.1`)** | [Live App](https://portfolio-optimizer-371024701820.us-west1.run.app)<br>[Repository](https://github.com/An8roK/portfolio-optimizer) | Read-only consumer of `signals_macro`, `signals_equity`, `signals_credit`, `signals_market` + 8-table Cloud SQL OLTP (`ips_wealth`) | 4-stage advisory hub: IPS Studio & 220-asset Subtractive Funnel, Cloud SQL Decision Ledger, 3-Curve Shadow NAV, 30d-lagged Causal Walk-Forward Replay, pure-`fpdf2` Executive Dossiers; 43 passing `pytest` checks (0 warnings). |
| **Standalone Quant Engine**<br>Multi-Solver Portfolio Optimizer (Dual-Mode) | [Live Sandbox](https://portfolio-optimizer-371024701820.us-west1.run.app/optimizer)<br>[Solver Library](https://github.com/An8roK/portfolio-optimizer/tree/main/core/solver) | Headless compute library (`core/solver/`) — consumes live `signals_*` Gold contracts in Mandate Mode or arbitrary custom tickers in Freeform Sandbox | Decoupled 6-method optimization kernel (`BL MVO`, `Classic MVO`, `GMV`, `Risk Parity / ERC`, `HRP`, `Reverse MVO`) on `cvxpy` (`CLARABEL`) + Ledoit-Wolf shrinkage; interactive Efficient Frontier, Reverse-MVO equilibrium bridge, 6-Solver Horse Race, and AST-enforced zero-UI purity. |
| **Spoke 1: Macro**<br>**Global Business Cycle & Recession Engine (`v2.1`)** | [Live App](https://macro-cycle-recession-engine-371024701820.us-west1.run.app)<br>[Repository](https://github.com/An8roK/macro-cycle-recession-engine) | `signals_macro.v1_cycle_phase_monthly`<br>`signals_macro.v1_cycle_forecast_monthly` | Strictly causal one-sided Kalman phase, 18M damped-harmonic forecast, and multi-horizon (`Now–18M`) recession risk across 10 economies + `G20`/`G4E`/`GLOBAL_SYNC` (`1970–Present`). |
| **Spoke 2: Equity & ETFs**<br>**Cross-Border Equity Fundamentals Warehouse** | [Live App](https://equity-fundamentals-warehouse-371024701820.us-west1.run.app)<br>[Power BI](https://app.powerbi.com/view?r=eyJrIjoiMjdjNTZkYTUtNTFlOC00MmQ0LWIyZjctOGVkZTMyNzY2MmQ4IiwidCI6ImE3Mzc4Zjk2LTExZjUtNDQwMC04NWI3LTg4MjAzNmEwN2E4NiJ9)<br>[Repository](https://github.com/An8roK/equity-fundamentals-warehouse) | `signals_equity.v1_fundamental_factors`<br>`signals_market.v1_etf_universe`<br>`signals_market.v1_etf_prices_daily` | `$0/mo` 2-layer SEC EDGAR + India `.NS` warehouse (`192` cross-border equities across 11 sectors + `28` Core ETFs with 10Y daily prices), WACC/FCFF/Reverse-DCF, and Value/Quality/FCF factor z-scores. |
| **Spoke 3: Credit**<br>**Corporate Credit Shadow-Rating Workbench** | [Live App](https://credit-rating-workbench-371024701820.us-west1.run.app)<br>[Repository](https://github.com/An8roK/credit-rating-workbench) | `signals_credit.v1_default_risk`<br>`signals_credit.v1_market_spreads` | 18-notch ordinal scorecard (`OrdinalLogistic` + `HistGradientBoosting`), structural Merton/KMV PD, and daily FRED HY/IG OAS regimes; **1.52–1.56** Notch MAE, **0.91–0.93** IG ROC-AUC out-of-sector; `0.23s` cold load on `512Mi`. |

---

## Other Production Systems

| System | Access | Core Architecture & Modeling | Verified Proof Points |
| :--- | :--- | :--- | :--- |
| **Biomechanical Football Advantage Engine** | [Live App](https://football-advantage-engine-371024701820.us-west1.run.app)<br>[Repository](https://github.com/An8roK/football-advantage-engine) | Dual-mode `10 Hz` Interactive Match Engine + constant-memory `25 FPS` SkillCorner 3D Body Pose & `10 FPS` Tracking pipeline computing anisotropic control, Delaunay defensive matrix (`λ₂`, `HΔ`), and 3-way `ΔC` decomposition. | `98.9%` 3D-pose coverage (`4,020` events, `3.97 MB` artifacts, `0.43s` load); beats isotropic Pitch Control by **+0.121 AUC** on line-break passes & **+0.092 AUC** on pass completion. |

---

## Engineering & Modeling Principles

* **Zero Leakage by Construction:** Strict walk-forward embargoes, 30-day macro publication-lag shifts, fold-isolated scalers/peer medians, and 100% out-of-fold scoring before any performance metric or screener flag is reported.
* **First-Principles Domain Math:** Accounting identities (recovering positive implied debt on negative-equity balance sheets), convex Black-Litterman & risk-parity optimization, and biomechanics (verified 3D hip-facing vectors and Delaunay cover matrices) over black-box feature dumps.
* **Honest Calibration Over Cherry-Picking:** Every live workbench ships with dedicated Validation, Governance, and Audit views surfacing Brier Scores, out-of-sector generalization, override attribution, and finite-sample failure modes alongside wins.
* **Lean Production Footprint:** All five services run on `python:3.14-slim` Google Cloud Run containers (`512Mi–1Gi` RAM, scale-to-zero), backed by automated invariant verification suites and standardized via [`antigravity-template`](https://github.com/An8roK/antigravity-template).

---

## Stack & Credentials

| Focus | Tools & Qualifications |
| :--- | :--- |
| **Languages & Quant** | Python (`pandas`, `numpy`, `scipy`, `cvxpy`, `scikit-learn`, `SQLAlchemy`, `pyarrow`), SQL (`PostgreSQL`, `BigQuery`), R |
| **Product & Visualization** | Streamlit, Plotly, Power BI, `fpdf2` |
| **Cloud & Engineering** | Google Cloud (`Cloud Run`, `Cloud Run Jobs`, `BigQuery`, `Cloud SQL`, `Cloud Scheduler`, `Secret Manager`), Docker, Alembic, Git/GitHub |
| **Domain & Credentials** | MBA (XLRI Jamshedpur) · Passed CFA Level III Exam · B.Arch · Creatio CRM & Microsoft Dynamics 365 ERP Certifications |
