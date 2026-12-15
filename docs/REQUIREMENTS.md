# TokenPilot Requirements

## 1. Purpose

TokenPilot is a web application for estimating LLM API expenditure and
identifying defensible cost-saving opportunities. It is being developed as a
six-day Meterline Web Development Intern assignment.

This document separates:

- **Assignment requirements:** functionality or evidence explicitly required
  by the assignment.
- **Proposed implementation decisions:** technology and implementation choices
  selected for this project, but not independently mandated by the assignment.

## 2. Scope

### In scope

- Manual multi-line workload entry.
- Natural-language workload intake.
- Deterministic cost calculation and recommendations.
- Results, report persistence, lead capture, and email delivery.
- Public report URLs and social metadata.
- Automated quality checks and assignment documentation.

### Out of scope for the assignment phase

- Production credential purchasing or external deployment.
- Paid marketing campaigns.
- A general-purpose billing integration.
- Invented provider prices or model benchmarks.
- Replacing the user's existing provider accounts or LLM infrastructure.
- Guaranteeing quality improvements or actual realized savings.

## 3. Functional Requirements

### 3.1 Workload input

**FR-1 — Multi-line workload form** [Assignment]

- The system shall provide a form that supports multiple workload entries.
- At least six providers shall be available: OpenAI, Anthropic, Google Gemini,
  Mistral, DeepSeek, and one hosted open-weight model provider.
- The provider choice and hosted open-weight provider name shall be explicit
  rather than inferred from free text.

**FR-2 — Workload fields** [Assignment]

Each workload shall capture:

- provider;
- model;
- monthly requests;
- average input tokens per request;
- average output tokens per request;
- task type;
- quality requirement;
- repeated-prefix percentage; and
- batch-eligible percentage.

All numeric fields shall be validated as finite, positive where required, and
within documented range limits.

**FR-3 — Form persistence** [Assignment]

- The workload form state shall persist across page reloads.
- Persistence shall not silently send private data to a public service.
- The user shall be able to add, edit, remove, and clear workload rows.

### 3.2 Natural-language intake

**FR-4 — AI-assisted extraction** [Assignment]

- The system shall accept a natural-language workload description.
- AI extraction shall produce a Zod-validated structured workload set.
- Inferred fields shall be marked explicitly as inferred.
- The user shall review and confirm extracted values before calculation.
- The manual form shall remain usable when AI extraction is unavailable.

**FR-5 — AI safety and validation** [Assignment]

- AI output shall not calculate pricing or determine model eligibility.
- Missing data shall remain missing or have a clearly marked fallback; it shall
  not be invented.
- Provider and model names shall come from approved configuration data.
- AI requests shall enforce a request limit and a total daily AI spend ceiling
  no greater than $5.

### 3.3 Cost calculation

**FR-6 — Baseline calculation** [Assignment]

- The cost engine shall calculate current monthly spend deterministically from
  workload volume, token counts, and manually verified production prices.
- Prices shall use USD per million tokens unless a provider-specific billing
  unit is explicitly documented.
- Historical report snapshots shall preserve the inputs and calculation
  assumptions used for a report.

**FR-7 — Optimization strategies** [Assignment]

The engine shall evaluate:

1. model downgrade;
2. prompt caching;
3. batch processing;
4. mixed-model routing; and
5. an additional hypothetical 20% Meterline committed-capacity discount.

The engine shall compare full model replacement and mixed-model routing as
alternative strategies and shall not double-count savings.

**FR-8 — Explainable recommendations** [Assignment]

- Every recommendation shall include a reason.
- Unsupported recommendations and lower-quality recommendations shall be
  excluded unless they satisfy the declared quality requirement.
- Independently achievable savings shall be reported separately from the
  hypothetical committed-capacity discount.

### 3.4 Results

**FR-9 — Results page** [Assignment]

The results page shall display:

- current monthly spend;
- optimized monthly spend;
- projected annual savings;
- a recommendation for each workload;
- the top three model comparisons; and
- a savings-contribution chart.

The page shall clearly distinguish baseline, optimization savings, and
hypothetical discount.

### 3.5 Reports, leads, and email

**FR-10 — Lead capture** [Assignment]

