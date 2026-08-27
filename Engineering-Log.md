# Engineering Log

The complete, chronological build history of this project, organized into five work packages matching how the work actually happened. This is the detailed version — `docs/engineering_log.md` in the repo carries a shorter summary; this page is the full account, including every bug found, every debugging path that turned out to be a dead end, and why each decision was made.

**Work packages:**
- [WP1 — Taxonomy & Synthetic Dataset](#wp1--taxonomy--synthetic-dataset)
- [WP2 — Classifier Comparison](#wp2--classifier-comparison)
- [WP3 — Dashboard (built twice)](#wp3--dashboard-built-twice)
- [WP4 — Cloud Pipeline & Gemini Integration](#wp4--cloud-pipeline--gemini-integration)
- [WP5 — Documentation & Publishing](#wp5--documentation--publishing)

---

## WP1 — Taxonomy & Synthetic Dataset

**Goal:** a config-driven taxonomy and a realistic-but-synthetic ticket dataset to classify against, with the messiness needed to make the later evaluation honest.

- Scaffolded the repo structure (`notebooks/`, `src/`, `dashboard/`, `infra/`, `docs/`, `images/`, `outputs/`), `.gitignore` with the full secrets/credentials pattern list, `.env.example` (values-free), `.claude/settings.json` with empty commit/PR attribution (no Claude Code trailer anywhere in the repo's history), and a minimally-scoped `requirements.txt`.
- Designed the 26-category taxonomy (`src/taxonomy.yaml`) across 7 groups (Order & shipping, Returns & refunds, Product, Payments & billing, Account, Loyalty, General), each entry carrying `category_id`, `name`, `group`, `description`, `example_phrases`, `status`, `created_at`, `deprecated_at`, `replaced_by`, `taxonomy_version` — deliberately data, not code, so a category can be added without a deployment. Built `src/taxonomy.py` as the loader (`active()`, `get()`, `ids()`).
- Built `src/data_generation.py`: Faker + hand-written templates per category, generating 1,200 tickets with an imbalanced-by-design category distribution (a support queue where some issues are just far more common), plus two deliberate stress-tests:
  - **Drift cases** — the opening message implies one category, but the conversation is grafted to reveal a different one, so the *true final* label differs from what the subject alone implies.
  - **Ambiguous cases** — opener text blended from a curated list of confusable category pairs (e.g. refund status vs. duplicate charge), so the ticket genuinely straddles two categories.
  - A **new-category injection hook** — the generator can introduce a category partway through a run with zero prior examples, needed later for the most important test in the whole project (see WP2).
- Verified by executing the generation notebook end to end (via `nbconvert` in a throwaway venv, a pattern repeated for every notebook run through the whole project): confirmed all 26 categories appear, drift/ambiguous cases are present, and the new-category injection hook works correctly when exercised with a synthetic test category.

---

## WP2 — Classifier Comparison

**Goal:** compare multiple approaches to the actual classification problem, and find the strongest evidence for which one to recommend.

- Built three initial approaches sharing a common `fit`/`predict` interface (`src/classifiers.py`):
  - **TF-IDF + Logistic Regression** — the standard bag-of-words baseline.
  - **Embeddings + nearest centroid** — no training on tickets at all; a category's "vector" is the embedding of its taxonomy description + example phrases (`sentence-transformers`, `all-MiniLM-L6-v2`).
  - **Embeddings + Logistic Regression** — a trained classifier on top of the same embeddings.
- Built the evaluation harness (`src/evaluation.py`): `score()`, `results_table()`, `plot_confusion_matrix()`, `new_category_accuracy()`.
- `notebooks/02_classifier_comparison.ipynb`: trained on `final_text`/`true_category_id_final`, evaluated on both the triage and final stage text, plotted a confusion matrix for the best model, and ran **the new-category test**: injected a synthetic "Express shipping request" category with zero training examples, and measured each approach's accuracy on it from the very first occurrence. Result: both trained approaches scored **exactly 0%** — not low, zero, because a trained classifier's prediction is structurally an argmax over its known classes and can never output something it's never seen. The centroid approach scored **100%**, needing only the taxonomy's description text.
- Mid-phase, the user asked for a fourth approach: a **hybrid router** (`src/classifier_router.py`) combining the trained classifier's accuracy on known categories with the centroid's new-category coverage. The routing rule is deterministic, not confidence-based: if the centroid's prediction names a category the trained model has never seen, trust the centroid; otherwise trust the trained model. Verified it reproduces the TF-IDF classifier's numbers *exactly* on the standard test set (zero degradation) while matching the centroid's 100% on the new-category test — confirming it adds coverage without trading off accuracy.
- The hybrid router became the documented production recommendation, specifically because of the new-category result — a stronger argument than any accuracy percentage on its own.

---

## WP3 — Dashboard (built twice)

**Goal:** a local-first Streamlit dashboard an ops manager could actually use day to day.

### First build

- `src/classification_pipeline.py` (`build_classified_export`): trains the router on the full labeled dataset, predicts a triage category for every ticket and a final category only for closed/solved tickets, computes a `category_disagreement` flag per ticket.
- `notebooks/03_build_classified_export.ipynb` produced `outputs/tickets_classified.csv`.
- Dashboard v1: sidebar filters, a 4-metric KPI row, daily/weekly volume tabs, a category breakdown chart, a week-over-week trend table, and a disagreement section — built and verified working via a live browser preview.

### Scope change and audit

The Phase 4 scope evolved mid-project (both Cloud Run services would run router *and* Gemini, evaluated on identical held-out data) — before touching that, the user asked for an audit of everything built so far against the new scope, and separately, a full design reconsideration of the dashboard (explicitly: minimalist, but never at the cost of interpretability).

**Audit findings:**
1. Phase 2's held-out test set and new-category dataset existed only inside a notebook, recreated by random seed — not a reliable way to guarantee Gemini would be scored on *exactly* the same rows. Fixed by adding two export cells to `notebooks/02_classifier_comparison.ipynb`, producing `outputs/eval_holdout_set.csv` and `outputs/eval_new_category_set.csv`.
2. The router had no single-ticket, build-once service shape needed for a Cloud Run handler (the existing code was batch-oriented). Added `src/predict_service.py` (`TicketClassifierService`) for reuse by both the eventual Cloud Run handler and the ticket simulator's local dry-run mode.
3. Confirmed the dashboard should stay router-only (the production default) — the router-vs-Gemini comparison would live as a separate notebook/CSV artifact, not a dashboard toggle.

**Design pass** (following a two-pass process — design thinking, then a concrete plan, reviewed before building):
- **Pass 1** — named the primary user (a NovaCart ops manager) and the three questions the dashboard must answer in under 5 seconds: what's driving contacts, is anything spiking, is the pipeline healthy.
- **Pass 2** — a colour decision point was surfaced explicitly rather than assumed: colour by the 7 taxonomy *groups* (fixed hex per group) instead of all 26 individual categories, since a 26-colour legend stops being readable — the user confirmed this over the literal alternative. Also agreed: a deliberate type scale, an ASCII wireframe, and one restrained "bold moment" (the KPI row).
- Rebuilt: `dashboard/theme.py` (the shared `GROUP_COLORS` map and CSS injection helpers) and `dashboard/app.py` restructured around the three headline KPIs, one dominant "what's driving contacts" chart, a spike table, and everything else moved into a collapsed drill-down expander.
- Verified live via browser preview again after the rebuild.

---

## WP4 — Cloud Pipeline & Gemini Integration

**Goal:** deploy the recommended approach as a real, briefly-live cloud pipeline, add Gemini as a measured comparison point (not just documented), and account for the real cost.

This was by far the largest and most bug-prone work package — most of the debugging effort in this project happened here.

### 4.1 — Code build (no cost)

- `src/gemini_classifier.py`: zero-shot classifier with the taxonomy embedded directly in the prompt, gated behind `USE_LLM_CLASSIFIER` (raises immediately if unset, before any network call — a deliberate accident-prevention gate), and an `add_category()` method for zero-retrain new-category support, mirroring the centroid classifier's story.
- `notebooks/04_gemini_evaluation.ipynb` built but deliberately left unexecuted, with its own separate `assert` gate on the same environment variable — redundant with the class-level gate on purpose, since a notebook is the artifact most likely to get re-run casually.
- `infra/service/`: `main.py` (Flask handler running both the router and, when enabled, Gemini per request, writing both predictions to BigQuery), `report.py` (the weekly summary query), a `Dockerfile` that pre-bakes the sentence-transformer weights and a training data copy at build time.
- `infra/main.tf` and friends: two Cloud Run services, a BigQuery dataset/table, a Cloud Run Job + Cloud Scheduler trigger for the weekly report, dedicated service accounts (no downloaded key files — Cloud Run uses its own runtime identity).
- `infra/simulate_tickets.py` (dry-run and live modes) and `infra/deploy.sh`/`destroy.sh`.
- Everything above was written and locally sanity-checked (dry-run mode, unit-level tests of the Gemini prompt construction) before any billable command ran.

### 4.2 — Cost estimation, before any spend

A full per-resource cost table was built and shown to the user *before* Stage 1 ran, broken out by stage (infra apply, container build, the Gemini evaluation + live run, capture, teardown) rather than a single lump number — including a correction to one of the user's own assumptions (the deploy script uses local `docker build`, not Cloud Build, so that line item doesn't apply). A tooling check found `gcloud` installed but not on `PATH`, and both `terraform` and `docker` missing entirely — the user installed Docker Desktop themselves; Terraform was installed as a user-local static binary (no Homebrew, no system config changes).

### 4.3 — Stage 1: infra apply

- `terraform init`, API enablement, and the Artifact Registry repo creation went cleanly.
- The first container build silently looked stuck — actually a real failure: Docker Desktop's VM was still booting, and the base image pull hit a `DeadlineExceeded` network timeout. Confirmed via the build log (not visible until the pipe closed, since `tail` without `-f` buffers until EOF) and fixed by simply retrying once Docker's own network connectivity was confirmed.
- The rebuilt image failed to deploy to Cloud Run with a clear error: the image was built **arm64** (Apple Silicon's Docker default) but Cloud Run requires **amd64/linux**. Fixed with `docker build --platform linux/amd64`, and folded into `deploy.sh` so it doesn't recur.
- After that fix, both services deployed and reported `Ready: true` — but **every single external HTTP request to `/healthz` returned a generic Google-branded 404 page**, with zero corresponding server-side logs, across dozens of attempts spanning hours. This became the longest single debugging thread in the project:
  - Ruled out IAM (the `allUsers` invoker binding was present and correct).
  - Ruled out DNS (resolved identically via the system resolver and Google's own `8.8.8.8`, to a legitimate Cloud Run frontend IP).
  - Ruled out local network interference (no proxy configured, confirmed via `scutil --proxy` and env vars).
  - Tried `gcloud run services proxy` (an authenticated, first-party tool) — same 404.
  - Deployed a completely separate control service (`hello-test`, via `gcloud run deploy` directly, Google's official demo image) — it worked **instantly**, ruling out a project-, region-, or network-wide problem.
  - Hypothesized a cold-start race (the app takes ~30s to load its ML model before it's truly ready to serve) and added an explicit HTTP `startup_probe` on `/healthz` in Terraform. Cloud Run's own logs confirmed the probe *succeeded internally* ("STARTUP HTTP probe succeeded after 5 attempts...path /healthz") — yet external requests to that exact path still 404'd. This ruled the race theory out too.
  - Deployed a fresh, never-before-touched service name to rule out any kind of hostname-level caching or poisoning from the earlier failed deploy — still 404'd, ruling that out as well.
  - Finally deployed a trivial custom Flask control image exposing three endpoints: `/healthz`, `/status`, `/ping`. **`/status` and `/ping` returned real 200 JSON instantly. `/healthz` alone consistently 404'd.** This isolated the true root cause: `/healthz` is a path silently reserved by Cloud Run's own platform infrastructure for its internal health-check conventions, and never actually forwarded to the container from external traffic — regardless of internal probe success. Fixed by renaming the app's health endpoint to `/status`.
  - Along the way, the same control-image experimentation surfaced a second, unrelated real bug: Cloud Run's CLI default memory (512MiB) is genuinely insufficient for this image (~600MB baseline usage from torch + sentence-transformers), causing a real OOM crash loop — confirmed directly in Cloud Run's own logs. Terraform's explicit `memory = "1Gi"` was already correct and unaffected by this specific finding, but it's what made the CLI-default control test fail differently.
- After the `/status` fix, redeployed and verified genuinely end to end: `/status` returned real JSON, a real `/classify` call correctly categorised a test ticket, and the row landed correctly in BigQuery.

### 4.4 — Stage 2: the Gemini billable run

- Enabled `USE_LLM_CLASSIFIER=true` on the deployed services and persisted it to `terraform.tfvars`.
- First full evaluation notebook run (1,400 calls) failed immediately: `gemini-2.0-flash-001` doesn't exist on the `global` Vertex AI endpoint for this project (a clean 404 NOT_FOUND). Queried `client.models.list()` to find what's actually available, found `gemini-2.5-flash`, switched to it.
- A quick verification call against the new model revealed a second real cost issue: Gemini 2.5's default "thinking" mode adds hidden reasoning tokens billed as output (a trivial test call went from 6 total tokens to 35 with thinking enabled, for identical output). Disabled via `thinking_config=ThinkingConfig(thinking_budget=0)` — appropriate since this is simple structured classification, not a task needing extended reasoning.
- Second full run (1,400 calls) failed partway through with `429 RESOURCE_EXHAUSTED` — the Free Trial project's real per-minute Vertex AI quota. Fixed with a 2-second pacing delay between requests plus exponential backoff retry (up to 6 attempts) in `gemini_classifier.py`.
- Third full run succeeded: 98.7% final accuracy, 98.3% macro F1, 99.0% triage accuracy — but the new-category test showed **0%**, contradicting the whole point of the test. Investigation found a real bug in the evaluation notebook itself: it never called `gemini.add_category()` before testing on the new-category set, so Gemini genuinely had zero knowledge the new category existed — an incomplete test, not a real finding. Fixed with a targeted follow-up run (800 calls, only the new-category portion, avoiding re-spending on the already-correct holdout results) that called `add_category()` first — result: **100%**, matching the centroid classifier.
- The user then asked to actually see example tickets and specifically questioned whether the 98%+ headline number was too good to be true. A further "detailed predictions" capture (600 more calls) saved every held-out ticket's text, true label, Gemini's prediction, confidence, and reasoning to `outputs/gemini_holdout_detailed_predictions.csv`. This revealed the real story: accuracy drops to **92.5%** on drift cases and **80.0%** on deliberately ambiguous cases (vs. 98.3% overall) — and on inspection, several of the "wrong" predictions on hard cases actually look like label noise in the synthetic drift generator rather than genuine model errors.

### 4.5 — The live simulation

- A small 5-ticket live test against the deployed endpoints failed with a 30-second read timeout — the container now calls Gemini synchronously per request (plus a possible cold start), which the simulator's original timeout didn't account for. Bumped to 90s.
- Retried — got a real 500 error. Root cause: the *deployed container image* still predated the `gemini_classifier.py` fixes above (wrong model, no rate-limit handling). Rebuilt, pushed, redeployed, restored the IAM invoker binding (lost on Terraform's `-replace`, a recurring pattern worth remembering), and re-verified successfully — including catching a genuine drift-case disagreement correctly (ticket 10003: router and Gemini both correctly shifted from `ORD-002` to `GEN-003` between triage and final).
- Given the shared 260€ budget context and the real per-ticket cost already established as trivial, the user chose the full 1,200-ticket run over a smaller sample.
- The full run crashed partway (~180 tickets in) with another 90s `ReadTimeout` — this time because `gemini_classifier`'s own internal retry backoff could take up to ~155 seconds worst-case (5+10+20+40+80s), exceeding even the bumped 90s client timeout during a rate-limit spike. Fixed `simulate_tickets.py` properly this time: per-ticket `try`/`except` (log the failure, keep going, rather than crashing the whole run), a `--start-id` flag to resume without redoing completed work, and a 180s timeout.
- Resumed from the last successfully-processed ticket — and hit a much bigger problem: `final-classifier` started returning repeated `503`s (139 of them). Cloud Run's logs showed the real cause: a genuine OOM crash loop, "Memory limit of 1024 MiB exceeded with ~1030-1120 MiB used." The *same* service configuration that had passed lightweight manual tests fine was now failing under real sustained batch load — longer final-stage text, more TF-IDF vectorizing, sustained genai client overhead. Fixed by raising the limit to 2Gi in Terraform.
- After the memory fix, did a precise gap analysis (cross-referencing BigQuery against the full ticket list in pandas) to find exactly which 141 tickets were missing a final classification, ran a dedicated gap-fill script for just those (0 further failures), and resumed the main run in parallel for the untouched remainder — both completed with the memory fix holding (only 3 more transient errors across ~950 further requests).
- A final completeness check found 3 small remaining gaps, individually retried and confirmed. **Final verified result: 1,200/1,200 triage classifications, 958/958 final classifications, both router and Gemini predictions, every single one landed correctly in BigQuery.**

### 4.6 — Stage 3: capture

- No BigQuery billing export was configured for the project, so real cost figures were pulled directly from the **Cloud Monitoring REST API** instead of estimation: `aiplatform.googleapis.com/publisher/online_serving/token_count` gave exact real input/output token counts (8,168,304 in / 273,047 out) for the full work window; `run.googleapis.com/container/billable_instance_time` gave real Cloud Run compute (26,301 vCPU-seconds total, well inside the free tier); Artifact Registry's own size reporting gave the real image storage figure (6.32GB).
- Triggering the `weekly-report` Cloud Run Job manually failed twice with a `403`: the runtime service account had `bigquery.dataEditor` (sufficient to write rows, which is all the classify handler does) but not `bigquery.jobs.create` (needed to actually *run* a query, which the report does). Fixed by adding `roles/bigquery.jobUser` in Terraform. The third execution succeeded, producing real output — 52 (stage, category) rows including genuine per-category router/Gemini disagreement counts — saved to `docs/weekly_report_sample.txt`.
- Dashboard screenshots: initially and incorrectly claimed it was impossible to save a screenshot as an actual file, since the conversational browser-pane tool can only *display* an image inline, not persist one to disk. The user pushed back directly, citing a prior project where this had clearly been done. The actual answer: script a real headless-browser screenshot with **Playwright**, run via Bash, completely independent of the conversational browser tool — implemented immediately, verified with two real PNG files saved directly into `images/`.

### 4.7 — Stage 4: teardown

- `google_bigquery_table` defaults to `deletion_protection = true` in this provider version — `terraform destroy` would have failed on the table without a separate, deliberate apply setting it to `false` first.
- Full teardown then completed cleanly: 20 resources destroyed. Independently verified via `gcloud run services/jobs list`, `bq ls`, `gcloud artifacts repositories list`, and `gcloud scheduler jobs list` all returning empty, plus `terraform state list` empty.
- **Real total cost for the entire deploy → demo → teardown cycle: ≈$1.41** — pulled from real metrics, not re-estimated.

---

## WP5 — Documentation & Publishing

**Goal:** write documentation that actually explains the project, and publish it properly.

- Wrote `README.md` using a STAR-influenced structure at the user's request (Situation/Task/Action/Result mapped onto problem/what-was-built/how-it-works/results), including an explicit discussion of whether the **MECE principle** (Mutually Exclusive, Collectively Exhaustive) applies to the taxonomy design — a direct question the user asked, answered honestly: Collectively Exhaustive is satisfied structurally (the `GEN-OTHER` catch-all), but Mutually Exclusive is treated as an aspiration, not a guarantee, precisely because the dataset's drift/ambiguous cases exist to stress-test where real tickets violate it.
- No `gh` CLI or local git repository existed for the project at this point. Installed `gh` as a user-local binary (first attempt used a stale version number and the wrong archive format — corrected by querying the GitHub API directly for the real latest release and the correct macOS arm64 asset name). The user completed `gh auth login` interactively, guided step by step (HTTPS protocol, browser-based login flow).
- `git init`, careful review of every staged file before the first commit (excluded a stray Claude Code session-internal lock file, added it to `.gitignore`), first commit and push to a previously-empty GitHub repo — verified the commit carries no Claude Code attribution trailer and the correct author identity.
- GitHub Wiki setup had two separate obstacles: the API-based `has_wiki=true` toggle returned success but silently didn't take effect, requiring the user to flip it manually via the repo's Settings UI; and even once enabled, the wiki's git remote (`<repo>.wiki.git`) doesn't exist until the very first page is created through the web UI — `git clone` failed with "repository not found" until the user created and saved a placeholder page. Once both were done, cloned the wiki repo, replaced the placeholder with five real pages, committed and pushed.
- A follow-up refinement pass added a plain-language metrics glossary to the README's results table (explaining exactly what final/triage accuracy, macro F1, and new-category accuracy mean) and derived real cost-per-ticket figures (≈$0.0005/ticket for Gemini, $0 for the router) from the actual token counts, added to both the README and `docs/cost_breakdown.md`.
- This very page — a substantially expanded rewrite organized into these five work packages — was written after the user pointed out how much more had actually happened than the original short version captured.
