# TokenPilot Implementation Plan

## 1. Purpose

This document proposes an implementation sequence for the six-day internship
assignment. It is not an implementation record and does not authorize code,
deployment, paid operations, or package installation.

## 2. Proposed Architecture

**Proposed implementation decision:** use a modular monolith built with Next.js
App Router.

- Server components shall own non-interactive report and layout rendering.
- Client components shall own the interactive workload form and AI review flow.
- Deterministic pricing logic shall live in framework-independent modules.
- Zod schemas shall be shared by server validation and relevant client
  validation.
- Supabase PostgreSQL shall persist reports and leads.
- Resend shall send report emails.
- Recharts shall render the savings contribution chart.

## 3. Module Boundaries

| Area | Responsibility |
|---|---|
| `workloads` | Workload types, validation, provider/model catalogs, form state |
| `ai-intake` | Prompting, provider abstraction, Zod parsing, inferred-field metadata |
| `cost-engine` | Baseline cost, alternatives, caching, batch, routing, discount |
| `pricing` | Manually verified model prices and provider restrictions |
| `reports` | Snapshot creation, report retrieval, public/lead-safe mappings |
| `leads` | Lead validation, persistence, consent, email trigger |
| `email` | Transactional report email composition and delivery |
| `security` | Request limits, rate limiting, body limits, abuse checks |
| `ui/results` | Results rendering and charts |
| `ui/social` | Dynamic Open Graph and Twitter/X metadata |

These boundaries are proposed implementation decisions. Assignment
requirements do not mandate this exact file layout or package structure.

## 4. Proposed Data Model

The following tables are proposed. Final migrations shall be decided during
implementation.

### `workload_reports`

- opaque public ID;
- report snapshot JSON;
- input workload snapshot;
- calculation result snapshot;
- provider pricing snapshot/version;
- quality-tier configuration version;
- creation timestamp.

### `leads`

- report ID;
- email;
- consent indicator;
- source/request metadata needed for abuse review;
- creation timestamp.

Only public report fields shall be returned by public report routes. Lead rows
shall remain private.

## 5. Feature Dependencies

1. Approved pricing and quality configuration precede the cost engine.
2. Workload and AI schemas precede form and extraction UI.
3. Cost-engine fixtures precede result UI.
4. Report snapshot schema precedes lead capture and public URLs.
5. Public report route precedes dynamic social metadata.
6. Security middleware or route guards precede external-facing AI, report, and
   lead endpoints.
7. Test fixtures precede CI thresholds.

## 6. Six-Day Roadmap

### Day 1 — Foundation and workload model

**Assignment outcomes**

- Next.js and TypeScript project foundation.
- Strict workload, pricing, and provider configuration types.
- Manual multi-line workload form.
- Local form persistence.
- Basic validation and accessible error presentation.

**Proposed implementation work**

- Create modular directories.
- Configure linting and test tooling.
- Define initial Zod schemas.
- Confirm provider/model catalog entries only from approved sources.

**Exit criteria**

- The user can add, edit, remove, and reload six or more workload types.
- Invalid inputs cannot reach calculation.

### Day 2 — AI intake and cost engine

**Assignment outcomes**

- Natural-language extraction with Zod validation.
- Inferred-field indicators and user review.
- Manual fallback.
- Baseline, downgrade, caching, batching, routing, and discount calculations.

**Proposed implementation work**

- Add the AI extraction route behind validation and rate limiting.
- Add pure cost-engine functions and fixed-fixture tests.
- Add at least five cost-engine tests and two AI-output validation tests.

**Exit criteria**

- AI extraction is reviewable and does not calculate costs.
- Cost fixtures are reproducible and recommendations are explainable.

### Day 3 — Results and report persistence

**Assignment outcomes**

- Results page with all mandatory metrics.
- Per-workload recommendations.
- Top three model comparisons.
- Savings contribution chart.
- Persistent report snapshot and unique public URL.

**Proposed implementation work**

- Add server report routes and database migrations.
- Separate public report projection from private lead records.
- Add dynamic Open Graph image and Twitter/X metadata.

**Exit criteria**

- A completed calculation creates a persistent report and shareable URL.
- Public report data excludes private lead data.

### Day 4 — Leads, email, and abuse protection

**Assignment outcomes**

- Lead capture after results.
- Transactional report email.
- Persistent IP-based rate limiting.
- Body and input limits.

**Proposed implementation work**

- Add lead route and server-only email integration.
- Add request limits and AI daily spending controls.
- Ensure concurrency-safe daily spending enforcement.
- Verify privacy-safe server logging.

**Exit criteria**

- A lead submission is stored once and triggers one report email attempt.
- Abuse controls return safe errors and block excessive requests.

### Day 5 — Accessibility, performance, and CI

**Assignment outcomes**

- Responsive accessible UI.
- Lighthouse mobile thresholds.
- GitHub Actions lint, type-check, and test jobs.

**Proposed implementation work**

- Run Lighthouse and address high-impact performance findings.
- Add focus, labels, keyboard support, and color/contrast checks.
- Add CI workflow and test fixtures.

**Exit criteria**

- Mobile Performance is at least 85.
- Accessibility is at least 90.
- Best Practices is at least 90.
- CI passes lint, strict type-check, and tests.

### Day 6 — Validation and handoff

**Assignment outcomes**

- End-to-end verification.
- Documentation handoff.
- Known limitations and deployment prerequisites.

**Proposed implementation work**

- Test manual, AI, persistence, lead, email, and public report flows.
- Update the remaining mandatory Markdown documentation.
- Record actual verification evidence without fabricating missing results.

**Exit criteria**

- Mandatory acceptance criteria are demonstrably tested or marked as blocked.
- No secrets or private data are committed.
- A clear conventional commit message and handoff summary are prepared.

## 7. Testing Strategy

### Cost engine

Minimum of five tests for:

- baseline cost;
- model downgrade;
- caching;
- batching; and
- mixed routing or committed-capacity discount.

Additional tests should cover provider restrictions and no-double-count behavior.

### AI validation

Minimum of two tests for:

- valid AI output with inferred fields; and
- invalid or incomplete AI output rejection.

Additional tests should cover unknown models and size limits.

### Integration and UI

The implementation should add focused tests for form persistence, report
creation, lead-after-results behavior, public report privacy, and rate limiting
where existing tooling makes this practical.

## 8. CI/CD Plan

**Proposed implementation decision:** GitHub Actions shall run on pull requests
and pushes to the main branch.

Jobs shall include:

1. dependency install;
2. lint;
3. strict TypeScript type-check;
4. Vitest test suite;
5. optional production build;
6. optional Lighthouse run when a stable preview is available.

Deployment is not required within this planning phase and must not be performed
without explicit approval.

## 9. Rollback and Risk Controls

- Keep AI extraction behind a clearly separable adapter.
- Keep pricing and quality data versioned.
- Preserve the manual form as a fallback.
- Store calculation inputs and outputs with public reports.
- Use feature flags or route guards if external integrations are incomplete.
- Do not deploy or change paid provider configuration without approval.