- Lead capture shall occur only after a calculation result is available.
- A lead submission shall store consent and report information as appropriate.
- Private lead data shall not be exposed in public report views.

**FR-11 — Persistent reports** [Assignment]

- The system shall create a persistent report snapshot.
- Public report URLs shall be unique and unguessable or sufficiently opaque.
- Report URLs shall have dynamic Open Graph images and Twitter/X metadata.

**FR-12 — Transactional email** [Assignment]

- The system shall send a transactional report email after an eligible lead
  submission.
- Provider and delivery failures shall be visible through server-side logging
  without logging email addresses or secrets.

**FR-13 — Abuse protection** [Assignment]

- Persistent IP-based rate limiting shall protect AI, report creation, and lead
  submission endpoints.
- Request bodies shall be size-limited and externally supplied values shall be
  validated.
- Failed abuse checks shall return a clear, non-sensitive error.

## 4. Non-Functional Requirements

### 4.1 Quality

- Lighthouse mobile Performance shall be at least 85.
- Lighthouse mobile Accessibility shall be at least 90.
- Lighthouse mobile Best Practices shall be at least 90.
- Automated test coverage shall include at least eight tests:
  - at least five deterministic cost-engine tests; and
  - at least two AI-output validation tests.
- GitHub Actions shall run lint, strict TypeScript type-check, and tests.

### 4.2 Web quality

- The UI shall be responsive and usable on mobile and desktop.
- Visible keyboard focus states and meaningful form errors shall be provided.
- The visual presentation shall be readable, uncluttered, and developer-focused.
- Server components shall be preferred unless client interactivity is required.

### 4.3 Security and privacy

- Secrets shall never be exposed to client-side code or committed to the
  repository.
- Private prompts and lead email addresses shall not be logged.
- Public reports shall contain only public-safe report data.
- Supabase or equivalent database access shall enforce appropriate server-side
  safeguards.

### 4.4 Reliability

- AI failure shall not prevent manual calculation.
- Report calculations shall remain reproducible from stored snapshots.
- External provider failures shall not leak credentials or private payload data.

## 5. Acceptance Criteria

1. A user can add and edit at least six provider-specific workload rows and
   reload the page without losing the form state.
2. Invalid workload values are blocked and explained before calculation.
3. A natural-language description produces validated, reviewable output or
   falls back to the manual form without application failure.
4. Every extracted field can be identified as confirmed or inferred.
5. The cost engine produces deterministic baseline and optimized totals for
   known fixtures.
6. Caching, batching, routing, and downgrade savings are not double-counted.
7. The results page shows current spend, optimized spend, annual savings,
   per-workload recommendations, top three model comparisons, and a
   savings-contribution chart.
8. A lead is captured only after results are available.
9. A public report has a unique URL and includes valid dynamic social metadata.
10. Public report pages do not expose lead email or internal lead state.
11. Automated checks pass lint, strict type-check, tests, and the minimum
    Lighthouse thresholds.
12. GitHub Actions runs successfully on relevant pull requests and pushes.

## 6. Dependencies Between Features

```text
Verified pricing and quality tiers
  -> Workload schema
  -> Workload form / AI extraction
  -> Cost engine
  -> Results page
  -> Persistent report snapshot
  -> Public report URL

Cost engine + result snapshot
  -> Lead capture
  -> Transactional report email

AI extraction schema
  -> Zod validation
  -> Inferred-value review
  -> Manual fallback

Database and server access
  -> Persistence
  -> Public report data
  -> Persistent rate limiting

Results page
  -> Dynamic Open Graph image
  -> Twitter/X metadata

Cost fixtures and AI fixtures
  -> Vitest suite
  -> GitHub Actions
```

## 7. External Dependencies

### Required by proposed implementation

- Next.js App Router.
- React and TypeScript strict mode.
- Tailwind CSS and shadcn/ui where useful.
- Zod and React Hook Form.
- Supabase PostgreSQL.
- Recharts.
- Vitest.
- Resend.
- Vercel.
- GitHub Actions.

### Operational prerequisites

- Manually verified provider pricing and provider caching/batch restrictions.
- Approved model, task, and quality-tier configuration.
- Supabase project and service configuration.
- Resend sender/domain configuration.
- Environment-specific secrets stored outside source control.

