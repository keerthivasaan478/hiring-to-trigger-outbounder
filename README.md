# Hiring-to-Trigger Outbounder (EXA-003)

**Public Grok / Agent Skill** for turning job postings into paused, offer-mapped outbound campaigns.

## Install

```bash
npx skills add <your-github-username>/hiring-to-trigger-outbounder --yes
```

Or clone manually into your skills directory.

## What it does

Finds companies posting specific roles (RevOps, SDR, security, AE, etc.) via **Exa**, extracts requirements with Exa Contents, maps pains to your offer brief, and drafts a **paused** Smartlead/CSV campaign file.

Always forces `PAUSED` status and includes a dry-run copy check.

## Requirements

- Exa API key (`EXA_API_KEY`)
- Your Offer Positioning Brief
- Smartlead account or any CSV uploader

## Example trigger

> Find companies hiring RevOps managers this month via Exa and prep a paused outreach draft.

## License

MIT
