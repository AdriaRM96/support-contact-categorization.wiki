# Production Implementation Plan

**How this page differs from [Roadmap](Roadmap):** that page documents how *this portfolio exercise* was built and how to run it. This page is a forward-looking proposal — if NovaCart's leadership asked "how would you actually take this from prototype to production," this is the plan, using what was genuinely learned building the prototype as evidence, not as a retrospective to summarise.

---

## 1. Project Charter

| | |
|---|---|
| **Problem** | Ops has no real-time, consistent view of *why* customers are contacting support — only inconsistent, after-the-fact agent tagging. |
| **Objective** | Automated, near-real-time categorisation of every support contact, with a taxonomy the business can evolve without engineering involvement. |
| **Success looks like** | An ops manager can answer "what's driving contacts right now, and is it new" in under 5 minutes, any day of the week — not by waiting for a weekly manual tagging report. |
| **In scope** | Two-stage classification (triage + final), a monitoring dashboard, a weekly trend report, a taxonomy governance process. |
| **Out of scope (phase 1)** | Automated ticket routing or auto-response, categorisation in languages beyond the initial pilot market. |
| **Sponsor** | Head of Customer Support (business owner); Engineering Manager (delivery owner). |

---

## 2. Work Breakdown Structure

| Phase | Work Package | Key Deliverable | Owner | Duration |
|---|---|---|---|---|
| **0 — Discovery & Governance** | 0.1 Stakeholder alignment & charter sign-off | Signed charter | Eng Manager + Ops Lead | 1 wk |
| | 0.2 Legal/RGPD review of real ticket data | Data-handling approval | Legal/DPO | 2 wk |
| | 0.3 Procurement & billing setup | Approved cloud account + budget | Eng Manager | 2 wk |
| **1 — Taxonomy & Data Foundation** | 1.1 Taxonomy workshop with ops team | Bottom-up category list from real historical tickets | ML Eng + Ops Lead | 1 wk |
| | 1.2 Taxonomy governance process | Who can add/deprecate a category, and how often it's reviewed | Ops Lead | 1 wk |
| | 1.3 Historical data extraction & labelled sample | Validation dataset | Data Eng | 2 wk |
| **2 — Model Development** | 2.1 Baseline classifiers + hybrid router | Trained, evaluated router | ML Eng | 2 wk |
| | 2.2 New-category stress test | Confirms zero-retrain coverage holds on real data | ML Eng | 1 wk |
| | 2.3 Managed-LLM cost-benefit evaluation | Go/no-go on an LLM escalation path, with real projected cost | ML Eng | 1 wk |
| **3 — Shadow Mode Pilot** | 3.1 Parallel deployment (no live decisions made on model output) | Router running silently alongside current process | Platform Eng | 1 wk |
| | 3.2 Shadow monitoring & agreement tracking | Weekly agreement-rate report vs. human tagging | ML Eng | 6 wk |
| **4 — Production Rollout** | 4.1 Load testing at real expected volume | Confirms the pipeline holds under real traffic, not just manual smoke tests | Platform Eng | 1 wk |
| | 4.2 Go-live | Model output drives the live dashboard | Platform Eng | 3 d |
| | 4.3 Change management & ops training | Team trained, feedback channel open | Ops Lead | 3 wk |
| **5 — Operations** | 5.1 Monitoring, cost tracking, retraining cadence | Steady-state runbook | ML Eng + Platform Eng | ongoing |

---

## 3. Timeline

```mermaid
gantt
    title NovaCart Contact Categorisation — Production Rollout
    dateFormat  YYYY-MM-DD
    axisFormat  %b %d
    section Phase 0 — Discovery & Governance
    Stakeholder alignment & charter    :done, p0a, 2027-01-04, 5d
    Legal/RGPD review                  :p0b, after p0a, 10d
    Procurement & billing setup        :p0c, after p0a, 10d
    section Phase 1 — Taxonomy & Data
    Taxonomy workshop with ops         :p1a, after p0b, 5d
    Taxonomy governance process        :p1b, after p1a, 5d
    Historical data extraction         :p1c, after p0b, 10d
    section Phase 2 — Model Development
    Baseline classifiers + router      :p2a, after p1c, 10d
    New-category stress test           :p2b, after p2a, 5d
    LLM cost-benefit evaluation        :p2c, after p2a, 5d
    section Phase 3 — Shadow Mode
    Parallel deployment                :p3a, after p2b, 5d
    Shadow monitoring period           :p3b, after p3a, 30d
    section Phase 4 — Production Rollout
    Load testing at real volume        :p4a, after p3b, 5d
    Go/No-Go review                    :crit, p4b, after p4a, 2d
    Go-live                            :crit, p4c, after p4b, 3d
    Change management & training       :p4d, after p3a, 15d
    section Phase 5 — Operations
    Monitoring & retraining cadence    :p5a, after p4c, 20d
```

~4.5 months from charter sign-off to go-live. Phase 3 (shadow mode) is deliberately the longest single block — six weeks of silent parallel running before anyone trusts the model's output, not a formality.

---

## 4. RACI

| Phase | Ops Lead (Business Owner) | ML Engineer | Data/Platform Eng | Legal/DPO | Eng Manager |
|---|---|---|---|---|---|
| 0 — Discovery & Governance | A | I | I | R | R |
| 1 — Taxonomy & Data | R | A | C | I | I |
| 2 — Model Development | C | R/A | C | I | I |
| 3 — Shadow Mode Pilot | A | R | R | I | C |
| 4 — Production Rollout | C | C | R | I | A |
| 5 — Operations | C | R | R | I | A |

