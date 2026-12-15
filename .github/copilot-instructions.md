# TokenPilot — Project Instructions

## Project Context

TokenPilot is a free LLM Cost Optimization web application
developed for the Meterline Web Development Intern assignment.

Meterline is a fictional company offering discounted committed
LLM API capacity and intelligent model routing.

The product helps developers and technical founders understand
their current LLM API expenditure and discover defensible
cost-saving opportunities.

## Primary Objectives

1. Calculate current monthly LLM API expenditure.
2. Recommend cheaper models based on task-specific quality tiers.
3. Estimate prompt caching savings.
4. Estimate batch processing savings.
5. Estimate mixed-model routing savings.
6. Estimate an additional hypothetical 20% committed-capacity discount.
7. Convert natural-language workload descriptions into structured data.
8. Generate persistent, shareable optimization reports.
9. Capture leads only after users receive their results.
10. Send transactional report emails.

## Technology Stack

- Next.js App Router
- React
- TypeScript in strict mode
- Tailwind CSS
- shadcn/ui where useful
- Zod
- React Hook Form
- Supabase PostgreSQL
- Recharts
- Vitest
- GitHub Actions
- Resend
- Vercel

## Architecture Rules

- Use a modular monolith.
- Keep business logic separate from UI components.
- Keep the cost engine deterministic and independent of React.
- Use pure functions wherever practical.
- Validate all external input.
- Maintain a single source of truth for pricing and quality tiers.
- Store historical report calculation snapshots.
- Prefer server components unless client-side interaction is needed.
- Avoid unnecessary dependencies and abstractions.

## AI Rules

- Use an LLM only for natural-language workload extraction.
- Never use an LLM to calculate costs or savings.
- Never use an LLM to decide model eligibility at runtime.
- Validate every AI response using Zod.
- Mark inferred values clearly.
- Require user review before calculation.
- Preserve manual functionality when AI fails.
- Do not invent missing model names or pricing information.

## Cost Engine Rules

- All prices must be expressed in USD per million tokens
  unless a different billing unit is explicitly documented.
- Never invent provider prices.
- Never invent benchmark results.
- Only use manually verified production pricing data.
- Respect provider-specific caching and batch restrictions.
- Never double-count optimization savings.
- Evaluate full model replacement and mixed-model routing
  as alternative strategies.
- Every recommendation must have an explainable reason.
- Never recommend an unsupported or lower-quality model
  without respecting the user's quality requirement.
- Separate the hypothetical Meterline discount from
  independently achievable savings.

## Security Rules

- Never expose secrets to client-side code.
- Never hardcode API keys.
- Never commit .env files.
- Never log API keys, private prompts, or lead email addresses.
- Use persistent IP-based rate limiting.
- Enforce a concurrency-safe daily AI spending cap.
- The total AI spending cap must not exceed $5/day.
- Validate and limit request body sizes.
- Do not expose private lead data in public reports.
- Treat all user-provided content as untrusted.
- Do not introduce unknown dependencies without explaining them.

## Design Rules

- Build a modern, accessible, developer-focused SaaS product.
- Do not use a prebuilt dashboard template.
- Prioritize readability, responsiveness and usability.
- Avoid unnecessary animations and visual clutter.
- Support keyboard navigation and visible focus states.
- Use accessible labels and meaningful error messages.

## Development Rules

- Implement only the currently requested phase.
- Do not rewrite unrelated working code.
- Inspect existing files before implementing changes.
- Explain proposed architectural changes before making them.
- Do not delete files or execute destructive commands
  without explicit approval.
- Do not deploy or perform paid external operations
  without approval.
- Do not create Git commits automatically.
- Do not fabricate tests, benchmark results, customer interviews,
  build logs or development history.

## Completion Requirements

After every implementation task:

1. Summarize files created and modified.
2. Explain the implementation.
3. Identify assumptions and limitations.
4. Run relevant tests where possible.
5. Report actual test results.
6. Provide manual verification steps.
7. Suggest a meaningful Conventional Commit message.
8. Stop before starting the next phase.