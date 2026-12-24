# AI Lead Hunter — Roadmap to a 9/10 Engineering Standard

Status: Proposed execution plan
Created: 2026-12-24
Target: A defensible, secure, evidence-backed lead-research and sales-enablement system.

> A 9/10 is a quality target, not a guarantee. It must be earned through repeatable acceptance tests, security review, and real-world outcome measurements. A feature checklist or passing unit tests alone cannot establish it.

## 1. Executive decision

Do not add more surface features until the system's claims match its behaviour. First make the existing workflow safe and truthful; then make discovery and research real; then improve qualification, sales assets, and operational reliability.

The target product is an evidence-backed sales intelligence and enablement workbench. It should find relevant businesses through configured sources, verify what it can, distinguish facts from hypotheses, explain why a prospect qualifies, and prepare human-reviewed next steps. It must never imply that an unverified pain point is a confirmed business problem.

## 2. Baseline findings to validate during implementation

The initial source-level review identified these risks. Reproduce each finding with a test or code reference before changing behaviour:

1. Discovery contains seeded/hard-coded prospects and does not yet perform the live search implied by its description.
2. The audit path can reuse existing pain signals or create a manual-review placeholder instead of independently investigating a company.
3. Lead scoring relies on a small set of counts and niche bonuses; it does not adequately weight evidence quality, freshness, buying fit, or uncertainty.
4. The ROI calculator treats missed enquiries multiplied by average customer value as lost value, which can substantially overstate impact.
5. Static export / Pages deployment can publish real prospect, contact, scoring, outreach, and activity data.
6. URL verification needs explicit SSRF controls, redirect validation, DNS/IP checks, and response limits.
7. Template rendering needs context-aware escaping for HTML, JavaScript, and URL contexts.
8. The core engine is highly concentrated; storage writes and schema validation need stronger guarantees.
9. Tests cover useful core behaviour but do not yet demonstrate end-to-end correctness, security, or realistic discovery.
10. Documentation and implementation metrics have drifted and need one authoritative source.

Treat these as audit hypotheses until each is reproduced against the current branch. Do not claim a vulnerability is exploitable without a controlled test.

## 3. Product principles

- Evidence before claims: every company-specific factual claim needs a source URL, retrieval timestamp, source type, and supporting excerpt or structured fact.
- Separate fact, inference, and unknown. Never silently promote an inference to a fact.
- Confidence must derive from evidence quality and agreement, not merely from a record existing.
- Human approval is mandatory for outreach, booking, CRM writes, or contact attempts.
- Real prospect data is private. Public demos use synthetic data only.
- Treat untrusted URLs as hostile input and enforce controlled outbound-fetch rules.
- Record the rules/model version and input evidence IDs behind every score and generated asset.
- Missing data means unknown / needs review, not an invented default.
- Label scripted demos as scripted, estimates as estimates, and prototypes as prototypes.
- Keep business rules testable without network access or filesystem side effects.

## 4. Target architecture

Refactor incrementally; do not perform a risky all-at-once rewrite.

    src/lead_hunter/
      domain/          models.py, enums.py, policies.py
      discovery/       providers/, search.py, normalization.py
      research/        fetch.py, extract.py, evidence.py, company_profile.py
      qualification/   scoring.py, explanations.py
      assets/          outreach.py, demo_builder.py, roi.py
      workflow/        pipeline.py, lifecycle.py, approvals.py
      persistence/     interfaces.py, json_repository.py, migrations.py
      security/        url_policy.py, html_safety.py, secrets.py
      web/             app.py, routes/, templates/
      observability/   logging.py, metrics.py
    tests/
      unit/
      integration/
      security/
      end_to_end/

Use typed domain models and repository interfaces. Keep JSON storage initially if appropriate for a single-user local workflow, but hide it behind an interface so SQLite/PostgreSQL can be introduced without rewriting business logic. Do not introduce distributed services or queues until measured workload requires them.

## 5. Workstreams and acceptance criteria

