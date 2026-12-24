# AI Lead Hunter — Experimental Prospect Research & Sales Enablement

An experimental, local-first Python prototype for organizing prospect research, checking public websites, applying heuristic qualification, generating scripted demo previews and assumption-based ROI scenarios, and preparing human-reviewed outreach drafts. It is a workbench—not yet a reliable autonomous live lead-discovery or production sales system.

> **Privacy warning — do not share the live dashboard yet:** the current static Pages exporter reads operational lead, evidence, activity, and outreach records and embeds them in a public snapshot. This can expose real prospect and contact information. The public export must be replaced with an allowlisted synthetic-only dataset and scanned before the dashboard is promoted. Do not add private prospect data, personal contact details, or outreach content to public artifacts.

## What it does

```
Research Inbox → Ingest (dedup) → Verify (live HTTP) → Audit → Score → Demo/Calculator → Outreach
                                                                  ↓
                                                         Pipeline Board (Kanban)
```

## Quick start

```bash
cd ~/ai-lead-hunter
python engine.py status          # health check + counts
python engine.py leads           # list all leads with scores
python engine.py research        # show research inbox
```

### Full pipeline (per lead)

```bash
python engine.py verify-all      # check all websites live (HTTP 200)
python engine.py audit LH-0001   # audit + score a lead
python engine.py demo-live LH-0001    # build interactive demo
python engine.py calculator-live LH-0001  # build ROI calculator
python engine.py outreach LH-0001     # draft personalized outreach
```

### Lifecycle (close the loop)

```bash
python engine.py sent O-0001            # mark outreach as sent
python engine.py reply O-0001 "..."    # log a reply
python engine.py won O-0001            # mark deal won
python engine.py lost O-0001           # mark deal lost
```

### Dashboard

**Local dashboard (operational):**
```bash
python dashboard.py          # opens http://localhost:8765
# Or double-click START-DASHBOARD.bat (Windows)
```

**Public Pages status:** the current Pages exporter publishes a snapshot derived from operational data. Treat the deployed dashboard as unsafe to share until P0 privacy work is complete. The roadmap requires synthetic-only public fixtures, an export allowlist, and a failing privacy scan before deployment. Do not use the public dashboard as a portfolio demo in its current state.

## Architecture

```
data/
  leads/        JSON records (LH-0001..NNNN.json) — canonical
  evidence/     JSON records (E-0001..NNNN.json) — append-only
  activity/     JSON records (A-0001..NNNN.json) — append-only log
  outreach/     JSON records (O-0001..NNNN.json) — drafts, pending_approval
  research/     findings.json — research inbox (before ingest)
  schemas/      4 JSON schemas (lead, evidence, activity, outreach)

artifacts/
  demos-live/       standalone interactive HTML demos (per lead)
  calculators-live/ standalone ROI calculator HTML (per lead)
  demos/            legacy markdown demo specs

scripts/
  enrich_research_leads.py   attach pain signals + offer surfaces to research leads
  rewrite_outreach.py        personalize outreach from verified evidence
  inject_outreach_links.py   inject demo/calc HTML paths into drafts
  add_calc_links.py          add calculator links to outreach drafts
  fix_calculator_button.py   ensure exactly one calculator-live button in UI

templates/
  demo_template.html         interactive demo template
  calculator_template.html   interactive ROI calculator template

engine.py            CLI orchestrator (discover, research, ingest, verify, audit, score,
                     demo, demo-live, calculator-live, outreach, sent, reply, won, lost, validate, status, leads)
dashboard.py         zero-dependency local web server (port 8765)
ui.html              dashboard UI (output-context security review required)
START-DASHBOARD.bat  Windows double-click launcher
.github/workflows/ci.yml  GitHub Actions CI (status + pytest on push/PR)
tests/test_core.py   27 acceptance tests
tests/test_v2.py     v2 architecture tests (research inbox, dedup, verify, idempotency)
```

## Key features

- **Research inbox** — `data/research/findings.json` accepts findings for ingest; current discovery includes seeded/manual inputs and is not yet a dependable live search integration
- **Website verification** — `verify` performs HTTP checks and extracts page details; outbound URL security needs hardening before untrusted URLs are safe
- **Heuristic scoring** — a simple rules-based score uses pain-signal counts, offer/contact availability, and niche bonuses; it is not a calibrated conversion predictor
- **Lifecycle** — records track stages from discovery and audit through outreach and won/lost outcomes
- **Scripted demos** — standalone HTML walkthrough previews, not live AI agents
- **ROI scenarios** — assumption-driven calculators; current formulas need conservative conversion, margin, recovery, and cost modelling
- **Human approval** — outreach drafts are prepared for review; no automatic sending
- **Structured records** — JSON files and schemas provide a useful prototype data model; stronger transactional integrity and schema validation are roadmap items
- **CI** — GitHub Actions runs basic status/tests; security, privacy, and end-to-end quality gates remain to be added

## Adding a lead

1. Research a real business (web_search), find its website
2. Add to `data/research/findings.json`
3. `python engine.py ingest` (dedups, converts to lead, logs activity)
4. `python engine.py verify <lead_id>` (live HTTP check + contact extraction)
5. `python engine.py audit <lead_id>` (audit + score + qualify if score >= 70)
6. `python engine.py demo-live <lead_id>` (build interactive demo)
7. `python engine.py calculator-live <lead_id>` (build ROI calculator)
8. `python engine.py outreach <lead_id>` (draft personalized outreach)

## Current state and evidence

The README previously recorded a repository snapshot dated 2026-09-12: 31 lead records, 413 evidence records, 31 generated demo artifacts, and 41 tests reported as passing. These are historical repository counts—not live discovery results, independently verified research quality, customer outcomes, or revenue metrics. Other documentation contains inconsistent test counts; rerun `pytest -q` and reconcile the docs before publishing a current test claim.

The latest source-level review rates the project as a promising prototype, not production-ready. The main gaps are privacy-safe public deployment, real provider-backed discovery, source-grounded research, explainable scoring, defensible ROI calculations, outbound URL security, template safety, data integrity, and end-to-end testing.

## Documentation

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — 5-min tour of the data
  flow, lifecycle, source-of-truth hierarchy, and design principles.
- [`docs/HOW_TO_ADD_A_LEAD.md`](docs/HOW_TO_ADD_A_LEAD.md) — manual for
  adding a new lead, including the A+ business profile template and the
  outreach personalization checklist.
- [`docs/DECISIONS.md`](docs/DECISIONS.md) — decision log and engineering lessons.
- [`docs/ROADMAP_9_OF_10.md`](docs/ROADMAP_9_OF_10.md) — comprehensive P0–P9 plan, acceptance criteria, release gates, milestones, and evidence required before claiming a 9/10 standard.
- [`HANDBACK.md`](HANDBACK.md) — end-of-session state snapshot.

## Repositories

- Code and engineering roadmap: https://github.com/FahadIbrahim93/ai-lead-hunter
- Local dashboard: http://localhost:8765 (when the server is running)
- Portfolio case study: https://fahadibrahim93.github.io/case-study-ai-lead-hunter.html

## Rules

- Nothing gets sent automatically — only drafts, you pull the trigger
- No API keys or credentials in the codebase
- Operational prospect data must remain private and must not be committed to public demo artifacts
- Human approval gate: no external outreach leaves the system without a human-approved outreach record
