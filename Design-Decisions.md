# Design Decisions

The reasoning behind the choices that aren't obvious from reading the code.

## Why is the taxonomy a YAML file, not Python code?

Because the alternative — categories as hardcoded strings/enums in classifier code — makes every taxonomy change a deployment. A support ops team adds and retires "kinds of issue" far more often than an engineering team wants to ship code. `src/taxonomy.yaml` is the single source of truth: `category_id`, `name`, `group`, `description`, `example_phrases`, `status` (active/deprecated), `created_at`, `deprecated_at`, `replaced_by`, and `taxonomy_version`. Every classified ticket records which `taxonomy_version` was active at classification time, so a taxonomy edit can never silently reclassify old reports out from under a trend analysis.

## Does MECE (Mutually Exclusive, Collectively Exhaustive) apply to this taxonomy?

Partly, and deliberately not fully. **Collectively Exhaustive** is satisfied structurally: the `GEN-OTHER` catch-all guarantees every ticket has a home. **Mutually Exclusive** is treated as an aspiration the taxonomy authors should aim for, not a property the classifier can assume. The synthetic dataset deliberately injects two kinds of ME violations:

- **Ambiguous cases** — the opening message genuinely blends language from two categories (e.g. "wrong item, want a refund" touches both `PRD-002` and `RET-002`)
- **Drift cases** — the subject/first message implies one category, but the full conversation reveals the ticket is really about something else entirely

These exist because real support tickets routinely violate strict mutual exclusivity — a taxonomy that assumed perfect MECE would produce a dishonest evaluation. The `deprecated_at`/`replaced_by`/`taxonomy_version` fields are the taxonomy's maintenance mechanism for the moment two categories are found to overlap enough that ops decides to merge or split them — i.e. the mechanism for *repairing* ME violations as the business's understanding of its own contact reasons evolves.

## Why classify every ticket twice (triage + final)?

Because in real support workflows, an email subject or opening message frequently doesn't match what the ticket is actually about once the full thread plays out — a "my order is late" subject that turns into a refund dispute, for instance. Classifying only once (at either point) would miss that. Classifying twice and treating the *disagreement* between the two as a first-class metric — not as two independent accuracy numbers — is what actually surfaces this pattern. That disagreement rate is one of the dashboard's three headline KPIs ("pipeline health"), and the drill-down shows exactly which category pairs disagree most often.

## Why does the hybrid router exist, and why is it the recommended default over the more accurate options?

Because a trained classifier's prediction is structurally incapable of naming a category it never saw during training — its output is always an argmax over its known classes. When a brand-new category is added to the taxonomy, a trained model (TF-IDF+LogisticRegression, or embeddings+LogisticRegression) will confidently misfile it into the nearest known category instead of flagging uncertainty — the new-category test showed exactly 0% accuracy for both trained approaches, not "low," zero. The `EmbeddingCentroid` approach doesn't have this problem: it only needs the taxonomy's description text for a category, not training examples, so it recognises a brand-new category the moment it's added — 100% accuracy on the same test.

The hybrid router (`src/classifier_router.py`) combines both: it routes to the trained classifier when the centroid's prediction names a category the trained model knows about (more accurate there), and falls back to the centroid's prediction when it names something outside the trained model's known classes (the only way to get new-category coverage at all). The routing rule is deterministic — based on whether the category is *known*, never on confidence — because there is no confidence signal that reliably indicates "this is probably a new category" from the trained model's side.

## Why is Gemini gated behind `USE_LLM_CLASSIFIER`, checked in two places?

`src/gemini_classifier.py`'s `GeminiClassifier.__init__` raises immediately if `USE_LLM_CLASSIFIER` isn't set to `true`, before any network call — so nobody who clones this repo and runs a notebook accidentally triggers Vertex AI spend. `notebooks/04_gemini_evaluation.ipynb` has its own separate `assert` on the same variable as a second, notebook-level gate, deliberately redundant with the class-level one — the notebook is the thing most likely to get re-run casually, so it gets its own explicit stop sign.

## Why does Gemini disable "thinking" (`thinking_budget=0`)?

Gemini 2.5's default reasoning mode adds hidden "thinking" tokens that are billed as output — a trivial test call went from 6 total tokens to 35 with thinking enabled, for identical output. This is a simple structured classification task, not one that benefits from extended reasoning, so disabling it is a straightforward cost optimisation with no accuracy cost (confirmed against the held-out set).

## Why does the dashboard only show the router's predictions, not Gemini's?

Because the router is the recommended production default (see above) — the dashboard's job is to reflect what a team would actually run day to day, not every experiment. The router-vs-Gemini comparison is a deliberate, separate output (the evaluation notebook, `outputs/classifier_comparison_summary.csv`, and the detailed predictions CSV) rather than a dashboard toggle, so the dashboard stays focused on its three headline questions instead of becoming a model-comparison tool. The live Cloud Run pipeline (Path B) *does* write both predictions per ticket to BigQuery — that data exists and is queryable, it's just not surfaced in the Streamlit app itself.

## Why does the dashboard colour by taxonomy *group* (7 hues) instead of all 26 categories?

Tried and rejected: a distinct hue per category, at 26 categories, stops being readable at a glance — thin, hard-to-distinguish colours that undermine the "answer a question in under 5 seconds" design goal. Colouring by the 7 groups instead gives a consistent, learnable colour meaning across every chart, with individual categories distinguished by their text label rather than a 27th shade of a similar hue.