### P0 — Privacy, security, and safe deployment

Goal: no real prospect data can leak through the public demo or unsafe network requests.

Tasks:
- Audit tracked files, generated artifacts, static exports, GitHub Pages paths, logs, screenshots, and example data for prospect/contact information.
- Remove real prospect records from public artifacts. Use synthetic fixtures with fictional companies and non-routable example contact details.
- Add a public-build allowlist: only explicitly approved assets enter deployment. Never copy the operational data directory wholesale.
- Add a pre-deploy privacy scanner that fails closed on operational paths, email addresses, phone numbers, private notes, outreach bodies, and real lead IDs.
- Review Git history for sensitive information. If secrets or personal data were committed, rotate/revoke where applicable and use an appropriate history-cleanup process; deleting the latest file is insufficient.
- Implement strict outbound URL policy: HTTP/HTTPS only; reject URL credentials; reject localhost, private, loopback, link-local, multicast, reserved, and cloud metadata addresses; validate DNS results; revalidate every redirect; cap redirects, response bytes, content types, and timeouts.
- Prevent DNS rebinding by pinning/validating the resolved destination used for the connection, or use a vetted fetch proxy enforcing this policy.
- Add request rate limits and safe error messages. Never expose stack traces or local file paths in public responses.
- Apply context-aware output encoding. Prefer DOM text APIs; validate URL schemes before creating links; avoid interpolating untrusted data into executable JavaScript.
- Protect state-changing dashboard actions with appropriate authentication/CSRF controls. Bind to loopback by default and document the threat model.
- Add dependency and secret scanning to CI.

Acceptance criteria:
- Public deployment contains synthetic data only; tests prove operational data paths cannot be exported.
- Security tests reject localhost, private IPs, metadata endpoints, unsafe schemes, redirects to private addresses, oversized responses, and invalid content types.
- XSS fixtures render inert in all relevant contexts.
- No unauthenticated state-changing endpoint is exposed beyond the documented local-only threat model.
- Deployment artifact scan passes before publishing.

### P1 — Real discovery and source-backed research

Goal: discover fresh prospects through configured providers and record where every fact came from.

Tasks:
- Define provider interfaces for web search and optional business directories. Keep credentials in environment variables or a secrets manager; never commit them.
- Implement one reliable provider first, with pagination, rate limits, retries/backoff, quotas, and attribution. Add another only after the first has stable tests.
- Separate search-result discovery, company-site fetching, and evidence extraction.
- Normalize domains, canonical URLs, business names, addresses, and duplicate candidates.
- Add crawl boundaries: allowed domains, applicable robots/policy handling, page limits, content-type checks, and respectful request rates.
- Extract structured facts only when supported by the source. Store source URL, page title, observed date, retrieval time, excerpt/hash, extraction method, and parser version.
- Distinguish first-party company statements, third-party directories, job posts, reviews, and unverified search snippets.
- Store source and freshness for contact details; do not infer personal email addresses.
- Give every pain hypothesis provenance, why it is plausible, and what evidence would confirm it.
- Replace audit fallbacks with explicit outcomes: verified finding, plausible hypothesis, insufficient evidence, or fetch failure.
- Retain raw evidence only when lawful and necessary; otherwise retain minimal excerpts and hashes.

Acceptance criteria:
- Live discovery returns fresh provider results, not a seeded list.
- Every company-specific fact has traceable provenance or is explicitly unknown.
- Re-running discovery is idempotent and creates no duplicate businesses.
- Provider failure, rate limiting, malformed results, and empty results are tested.
- UI shows source, date, evidence class, and confidence for every important claim.

### P2 — Explainable qualification and scoring

Goal: rank prospects by evidence-backed commercial fit, not record counts.

Initial scoring dimensions (weights are hypotheses to calibrate against outcomes):
- Evidence quality and freshness: 25%.
- Problem / service fit: 20%.
- Reachability of an appropriate business contact: 15%.
- Estimated operational impact: 15%.
- Buying signals and timing: 15%.
- Delivery feasibility / integration fit: 10%.

