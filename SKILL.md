---
name: hiring-to-trigger-outbounder
description: Finds companies posting specific job openings (RevOps, SDR, security, AE, etc.) via Exa search + contents, extracts role requirements and implied pain points, maps them to the user's offer, and drafts a paused Smartlead or CSV campaign upload file. Use for hiring-triggered outbound, EXA-003, job-posting signals, find companies hiring a role this month, prep paused outreach drafts, or sales-trigger research from open roles. Always outputs PAUSED campaigns only.
license: MIT
metadata:
  version: "1.0.0"
  category: sales-triggers
  author: community
  requires:
    - Exa API key
    - Offer positioning brief
  runtime: Claude / Codex / Grok
---

# Hiring-to-Trigger Outbounder (EXA-003)

Turn recent job postings into high-signal, offer-mapped outbound campaigns that stay safely paused until a human activates them.

## What This Skill Does

1. Discovers accounts actively hiring for target roles using Exa search.
2. Extracts clean role requirements from job pages with Exa Contents.
3. Infers operational pains from the requirements.
4. Maps those pains to the user's Offer Positioning Brief.
5. Produces a ready-to-upload campaign file (CSV or Smartlead structure) with status forced to `PAUSED`.
6. Runs a mandatory dry-run copy check and surfaces everything for human review.

## Prerequisites

Fail fast if any of these are missing:

- **Exa API access** — `EXA_API_KEY` in the environment or provided by the user. Prefer the official `exa-py` client or direct REST.
- **Offer Positioning Brief** — short description of who you help, core pains you solve, proof points, and desired CTA. If missing, ask for a 3–5 bullet version before drafting any copy. Never invent positioning.
- **Output target** — Smartlead (preferred) or plain CSV. Confirm with the user.

## Hard Guardrails

These rules are non-negotiable:

- Campaign status is **always** set to `PAUSED` (or equivalent non-sending state). Never create or leave a campaign in ACTIVE / STARTED.
- Campaign name must contain `_PAUSED`.
- Always produce a **dry-run copy check** before presenting the final file.
- Do not send emails, activate campaigns, or call any start/resume endpoint.
- Stay inside Exa search + contents. Do not scrape LinkedIn or sites that prohibit it.
- If fewer than 5 high-quality matches remain after filtering, stop and report rather than force a weak list.

## Workflow

### Phase 0 — Intake & Scope

Collect only what is missing:

- Target role(s) or keywords (e.g. "RevOps Manager", "Head of Sales Development")
- Time window (default: last 30 days)
- Optional filters (geo, company size, funding stage)
- Offer Positioning Brief (required)
- Desired output format (Smartlead CSV / structured JSON / generic CSV)
- Max accounts (default 15–25)

Save confirmed scope for resumability.

### Phase 1 — Discover Job Postings (Exa Search)

Build a precise query with recency bias:

- Prefer neural / auto search + date filters.
- Example patterns:
  - `"RevOps Manager" OR "Revenue Operations Manager" (hiring OR "we're hiring" OR "job opening")`
  - Add site filters only when they raise signal (greenhouse.io, lever.co, ashbyhq.com, etc.)
- Pull 20–50 results, then filter hard for real job pages.

Save candidates to an intermediate file.

### Phase 2 — Extract Role Requirements (Exa Contents)

For the strongest candidates, call Exa Contents with a focused schema or highlights targeting responsibilities, requirements, and team context.

Recommended structured fields:

- role_title
- company
- key_responsibilities
- must_have_skills
- team_context
- implied_pains
- location_or_remote

Discard thin or non-job pages. Save structured extractions.

### Phase 3 — Pain Mapping

For each strong extraction:

1. List explicit requirements and responsibilities.
2. Infer the operational pains that would cause the company to open this role now.
3. Map each pain only to language that exists in the Offer Positioning Brief.
4. Score fit High / Medium / Low. Keep only High and strong Medium.

Show the source text that justified each inference. Never force a weak map.

### Phase 4 — Draft Campaign Assets

Produce:

- Lead list with useful personalization columns (company, role_title, job_url, key pains, personalization_hook). Leave email blank if not yet enriched.
- Sequence copy (1–2 emails preferred for v1) that references the open role, speaks to the mapped pain, and ends with a low-friction CTA.
- Campaign metadata with status forced to `PAUSED` and a clear name containing `_PAUSED`.

### Phase 5 — Dry-Run Copy Check (required)

Before handoff, verify and report:

- Every personalization claim is grounded in the job extraction or offer brief.
- No fabricated metrics, customer names, or results.
- Tone is professional and specific.
- Campaign status is explicitly PAUSED.
- Clear user instruction: "Review → edit if needed → activate manually in your tool."

Fix or flag any failure. Do not ship a failing dry-run.

### Phase 6 — Deliver

Present:

1. Summary of accounts and fit scores.
2. Dry-run copy check results.
3. The paused campaign file.
4. Recommended next human steps (enrich emails, review copy, activate).

## Output Standards

- Prefer specificity over volume.
- Always include the source job URL for every lead.
- Keep first-version sequences short.
- 12 excellent accounts beat 40 mediocre ones.

## Honesty Boundaries

- Does not discover or verify emails. Enrichment is a separate step.
- Does not activate or schedule any sends.
- Pain inference is probabilistic — always surface the source text.
- Exa results contain noise; human review of the shortlist is required.
- Vague offer briefs produce generic copy. Push for sharper input.

## Example Triggers

- "Find companies hiring RevOps managers this month via Exa and prep a paused outreach draft."
- "Run EXA-003 for SDR leaders in Series B SaaS."
- "Build a hiring-triggered campaign from recent security headcount postings."
- "Companies hiring for RevOps right now — map to our offer and give me a paused Smartlead CSV."

## References

Load on demand:

- `references/exa-contents-patterns.md` — recommended Contents schemas and query patterns
- `references/smartlead-csv-template.md` — column conventions and PAUSED handling
- `references/pain-mapping-examples.md` — good vs weak pain-to-offer mappings
