- 👋 Hi, I’m @An8roK (Anirudh Venkatesh(
- 👀 I’m interested Datascience.
- 🌱 I’m currently learning Python and JS. I'm proficient in SQL
- 💞️ I’m looking to collaborate on Data Science projects
- 📫 Reach me @An8roK in Discord


**Product & Solutions Architecture · Quantitative Finance · Production Data & ML Systems**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anirudh-venkatesh-a11b3271/)
[![Behance](https://img.shields.io/badge/Behance-1769FF?style=flat-square&logo=behance&logoColor=white)](https://www.behance.net/An8roK)
[![Live Apps](https://img.shields.io/badge/Google_Cloud_Run-4_Live_Systems-4285F4?style=flat-square&logo=googlecloud&logoColor=white)](#production-systems--live-on-google-cloud-run)

Enterprise product owner, functional consultant, and solutions builder with 6+ years across CRM, ERP, banking/credit unions, and order management systems (`MBA, XLRI` · `Passed CFA Level III Exam` · `B.Arch`). I build financial, macroeconomic, and spatial decision engines from first principles—pairing leakage-free statistical modeling with lean, production cloud deployments.

---

## Production Systems — Live on Google Cloud Run

| System | Access | Core Architecture & Modeling | Verified Proof Points |
| :--- | :--- | :--- | :--- |
| **Global Macro Recession Predictor** | [Live App](https://macro-recession-predictor-371024701820.us-west1.run.app)<br>[Repository](https://github.com/An8roK/macro-recession-predictor) | Automated weekly `Cloud Scheduler → Cloud Run Job → BigQuery` ETL across FRED, BIS, and OECD SDMX covering 6 regions (`GLOBAL`, `US`, `EU`, `JP`, `CN`, `IN`) and 5 horizons (`0M–18M`). | Zero-leakage expanding walk-forward CV with publication-lag & GDP-settlement embargoes; **0.91–0.94** US 0M OOS ROC-AUC; causal handling of live macro series gaps. |
| **Corporate Credit Shadow-Rating Workbench** | [Live App](https://credit-rating-workbench-371024701820.us-west1.run.app)<br>[Repository](https://github.com/An8roK/credit-rating-workbench) | 18-notch ordinal credit scorecard (`OrdinalLogistic` + `HistGradientBoosting`), strict OOF Rating-Gap Screener, and coherent balance-sheet stress-test simulator across `1,224` NSE-listed corporates. | Negative-denominator-proof implied debt reconstruction; **1.52–1.56** Notch MAE, **0.80–0.82** QWK, **0.91–0.93** IG ROC-AUC holding out-of-sector (`GroupKFold`); `0.23s` cold load on `512Mi`. |
| **Biomechanical Football Advantage Engine** | [Live App](https://football-advantage-engine-371024701820.us-west1.run.app)<br>[Repository](https://github.com/An8roK/football-advantage-engine) | Dual-mode `10 Hz` Interactive Match Engine + constant-memory `25 FPS` SkillCorner 3D Body Pose & `10 FPS` Tracking pipeline computing anisotropic control, Delaunay defensive matrix (`λ₂`, `HΔ`), and 3-way `ΔC` decomposition. | `98.9%` 3D-pose coverage (`4,020` events, `3.97 MB` artifacts, `0.43s` load); beats isotropic Pitch Control by **+0.121 AUC** on line-break passes & **+0.092 AUC** on pass completion. |
| **Multi-Asset Portfolio Optimizer** | [Live App](https://portfolio-optimizer-371024701820.us-west1.run.app)<br>[Repository](https://github.com/An8roK/portfolio-optimizer) | IPS-style asset allocation workbench featuring constrained `SLSQP` optimization, Monte Carlo efficient frontier simulation, and historical regime sensitivity backtesting. | Stateless on-demand Cloud Run service computing Sharpe, Sortino, Max Drawdown, SPY Beta, and 95% historical `VaR` / `CVaR` in memory. |

---

## Engineering & Modeling Principles

* **Zero Leakage by Construction:** Strict walk-forward embargoes, publication-lag shifts, fold-isolated scalers/peer medians, and 100% out-of-fold scoring before any performance metric or screener flag is reported.
* **First-Principles Domain Math:** Accounting identities (recovering positive implied debt on negative-equity balance sheets) and biomechanics (verified 3D hip-facing vectors, stance-foot penalties, and Delaunay cover matrices) over black-box feature dumps.
* **Honest Calibration Over Cherry-Picking:** Every live workbench ships with a dedicated Validation & Audit tab surfacing Brier Scores, out-of-sector generalization, and finite-sample failure modes alongside wins.
* **Lean Production Footprint:** All four services run on `python:3.14-slim` Google Cloud Run containers (`512Mi–1Gi` RAM, scale-to-zero), backed by automated invariant verification suites (`tests/verify_pipeline.py`) and standardized via [`antigravity-template`](https://github.com/An8roK/antigravity-template).

---

## Stack & Credentials

| Focus | Tools & Qualifications |
| :--- | :--- |
| **Languages & Analytics** | Python (`pandas`, `numpy`, `scipy`, `scikit-learn`, `pyarrow`), SQL (`PostgreSQL`, `BigQuery`), R |
| **Product & Visualization** | Streamlit, Plotly, Power BI |
| **Cloud & Engineering** | Google Cloud (`Cloud Run`, `Cloud Run Jobs`, `BigQuery`, `Cloud Scheduler`, `Secret Manager`), Docker, Git/GitHub |
| **Domain & Credentials** | MBA (XLRI Jamshedpur) · Passed CFA Level III Exam · B.Arch · Creatio CRM & Microsoft Dynamics 365 ERP Certifications |
