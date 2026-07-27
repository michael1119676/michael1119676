# Jae-Wook Lee

Data Science undergraduate at Hanyang University building machine-learning systems and full-stack products with reproducible evaluation, explicit safety boundaries, and production-minded engineering.

I am especially interested in recommender systems, machine-learning systems, data mining, and reliable AI applications.

## Selected work

### [Fitness AI](https://github.com/michael1119676/fitness-ai)

A deployed, constraint-aware fitness planner that keeps probabilistic AI decisions behind deterministic exercise selection and validation.

- structured OpenAI decisions with authenticated, rate-limited, size-bounded API routes;
- deterministic planning, constraint validation, and a local fallback;
- 21 core scenarios plus a checked-in 10-scenario evaluation;
- 0/10 detected constraint-violation scenarios, 10/10 valid plans, and 9/9 successful fallbacks on the documented synthetic harness;
- [live demo](https://pitness-ai.vercel.app).

### [Seoul Bike Demand Forecasting](https://github.com/michael1119676/Seoul-Bike-Demand-Forecasting-Using-Two-Track-LightGBM)

A reproducible station-hour forecasting pipeline with separate LightGBM rental and return models, strict lag construction, chronological evaluation, and same-split baselines.

- evaluated on 2,001,000 real April 2026 station-hour test rows;
- MAE improvements of 19.66% for rentals, 19.75% for returns, and 6.22% for net flow over the strongest tested baseline;
- committed metrics, audits, ablations, error analysis, figures, fixture tests, and CI;
- raw data, model binaries, and predictions intentionally excluded.

### Student Portal — private production project

A full-stack student analytics and operations portal for reports, question-level statistics, feedback, notifications, rewards, inventory, and delivery workflows.

- Next.js and Supabase architecture with 45 application routes;
- signed minimal sessions, per-request database role checks, same-origin mutation guards, durable login lockout, and bounded uploads;
- 8 Vitest files / 18 tests, 2 Playwright smoke tests, production build, and CI;
- deterministic synthetic fixtures, current-tree and full-history privacy audits, and documented incident response.

The repository remains private because it supports a real deployment and is governed as an operational student-data system. Reviewer access can be provided when appropriate.

## How I work

- Make evaluation protocols and limitations part of the repository, not an afterthought.
- Separate probabilistic model output from deterministic policy and validation where failures matter.
- Treat privacy, authentication, failure modes, deployment, and reproducibility as product requirements.
- Prefer evidence-backed claims: committed results, executable tests, CI, and explicit data provenance.

## Technical focus

`Python` · `TypeScript` · `Next.js` · `React` · `Supabase/PostgreSQL` · `LightGBM` · `OpenAI API` · `Playwright` · `GitHub Actions`