R = Responsible, A = Accountable, C = Consulted, I = Informed

---

## 5. Risk Register

```mermaid
quadrantChart
    title Risk: probability vs. impact
    x-axis Low Impact --> High Impact
    y-axis Low Probability --> High Probability
    quadrant-1 Critical - mitigate first
    quadrant-2 Monitor closely
    quadrant-3 Low priority
    quadrant-4 Contingency plan
    Team resistance to automation: [0.7, 0.6]
    Taxonomy drift over time: [0.4, 0.75]
    Procurement/billing delays: [0.55, 0.7]
    Real data messier than synthetic: [0.45, 0.55]
    Infra issues only under real load: [0.55, 0.65]
    LLM cost scaling at volume: [0.5, 0.3]
    RGPD/legal block on customer data: [0.8, 0.25]
```

| Risk | Prob. | Impact | Mitigation | Grounded in |
|---|---|---|---|---|
| Team resistance to a system perceived as "replacing" agents | High | High | Involve ops in the taxonomy workshop (1.1) as co-designers, not recipients; frame shadow mode explicitly as "the model doesn't decide anything yet" | Named directly by the user as a real, often-unspoken risk |
| Procurement/billing delays block technical work | High | Med | Start Phase 0.3 in parallel with 0.1, not after — don't let engineering start before the account exists | **This blocked us for real** — the Free Trial account couldn't provision Claude via Marketplace, forcing a same-week pivot to Gemini |
| Taxonomy drifts out of date, categories go stale | High | Med | The governance process (1.2) with a named owner and a review cadence, not just the versioned schema | The taxonomy's `deprecated_at`/`replaced_by`/`taxonomy_version` fields exist for exactly this |
| Real ticket data is messier than the synthetic assumptions | Med | Med | Validate the taxonomy against the real labelled sample (1.3) before finalising it, not after | The dataset deliberately injected drift/ambiguous cases — real data could be worse, not better |
| Infra issues only surface under real production load | Med-High | Med | Load testing (4.1) is a named phase with its own budget and time, not an implicit assumption | The Cloud Run memory/health-check bugs only appeared under `simulate_tickets.py`'s real batch load, never in manual smoke tests |
| LLM cost scales unexpectedly at full volume | Low-Med | Med | Budget projection (Section 6) uses the real measured per-ticket cost, re-validated at each volume milestone | `docs/cost_breakdown.md` — real Cloud Monitoring figures, not vendor estimates |
| RGPD/legal blocks use of real customer message content | Low-Med | High | Legal review (0.2) happens before any real data is touched, not after a working prototype exists | Sidestepped entirely in this exercise via synthetic data — a real deployment can't skip it |

---

## 6. Budget Projection

Annual cost depends on two things this document can't responsibly guess: the company's real contact volume, and the escalation-rate policy (what % of tickets go to Gemini vs. stay on the free router) — that second one is itself a Phase 2.3 design decision, not a fixed constant. What **is** real and defensible is the measured per-ticket rate from `docs/cost_breakdown.md` (actual Cloud Monitoring billing data, not a vendor estimate): **≈$0.0005 per ticket classified through Gemini, $0 through the router.**

Rather than pick one volume and present a single dollar figure, here's the rate applied across bands — find the row closest to NovaCart's real volume once it's known:

| Monthly contact volume | Router only (default) | + 10% Gemini escalation | 100% Gemini, upper bound |
|---|---|---|---|
| 10,000 | $0 | ≈$0.50/mo | ≈$5/mo |
| 50,000 | $0 | ≈$2.50/mo | ≈$25/mo |
| 100,000 | $0 | ≈$5/mo | ≈$50/mo |
| 500,000 | $0 | ≈$25/mo | ≈$250/mo |
| 1,000,000 | $0 | ≈$50/mo | ≈$500/mo |

Even at the top of this table, LLM spend stays trivial — which is itself the point: at this taxonomy size, engineering time to build and maintain the router is the real cost, not token price. **Establishing NovaCart's actual current contact volume (average, peak, seasonality) belongs in Phase 1.3** (historical data extraction) — until that number exists, treat every row above as illustrative, not a budget commitment.

---

## 7. Success Criteria (business-level, not just ML metrics)

- Time to detect a contact-volume anomaly: days → under 4 hours (dashboard-driven, not waiting for manual tagging rollups).
- Triage/final disagreement rate stays within a defined healthy band — a sudden jump is itself an actionable signal, not noise (see [Design Decisions](Design-Decisions)).
- Shadow-mode agreement rate with current human tagging exceeds an agreed threshold for 4 consecutive weeks before go-live — this is the actual go/no-go gate, not a calendar date.
- Zero taxonomy changes requiring a code deployment, twelve months post-launch.

---

## 8. Governance: the Shadow Mode Gate

Phase 3 exists because a model should never go from "built" to "trusted" in one step. During shadow mode, the router classifies every ticket **but makes no live decision** — its output sits next to the current human process, visible only to ops and engineering, for comparison. Production go-live (Phase 4.2) requires:

1. Four consecutive weeks of shadow monitoring completed.
2. Agreement rate with human tagging above the threshold agreed in Section 7.
3. Ops Lead sign-off — a person, not a metric, makes the final call.
4. No unresolved high-severity issue from load testing (4.1).

Any one of these failing delays go-live — it does not fail the project.
