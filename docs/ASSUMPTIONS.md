# TokenPilot Assumptions

## 1. Purpose

This document records planning assumptions, open questions, and limitations.
Assumptions become implementation decisions only when confirmed and approved
for the relevant phase.

## 2. Confirmed Project Facts

The following facts come directly from the assignment and project instructions:

- The project is a six-day web development internship assignment.
- Next.js App Router is the proposed application framework.
- TypeScript strict mode, Tailwind CSS, Zod, React Hook Form, Supabase
  PostgreSQL, Recharts, Vitest, GitHub Actions, Resend, and Vercel are listed
  technology choices.
- The cost engine must be deterministic and independent of React.
- AI may extract natural-language workload data, but may not calculate costs
  or decide model eligibility.
- Every AI response requires Zod validation and user review.
- Pricing must be manually verified; no benchmark or price may be invented.
- The public project has no preexisting application code or documentation.

## 3. Assignment Requirements versus Proposed Decisions

| Topic | Assignment requirement | Proposed implementation decision |
|---|---|---|
| Framework | A Next.js App Router web application | Use a modular monolith |
| Database | Persistent database storage | Supabase PostgreSQL |
| Email | Transactional report email | Resend |
| Charts | Savings contribution chart | Recharts |
| Testing | Minimum test counts and CI | Vitest plus GitHub Actions |
| Styling | Accessible, responsive UI | Tailwind CSS and shadcn/ui where useful |
| AI | Structured extraction and validation | Zod plus a server-side extraction route |
| Hosting | Shareable public reports | Next.js routes deployed to Vercel |

The table is descriptive, not authorization to implement or purchase services.

## 4. Provider and Model Assumptions

1. The hosted open-weight provider shall be named explicitly in the UI. The
   final provider may be one of Together AI, Groq, Fireworks AI, or another
   approved production provider.
2. No provider or model shall be selectable unless its current production price
   has been manually verified and recorded with a source/version date.
3. Provider SDK/model identifiers shall not be guessed from display names.
4. Provider-specific cache, batch, context, and quality restrictions shall be
   represented in the configuration rather than inferred at runtime.
5. The quality tier definitions and benchmark evidence are not specified by the
   assignment and shall require project-owner review before implementation.

## 5. Calculation Assumptions

1. Monthly baseline cost shall be calculated as:
   `monthly requests × ((input tokens × input price) + (output tokens × output
   price)) / 1,000,000`,
   with provider-specific adjustments applied only when verified.
2. Repeated-prefix percentage affects only caching calculations and only for
   eligible providers/models.
3. Batch-eligible percentage affects only batch pricing and only for eligible
   providers/models.
4. Caching and batch calculations shall use provider-specific effective input
   rates; they shall not simply assume universal discounts.
5. Mixed-model routing shall split eligible workload volume between a
   high-quality primary model and a lower-cost model only according to approved
   quality/task configuration.
6. The 20% Meterline discount is hypothetical and shall be applied after
   independently achievable savings, without overlapping with provider
   discounts.
7. "Current spend" is an estimate based on user-entered values and approved
   prices, not a direct account billing integration.

## 6. User Experience Assumptions

1. Form state will persist locally by default, subject to browser support.
2. AI output will be a reviewable draft and will never calculate or submit
   automatically.
3. The manual form will support any valid workload operation without successful
   AI extraction.
4. Dynamic report data will be shareable, but lead email addresses and private
   submission metadata will remain excluded from public projections.
5. Responsive presentation will use the desktop layout as the information
   baseline and simplify it for mobile.

## 7. Security and Operations Assumptions

1. Supabase row-level security or equivalent server-side authorization will be
   configured before any public report is released.
2. Persistent rate limiting will use a database-backed or managed mechanism
   rather than memory alone.
3. The AI daily spending ceiling will be less than or equal to $5 in all
   environments.
4. Environment secrets will be stored in deployment and local secret
   configuration, never in source code or public variables.
5. Resend and Supabase credentials are not available at planning time.
6. External deployment and paid operations require explicit owner approval.

## 8. Acceptance and Verification Assumptions

1. Lighthouse will be measured on a stable mobile preview or production build.
2. The first automated suite will contain at least eight tests, including five
   cost-engine tests and two AI validation tests.
3. CI will run Vitest, lint, strict type-check, and tests on relevant pushes and
   pull requests.
4. Lighthouse results may vary by network, device emulation, and data volume;
   final acceptance will use the agreed test profile.
5. Test fixtures will use representative manually approved prices and will
   clearly identify these assumptions as fixtures.

## 9. Open Decisions

The following decisions need owner or later implementation-phase confirmation:

- Final hosted open-weight provider and initial model list.
- Approved task-type taxonomy.
- Quality-tier names and which model replacements are eligible.
- Provider-specific caching and batch rules.
- Current production pricing sources and refresh cadence.
- Supabase schema and public-row security policy.
- IP-based rate-limit implementation and retention period.
- AI provider, model, and prompt budget implementation.
- Email sender domain and report email template.
- Public report URL format.
- Final browser support matrix.
- Lighthouse test profile and hosted preview URL.

## 10. Risks and Limitations

- AI extraction may misinterpret units or omit ambiguous fields.
- Provider pricing and restrictions can change after implementation.
- A cached or batch-compatible option may not be available in every region or
  account type.
- Savings are estimates and do not represent contractual Meterline pricing.
- The hypothetical 20% discount cannot be presented as an independently
  achievable saving.
- The initial assignment may not include enough verified benchmark evidence to
  make a highly nuanced quality recommendation.
- Public report sharing may reveal workload characteristics even when lead data
  is private.

## 11. Decisions Requiring Explicit Approval

No implementation activity described in this planning set has been requested
for this turn. The following remain approval-gated:

- paid services or provider credentials;
- external deployment;
- creating application code or dependencies;
- committing or changing existing user files beyond these documents;
- choosing a hosted open-weight provider without verified pricing;
- using an LLM to estimate or decide model quality;
- deploying a database migration or public route.
