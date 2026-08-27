# Roadmap

This page has two parts. **First**, the project build roadmap — the five work packages this project was actually built in, useful as a reusable plan if you wanted to implement something similar yourself. **Second**, the concrete steps to run the *finished* project, in two ways: local-only (no cloud, no cost) and the full cloud deployment.

For the full bug-by-bug detail behind each work package below, see [Engineering Log](Engineering-Log) — this page stays at planning-level detail; that one has the war stories. Looking for the *forward-looking* version of this — how this would actually go to production at a real company — see [Production Implementation Plan](Production-Implementation-Plan) instead.

---

## Part 1 — The build roadmap (work packages)

### WP1 — Taxonomy & Synthetic Dataset

**Objective:** a config-driven category taxonomy and a synthetic-but-realistic ticket dataset to evaluate against.

- Design the taxonomy schema and seed it with real categories, grouped sensibly, versioned from day one.
- Build a dataset generator that produces messy-but-plausible tickets: variable length, typos, and — critically — cases that deliberately stress the taxonomy's weak points (conversations that drift to a different issue than the subject implied, tickets ambiguous between two categories).
- Build a hook to inject a brand-new category partway through generation with zero training examples — this unlocks the single most important test in WP2.

**Key deliverables:** `src/taxonomy.yaml`, `src/taxonomy.py`, `src/data_generation.py`, `notebooks/01_generate_dataset.ipynb`.

### WP2 — Classifier Comparison

**Objective:** compare multiple classification approaches on genuinely comparable footing, and find the strongest evidence for a recommendation — not just an accuracy leaderboard.

- Build each approach behind a common interface so they drop into one evaluation harness.
- Evaluate on both pipeline stages (first-message-only vs. full-thread), not just one.
- Run the new-category test specifically, since accuracy alone can't reveal that a trained classifier is structurally incapable of naming a category it's never seen.
- Combine the strongest properties of two approaches into a router, if the evidence supports it.

**Key deliverables:** `src/classifiers.py`, `src/classifier_router.py`, `src/evaluation.py`, `notebooks/02_classifier_comparison.ipynb`.

### WP3 — Dashboard

**Objective:** a local-first tool the eventual user (an ops manager, not an engineer) could actually use, answering their real questions at a glance.

- Start from the user's actual questions, not from "what data do we have" — name the top 2-3 things they need to know in under 5 seconds, before designing a single chart.
- Build the data export the dashboard needs (predictions per ticket, not just ground truth).
- Design deliberately: a fixed colour system, a type scale, one restrained "bold moment," everything else quiet.
- Revisit and redesign once, if the scope or the audience's needs change — don't be precious about a first version.

**Key deliverables:** `src/classification_pipeline.py`, `src/predict_service.py`, `dashboard/app.py`, `dashboard/theme.py`, `notebooks/03_build_classified_export.ipynb`.

### WP4 — Cloud Pipeline & Managed-LLM Integration

**Objective:** prove the recommended approach (and a managed-LLM alternative) work as a real, deployed pipeline — not just in a notebook — and know exactly what it costs.

- Build everything (classifier service code, infra-as-code, a ticket simulator standing in for a real webhook) before spending anything.
- Estimate cost per resource, before the first billable command, broken out by stage — not a single lump number.
- Deploy in stages with a checkpoint between each, not a single unattended script — infra apply, then the billable LLM step, then capture, then teardown.
- Expect and budget time for infrastructure surprises that only show up under real load (see [Engineering Log](Engineering-Log) — several genuinely non-obvious bugs only appeared once real traffic hit the deployed services, not in earlier manual smoke tests).
- Pull real cost data from the platform's own metrics wherever possible, rather than estimating after the fact.
- Tear down completely, and verify the teardown independently rather than trusting the tool's own success message.

**Key deliverables:** `src/gemini_classifier.py`, `infra/` (Terraform, Cloud Run service code, `simulate_tickets.py`, `deploy.sh`/`destroy.sh`), `notebooks/04_gemini_evaluation.ipynb`, `docs/cost_breakdown.md`.

