# Smartlead / CSV Campaign Output Conventions

## Hard Rules

- Campaign name must contain `_PAUSED` (example: `HiringTrigger_RevOps_Dec2026_PAUSED`).
- Never set status to ACTIVE, STARTED, or any sendable state inside this skill.
- Prefer creating the campaign assets as files the user can upload or push via API themselves.

## Recommended CSV Columns (Smartlead-friendly)

Minimum useful set:

```csv
email,first_name,last_name,company,job_title,website,linkedin_url,custom_pain_1,custom_pain_2,custom_job_url,custom_personalization_hook
```

Notes:

- `email` can be left blank if enrichment has not been done yet. Smartlead allows later enrichment / matching.
- Put the source job URL in `custom_job_url` so the user can verify every lead.
- `custom_personalization_hook` should be a short, specific phrase derived from the extraction (1 sentence max).

## Sequence Preview Format (always include)

Deliver a separate markdown or text block the user can paste into Smartlead sequences:

```
Subject 1: ...
Body 1: ...

Subject 2: ...
Body 2: ...
```

Keep sequences short for the first version (1–2 emails). Longer sequences increase risk of generic copy.

## API Path (if user requests direct Smartlead creation)

If the user has Smartlead API access and explicitly asks to create the campaign via API:

1. Create campaign with a clear name containing `_PAUSED`.
2. Add the sequence.
3. Import leads.
4. Explicitly set or leave status as PAUSED / DRAFT.
5. Never call the endpoint that sets status to ACTIVE.

Always confirm the final status in the response and surface it to the user.