Rules:
- Missing evidence lowers confidence; it is never silently scored as positive.
- Hard disqualifiers (wrong geography, closed business, prohibited segment, no plausible fit) override numeric score.
- Display fit score and confidence separately.
- Every score has a human-readable explanation and evidence IDs supporting each dimension.
- Keep scoring deterministic and versioned. LLMs may extract/summarize evidence, but must not silently decide the final score.
- Add manual override with actor, timestamp, reason, and previous value.
- Calibrate weights against labelled outcomes: qualified, meeting booked, proposal, won/lost. Until sufficient data exists, label the score heuristic, not predictive.

Acceptance criteria:
- Unit tests cover each dimension, missing/conflicting/stale evidence, disqualifiers, and boundary values.
- UI explains every score.
- Score changes are reproducible from stored evidence and scoring version.
- Do not claim predictive accuracy without a representative evaluation set.

### P3 — Defensible ROI calculator and commercial claims

Goal: show conservative, transparent scenarios rather than inflated savings.

Model separately:
- monthly enquiries;
- observed response / missed rate;
- conversion rate among recovered enquiries;
- gross revenue per customer;
- contribution margin;
- realistically recoverable share;
- automation coverage and human escalation;
- staff hours actually saved;
- setup, platform, integration, and monthly support costs.

Show low / base / high scenarios and expose all assumptions. Unknown conversion rates must be entered by the user or shown as conservative ranges, never hidden optimistic constants. Separate revenue opportunity, gross profit opportunity, labour savings, and net benefit. State clearly that estimates are not guaranteed results.

Acceptance criteria:
- Formulae are documented and unit-tested.
- Boundary and sensitivity tests exist.
- No claims of zero missed leads, zero staff time, or guaranteed savings without measured evidence.
- Every default assumption is visible and editable.
- Example scenarios are illustrative and use fictional data.

### P4 — Outreach, demos, and real integrations

Goal: create useful, truthful sales assets without pretending a mock is a deployed agent.

Tasks:
- Label current conversation demos as scripted interactive previews.
- Distinguish scripted demos from live AI integrations in UI and portfolio copy.
- Build one narrow real vertical demo end-to-end; recommended first: real-estate enquiry qualification. Use a real model call, constrained prompt, structured-output validation, fallback, and human handoff.
- Treat website content and user messages as untrusted data, never system instructions.
- Never let an LLM send messages or book appointments directly. It prepares an action for human approval.
- Add CRM/calendar adapters behind interfaces. Start with sandbox accounts and record external action IDs.
- Make outreach drafts cite exact prospect evidence. Block unsupported claims and fabricated personalization.
- Provide opt-out and suppression handling; respect provider terms, privacy laws, and applicable anti-spam rules.
- Track delivery/reply outcomes only when integrated and authorized.

Acceptance criteria:
- One real demo completes a defined scenario and demonstrates failure handling, validation, and escalation.
- Scripted and live demos are unmistakably distinguished.
- Every personalized outreach claim maps to evidence.
- No external message is sent without a recorded approval event.
- Integration tests use sandbox accounts and synthetic prospects by default.

### P5 — Data integrity, storage, and migrations

Goal: make records durable, consistent, and auditable.

Tasks:
- Define typed models and use a standards-compliant JSON Schema validator or typed validation library.
- Validate every write, not only selected CLI paths.
- Use atomic writes, safe file permissions, and locking/transactional semantics for concurrent writers.
- Add schema versions and explicit migrations.
- Make evidence append-only through the application API; record correction/supersession events instead of silent edits.
- Do not treat activity chronology as authoritative when linkage or ordering is ambiguous.
- Add consistency checks for lifecycle, outreach status, approvals, and external actions.
- Define backup, restore, retention, and deletion procedures.