### WP5 — Documentation & Publishing

**Objective:** documentation that actually explains the project to a stranger, published properly.

- Write for two audiences in one document: a 60-second version for someone deciding whether to keep reading, and enough technical depth that a reviewer isn't left with open questions.
- Answer the "why," not just the "what" — a reader should understand *why* a design choice was made, not just that it was.
- Keep a running log of decisions and bugs *as they happen*, not reconstructed from memory afterward — it's far more accurate and far less work than trying to remember everything at the end.
- Publish properly: real git history, a real wiki, no attribution noise that isn't yours.

**Key deliverables:** `README.md`, this wiki, `docs/engineering_log.md`, `docs/cost_breakdown.md`.

---

## Part 2 — Running the finished project

There are two complete ways to run this project, and they answer different questions. **Path A** proves the classification approach works — no cloud account needed, zero cost, ~10 minutes. **Path B** proves the whole thing works as a real, deployed pipeline — needs a GCP project, costs a small real amount (~$1.50 for a full cycle, see `docs/cost_breakdown.md`), takes 1-2 hours including the live simulation.

Most people should do Path A first, always. Path B is worth doing once, to validate the cloud story end to end, then torn down — it isn't meant to run continuously.

### Path A — Local only (no GCP, zero cost)

**What you get at the end:** a regenerated synthetic dataset, four classifiers trained and compared (including the new-category test), and a working local dashboard.

#### 1. Environment setup

```bash
git clone https://github.com/AdriaRM96/support-contact-categorization.git
cd support-contact-categorization
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

#### 2. Regenerate the dataset (optional — a copy is already committed to `outputs/`)

```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/01_generate_dataset.ipynb
```

This runs `src/data_generation.py`, which templates 1,200 tickets from the taxonomy in `src/taxonomy.yaml`, injecting typos, drift cases, and ambiguous cases. Deterministic given the same seed — the committed `outputs/tickets.csv` and `outputs/conversations.csv` are exactly what this produces.

#### 3. Run the classifier comparison

```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/02_classifier_comparison.ipynb
```

Trains and evaluates TF-IDF+LogisticRegression, embeddings+nearest-centroid, embeddings+LogisticRegression, and the hybrid router. Takes 1-2 minutes on a laptop (the sentence-transformers model downloads once, ~90MB). Includes the new-category test: a fifth category is injected partway through a second dataset with zero training examples, and each approach's accuracy on it is reported — this is the most important result in the whole project (see [Design Decisions](Design-Decisions)).

Results land in `outputs/classifier_comparison_summary.csv`.

#### 4. Build the classified export and launch the dashboard

```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/03_build_classified_export.ipynb
streamlit run dashboard/app.py
```

Opens at `http://localhost:8501`. This is the router-only production data model — three headline questions (what's driving contacts, what's spiking, is the pipeline healthy) with everything else tucked into a drill-down.

**That's the entire local path.** No API keys, no GCP project, no ongoing cost.

### Path B — Full cloud deployment (Gemini + live pipeline)

**What you get at the end:** two live Cloud Run services doing real classification (router + Gemini in parallel), a BigQuery table populated by a simulated live ticket stream, a weekly summary report, and real cost data — then torn down.

