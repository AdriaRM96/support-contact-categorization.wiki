# Roadmap: Implementing This Project

There are two complete ways to run this project, and they answer different questions. **Path A** proves the classification approach works — no cloud account needed, zero cost, ~10 minutes. **Path B** proves the whole thing works as a real, deployed pipeline — needs a GCP project, costs a small real amount (~$1-2 for a full cycle), takes 1-2 hours including the live simulation.

Most people should do Path A first, always. Path B is worth doing once, to validate the cloud story end to end, then torn down — it isn't meant to run continuously.

---

## Path A — Local only (no GCP, zero cost)

**What you get at the end:** a regenerated synthetic dataset, four classifiers trained and compared (including the new-category test), and a working local dashboard.

### 1. Environment setup

```bash
git clone https://github.com/AdriaRM96/support-contact-categorization.git
cd support-contact-categorization
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Regenerate the dataset (optional — a copy is already committed to `outputs/`)

```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/01_generate_dataset.ipynb
```

This runs `src/data_generation.py`, which templates 1,200 tickets from the taxonomy in `src/taxonomy.yaml`, injecting typos, drift cases, and ambiguous cases. Deterministic given the same seed — the committed `outputs/tickets.csv` and `outputs/conversations.csv` are exactly what this produces.

### 3. Run the classifier comparison

```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/02_classifier_comparison.ipynb
```

Trains and evaluates TF-IDF+LogisticRegression, embeddings+nearest-centroid, embeddings+LogisticRegression, and the hybrid router. Takes 1-2 minutes on a laptop (the sentence-transformers model downloads once, ~90MB). Includes the new-category test: a fifth category is injected partway through a second dataset with zero training examples, and each approach's accuracy on it is reported — this is the most important result in the whole project (see [Design Decisions](Design-Decisions)).

Results land in `outputs/classifier_comparison_summary.csv`.

### 4. Build the classified export and launch the dashboard

```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/03_build_classified_export.ipynb
streamlit run dashboard/app.py
```

Opens at `http://localhost:8501`. This is the router-only production data model — three headline questions (what's driving contacts, what's spiking, is the pipeline healthy) with everything else tucked into a drill-down.

**That's the entire local path.** No API keys, no GCP project, no ongoing cost.

---

## Path B — Full cloud deployment (Gemini + live pipeline)

**What you get at the end:** two live Cloud Run services doing real classification (router + Gemini in parallel), a BigQuery table populated by a simulated live ticket stream, a weekly summary report, and real cost data — then torn down.

**Prerequisites:**
- A GCP project with billing enabled
- `gcloud` CLI installed and authenticated (`gcloud auth login` + `gcloud auth application-default login`)
- Terraform installed
- Docker installed and running (images must be built `--platform linux/amd64`, even on Apple Silicon — see [Engineering Log](Engineering-Log))

### 1. Configure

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

### 2. Deploy the infrastructure (near-zero cost — idle Cloud Run + empty BigQuery table)

```bash
terraform init
./deploy.sh
```

This enables the required APIs, creates the Artifact Registry repo, builds and pushes the container image, and applies the rest of the Terraform (two Cloud Run services, BigQuery dataset/table, a Cloud Run Job for the weekly report, and a Cloud Scheduler trigger for it). Verify both services are healthy:

```bash
curl <triage-classifier-url>/status
curl <final-classifier-url>/status
```

Both should return `{"status": "ok", ...}` with `"gemini_enabled": false`.

### 3. Enable Gemini (this is the first step that spends real money)

```bash
terraform apply -var="use_llm_classifier=true"
```

Then, optionally, run the Gemini evaluation notebook to score it on the identical held-out data used for the other classifiers:

```bash
export USE_LLM_CLASSIFIER=true
export GCP_PROJECT_ID=<your-project-id>
jupyter nbconvert --to notebook --execute --inplace notebooks/04_gemini_evaluation.ipynb
```

### 4. Run the live simulation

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

### 5. Capture

- Trigger the weekly report once manually: `gcloud run jobs execute weekly-report --region=<region> --wait`
- Screenshot the dashboard (`streamlit run dashboard/app.py`, still reads the local router-only export by design — see [Design Decisions](Design-Decisions) for why the dashboard doesn't show Gemini data)
- Pull real cost figures from Cloud Monitoring or GCP Billing Reports — see `docs/cost_breakdown.md` for the exact metric queries used

### 6. Tear down — this is not meant to run 24/7

```bash
./destroy.sh
```

Independently verify nothing billable remains:

```bash
gcloud run services list --region=<region>
gcloud run jobs list --region=<region>
bq ls --project_id=<your-project-id>
gcloud artifacts repositories list --location=<region>
```

All four should return empty.