Acceptance criteria:
- Crash/interruption tests do not leave corrupt JSON.
- Concurrent updates cannot silently overwrite one another.
- Every record validates against its current schema.
- Migrations work from representative old fixtures.
- Backup/restore and deletion procedures are tested and documented.

### P6 — Architecture, maintainability, and developer experience

Goal: make the codebase easy to understand, change, and extend.

Tasks:
- Extract modules gradually from the monolithic engine, preserving CLI compatibility.
- Keep business logic free of network, filesystem, and UI side effects through dependency injection.
- Add type annotations and meaningful domain types to public functions.
- Establish formatting, lint, and type-check conventions.
- Centralize configuration and validate it at startup.
- Replace broad exception swallowing with typed errors and actionable messages.
- Add structured logs with correlation IDs; redact contact details and secrets.
- Document module boundaries, data flow, threat model, provider contracts, and runbooks.
- Remove dead code, duplicate logic, stale docs, and unsupported claims.

Acceptance criteria:
- A new contributor can run tests from a clean checkout using documented commands.
- Core logic is testable without network access.
- Static analysis runs in CI with no new violations.
- CLI commands retain documented behaviour or have migration notes.

### P7 — Testing, quality gates, and CI/CD

Required test layers:
- Unit: scoring, normalization, validation, ROI maths, state transitions, escaping.
- Integration: provider adapters, repository, dashboard routes, export pipeline.
- Security: SSRF, redirects, XSS, injection, path traversal, secret leakage, access controls.
- End-to-end: discover → research → qualify → generate assets → approve → record outcome.
- Contract: provider response fixtures and schema compatibility.
- Regression: every fixed defect receives a test.

CI gates:
- formatting and lint;
- static typing;
- unit and integration tests;
- security tests;
- dependency vulnerability scan;
- secret scan;
- schema validation;
- public artifact privacy scan;
- reproducible build.

Do not chase a single global coverage percentage. Require meaningful branch coverage for security and financial calculations, and test behaviour rather than implementation details.

Acceptance criteria:
- CI is green on the default branch.
- Every P0/P1 defect has a regression test.
- Deployment is blocked if tests, secret scan, or privacy scan fail.
- Release builds are reproducible and identify their version/commit.

### P8 — UX, accessibility, and observability

Tasks:
- Show verified, inferred, unverified, stale, and failed-to-fetch states clearly.
- Display evidence and score explanations beside recommendations.
- Add loading, empty, partial-failure, and retry states.
- Add keyboard navigation, visible focus, semantic controls, contrast checks, and responsive layouts.
- Require explicit confirmation for destructive and external actions.
- Track discovery yield, fetch success, evidence coverage, duplicate rate, qualified rate, approval rate, reply rate, meeting rate, and conversion rate.
- Track provider cost and latency with budgets and alerts.
- Avoid collecting unnecessary user or prospect data.

Acceptance criteria:
- Core workflows are keyboard accessible and usable on mobile.
- Failed/partial data is never presented as verified success.
- Metrics have explicit definitions and derive from recorded events.

### P9 — Documentation, portfolio, and product truth

Tasks:
- Create one source of truth for version, test count, feature status, and known limitations.
- Remove stale numbers and claims that cannot be reproduced.
- Publish architecture diagram and threat model.
- Provide synthetic sample data and a one-command local demo.
- Mark roadmap items as planned, not implemented.
- Publish screenshots only from synthetic data.
- Explain human approval and current automation limits.
- Keep changelog and release notes.

Acceptance criteria:
- Every public capability claim maps to implemented code and a test/demo.
- No real prospect/contact/outreach data appears in public docs, screenshots, or exports.
- A reviewer can reproduce the demo and test suite from the README.

## 6. Release gates

Do not call the project production-ready until all gates pass:

