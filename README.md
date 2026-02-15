# n8n Client Intake Onboarding Automation

Client onboarding flow with readiness scoring, AI onboarding planning, kickoff/no-kickoff branching, and client comms.

## Files
- `n8n/workflow.json` importable n8n workflow (AI Agent + deterministic fallback + native app nodes)

## Architecture
- Webhook intake -> normalization -> deterministic readiness engine
- AI Agent + OpenAI Chat Model onboarding signal
- Merged readiness decision for kickoff readiness
- Notion onboarding record + Slack branch + Gmail client update

## Runtime Requirements
- n8n (validated with containerized import on n8n latest)
- Configure credentials for:
  - `OpenAI` (for `AI Agent` model connection)
  - `Slack`
  - `Notion`
  - `Gmail`
  - `HubSpot` (where used)
- Replace placeholder channel/database IDs and recipient addresses before activation

## Import
1. Open n8n UI.
2. Go to `Workflows -> Import from File`.
3. Select `n8n/workflow.json`.
4. Configure credentials and placeholder IDs.
5. Run a manual execution test before enabling schedule/webhook traffic.

## Live Demo
- https://jeffery-addae-portfolio-web.vercel.app/projects/client-intake-onboarding-automation
