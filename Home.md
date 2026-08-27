# NovaCart Support Contact Categorisation — Wiki

Extended documentation for the [support-contact-categorization](https://github.com/AdriaRM96/support-contact-categorization) repo. The README covers the essentials; this wiki goes deeper on *why* things are built the way they are, *how* to actually run both the local and cloud paths, and the full history of what was tried, broke, and got fixed.

## Pages

- **[Roadmap](Roadmap)** — the work packages this project was actually built in, plus two complete implementation paths (local-only, and the full cloud/Gemini deployment), step by step
- **[Production Implementation Plan](Production-Implementation-Plan)** — a forward-looking proposal: how this would actually go from prototype to production at NovaCart (charter, timeline, RACI, risk register, budget, governance) — different from Roadmap, which documents this portfolio exercise, not a real rollout
- **[Design Decisions](Design-Decisions)** — the *why* behind the taxonomy, the hybrid router, the two-stage disagreement tracking, and the MECE framework discussion
- **[FAQ](FAQ)** — an extensive what/why/how Q&A covering the project end to end
- **[Engineering Log](Engineering-Log)** — chronological record of every notable bug found and decision made while building this

## Quick orientation

If you're here to **run the project**, go straight to [Roadmap](Roadmap).

If you're here to **understand a specific design choice** (why is the taxonomy YAML not Python? why does triage run separately from final classification? what's the hybrid router?), go to [Design Decisions](Design-Decisions) or [FAQ](FAQ).

If you're here because something in the code looks unusual and you want the backstory, check [Engineering Log](Engineering-Log) — most "why is this weird" questions are answered by a bug that was found and fixed in a specific, documented way.