| Gate | Required evidence |
|---|---|
| Privacy | Public artifact scan passes; synthetic-only public dataset |
| Security | SSRF/XSS/access-control tests pass; dependency and secret scans clean |
| Discovery | Live provider works under quota and failure tests |
| Research | Every factual claim has provenance or is explicitly unknown |
| Scoring | Explainable, versioned, deterministic, tested |
| ROI | Transparent formulas, conservative scenarios, tested assumptions |
| Workflow | End-to-end flow works; external actions require approval |
| Data | Atomic writes, validation, migrations, backup/restore verified |
| Quality | CI green; critical regressions covered |
| Operations | Logs, metrics, quotas, runbooks, recovery process |
| Product truth | Docs and demos accurately describe actual behaviour |

## 7. Suggested delivery sequence

Indicative estimates for one developer familiar with the codebase; these are planning ranges, not promises.

| Milestone | Scope | Effort |
|---|---|---:|
| M0 | Reproduce findings; freeze risky public export | 1–2 days |
| M1 | Privacy cleanup, SSRF/XSS controls, safe deployment | 3–5 days |
| M2 | Real discovery provider and source-backed evidence | 5–8 days |
| M3 | Audit workflow and explainable scoring | 4–6 days |
| M4 | Defensible ROI calculator | 2–3 days |
| M5 | Modular refactor and storage integrity | 5–8 days |
| M6 | Real vertical demo and approval-based integrations | 5–8 days |
| M7 | Tests/CI, accessibility, observability, docs, release gates | 4–7 days |

Indicative total: 29–47 focused working days. This excludes external API approvals, credentials, provider quotas, user testing, and legal review.

## 8. Scorecard: evidence required for 9/10

Do not assign a 9 because roadmap tasks are checked off. Re-score only when evidence exists.

| Dimension | Target evidence |
|---|---|
| Functionality | End-to-end workflow passes on fresh, non-seeded prospects |
| Research quality | High evidence coverage; sampled claims independently verified |
| Scoring | Explanations match evidence; calibration measured on labelled outcomes |
| Security | Threat model tested; no known critical/high unresolved findings |
| Privacy | Public artifacts synthetic-only; retention/deletion controls work |
| Reliability | Failure/retry/idempotency tests pass; no silent data loss |
| Architecture | Clear boundaries; core logic independently testable |
| Maintainability | Static checks, consistent types, low duplication, clear onboarding |
| UX/accessibility | Core flows usable by keyboard/mobile; uncertainty states clear |
| Commercial value | Measured qualified-lead, reply, meeting, and conversion outcomes |
| Documentation | Claims reproducible from current code and release |
| Operations | Monitoring, quotas, backups, recovery and runbooks tested |

A 9/10 overall rating requires no unresolved critical security/privacy issue and no misleading public product claim. Otherwise the overall rating is capped regardless of visual polish or feature count.

## 9. First implementation sprint

Start with small, reviewable pull-request-sized tasks:

1. Public export lockdown: inspect Pages workflow and static exporter; publish only an allowlisted synthetic dataset.
2. Privacy regression tests: seed fake operational records and prove they never appear in public artifacts.
3. URL safety module: test URL parsing, DNS/IP restrictions, redirect revalidation, timeouts, and response limits.
4. Template safety: remove unsafe interpolation and add hostile-input fixtures.
5. Truthful feature labels: update README/dashboard/demo wording so seeded discovery, inferred pain points, and scripted demos are accurately described.
6. Baseline test report: run the full test suite and record exact command, environment, result, and known skips.

Do not combine all six into one enormous commit. Each task needs a focused change and regression tests.

## 10. Definition of done

The roadmap is complete only when:
- all release gates pass;
- independent sample review confirms research claims are grounded;
- public exports contain no operational data;
- a new user can reproduce the workflow from a clean checkout;
- one real vertical use case has been tested with a real operator;
- commercial metrics show whether the workflow creates qualified conversations;
- documentation matches shipped implementation.

Final product positioning: “AI Lead Hunter helps identify and qualify business prospects using traceable public evidence, then prepares human-reviewed automation opportunities and sales assets.” Use stronger claims only after the corresponding capability is implemented and measured.