**Prerequisites:**
- A GCP project with billing enabled
- `gcloud` CLI installed and authenticated (`gcloud auth login` + `gcloud auth application-default login`)
- Terraform installed
- Docker installed and running (images must be built `--platform linux/amd64`, even on Apple Silicon — see [Engineering Log](Engineering-Log#43--stage-1-infra-apply))

#### 1. Configure

```bash
cp .env.example .env
# fill in GCP_PROJECT_ID, GCP_REGION, BQ_DATASET
```

```bash
cd infra
cp terraform.tfvars.example terraform.tfvars
# fill in real values — gcp_project_id, gcp_region, bq_dataset, container_image
# leave use_llm_classifier = false for now
```

#### 2. Deploy the infrastructure (near-zero cost — idle Cloud Run + empty BigQuery table)

```bash
terraform init
./deploy.sh
```

This enables the required APIs, creates the Artifact Registry repo, builds and pushes the container image, and applies the rest of the Terraform (two Cloud Run services, BigQuery dataset/table, a Cloud Run Job for the weekly report, and a Cloud Scheduler trigger for it). Verify both services are healthy:

```bash
curl <triage-classifier-url>/status
curl <final-classifier-url>/status
```

Both should return `{"status": "ok", ...}` with `"gemini_enabled": false`. **Note:** the health endpoint is `/status`, not `/healthz` — the latter is silently reserved by Cloud Run's own platform infrastructure and never reaches the container; see [Engineering Log](Engineering-Log#43--stage-1-infra-apply) for the full story if you're curious why.

#### 3. Enable Gemini (this is the first step that spends real money)

```bash
terraform apply -var="use_llm_classifier=true"
```

Then, optionally, run the Gemini evaluation notebook to score it on the identical held-out data used for the other classifiers:

```bash
export USE_LLM_CLASSIFIER=true
export GCP_PROJECT_ID=<your-project-id>
jupyter nbconvert --to notebook --execute --inplace notebooks/04_gemini_evaluation.ipynb
```

#### 4. Run the live simulation

`infra/simulate_tickets.py` plays the role of the Zendesk webhook this project doesn't have — it replays the synthetic ticket batch against the deployed endpoints, one ticket at a time, with a delay between each, so it looks like a believable live stream if you're recording a demo.

**Always dry-run first** (classifies locally via the router only, no network calls, no cost):

```bash
cd infra
python simulate_tickets.py --dry-run --limit 5
```

Then a small live test against the real endpoints:

```bash
python simulate_tickets.py --limit 5 --delay 1 \
  --triage-url <triage-classifier-url> \
  --final-url <final-classifier-url>
```

Then the full run (takes 45-90 minutes at a safe pace — Gemini calls are rate-limited on most free-trial quotas):

```bash
python simulate_tickets.py --delay 1.0 \
  --triage-url <triage-classifier-url> \
  --final-url <final-classifier-url>
```

If it's interrupted partway (transient errors are logged, not fatal — the script keeps going), resume from a specific ticket id instead of starting over:

```bash
python simulate_tickets.py --start-id 10500 --delay 1.0 --triage-url ... --final-url ...
```

After a full run, it's worth a quick completeness check against your BigQuery table — cross-reference the ticket count and status against what actually landed, since transient failures (even resilient ones) can leave a handful of gaps. See [Engineering Log](Engineering-Log#45--the-live-simulation) for the exact approach used.

#### 5. Capture

- Trigger the weekly report once manually: `gcloud run jobs execute weekly-report --region=<region> --wait`
- Screenshot the dashboard (`streamlit run dashboard/app.py`, still reads the local router-only export by design — see [Design Decisions](Design-Decisions) for why the dashboard doesn't show Gemini data). If you want real saved screenshot *files* rather than just looking at it, a headless browser script (e.g. Playwright) is the reliable way — see [Engineering Log](Engineering-Log#46--stage-3-capture).
- Pull real cost figures directly from Cloud Monitoring rather than estimating — the exact metric names used are in `docs/cost_breakdown.md`.

#### 6. Tear down — this is not meant to run 24/7

```bash
./destroy.sh
```

If your BigQuery table has any real deletion protection turned on, you may need to disable it first (a deliberate, separate step — see [Engineering Log](Engineering-Log#47--stage-4-teardown)). Independently verify nothing billable remains:

```bash
gcloud run services list --region=<region>
gcloud run jobs list --region=<region>
bq ls --project_id=<your-project-id>
gcloud artifacts repositories list --location=<region>
```

All four should return empty.
