# Exa Contents Patterns for Job Extractions

## Recommended Search → Contents Flow

1. Search first with recency bias and role keywords.
2. Take the top 15–30 URLs that look like actual job pages.
3. Call `get_contents` (or nested `contents` on search) with a focused schema.

## Structured Summary Schema (preferred)

```json
{
  "summary": {
    "query": "Extract the job title, company, key responsibilities, must-have requirements, team context, and any signals of current operational pain",
    "schema": {
      "type": "object",
      "properties": {
        "role_title": {"type": "string"},
        "company": {"type": "string"},
        "key_responsibilities": {
          "type": "array",
          "items": {"type": "string"}
        },
        "must_have_skills": {
          "type": "array",
          "items": {"type": "string"}
        },
        "team_context": {"type": "string"},
        "implied_pains": {
          "type": "array",
          "items": {"type": "string"}
        },
        "location_or_remote": {"type": "string"},
        "posted_signals": {"type": "string"}
      },
      "required": ["role_title", "company", "key_responsibilities"]
    }
  }
}
```

## Highlights Alternative (cheaper / faster)

```python
highlights={
  "query": "responsibilities requirements qualifications team challenges tools stack",
  "max_characters": 3500
}
```

## Quality Filters After Extraction

Discard or down-rank if:

- Page is a generic careers landing page with no specific role text.
- Extraction returns mostly boilerplate ("competitive salary", "equal opportunity").
- No clear responsibilities or requirements list.
- Company is clearly outside the ICP (if ICP was supplied).

## Example Query Starters

- `"RevOps" OR "Revenue Operations" (Manager OR Lead OR Head) (hiring OR "job opening" OR "we're hiring")`
- `site:greenhouse.io OR site:lever.co "Sales Development" Representative`
- `"Head of Security" OR "Security Engineering Manager" ("we're hiring" OR "apply now")`
