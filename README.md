# AI Lead Generation & Auto Follow-up Pipeline

> Production-ready n8n workflow that captures leads, AI-scores them, and runs automated follow-up sequences.

## What It Does

1. **Captures leads** from any website form (Typeform, Google Forms, custom webhook)
2. **AI scores** each lead (0-100) and assigns a tier (HOT/WARM/COLD)
3. **Hot leads** get immediate Slack alert + personalized welcome email
4. **Warm leads** get a 3-email nurture sequence (Day 0, Day 2, Day 7)
5. **Cold leads** get a single value email with free resource
6. **All leads** logged to Google Sheets CRM with full tracking

## Architecture

```
[Website Form] → [Webhook] → [OpenAI Scoring] → [Parse Data]
                                                      ↓
                                            [Google Sheets Log]
                                            [Respond Success]
                                                      ↓
                                              [Route by Tier]
                                             /       |       \
                                        HOT       WARM      COLD
                                         ↓         ↓         ↓
                                   [Slack Alert] [Email 1] [Value Email]
                                   [Welcome Email] [Wait 2d] [Done]
                                                  [Email 2]
                                                  [Wait 5d]
                                                  [Email 3]
```

## Tech Stack

- **n8n** — Workflow automation (self-hosted or cloud)
- **OpenAI GPT-4o-mini** — Lead scoring AI
- **Slack** — Hot lead notifications
- **Gmail** — Email sending
- **Google Sheets** — CRM logging

## Setup Time

- Import workflow: 5 minutes
- Configure API keys: 15 minutes
- Customize email templates: 30 minutes
- Test end-to-end: 15 minutes
- **Total: ~1 hour**

## Pricing for Clients

| Tier | Price | What They Get |
|------|-------|---------------|
| Setup | $500-$1,000 | Workflow import + customization + testing |
| Monthly | $99-$149/mo | Maintenance + monitoring + minor updates |
| Premium | $1,500-$2,500 | Full pipeline + CRM integration + reporting |

## Source Template

Based on [n8n AI SDR Sales Pipeline](https://n8n.io/workflows/13529) — modified and enhanced by Velcora AI.

## License

MIT — Free to use, modify, and deploy.
