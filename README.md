# n8n Client Intake Onboarding Automation

Client onboarding flow with readiness scoring, AI onboarding planning, kickoff/no-kickoff branching, and client comms.

## Files
- `n8n/workflow.json` importable n8n workflow (AI-assisted + deterministic fallback)

## Architecture
- Webhook intake -> normalization -> deterministic readiness engine
- AI onboarding planner signal via OpenRouter
- Merged readiness decision for kickoff readiness
- Task creation + kickoff scheduling or missing-document request + welcome summary

## Runtime Requirements
- n8n (validated with containerized import on n8n latest)
- Set `OPENROUTER_API_KEY` in your n8n environment for AI nodes
- Replace placeholder webhook/API endpoints and credentials before activation

## Import
1. Open n8n UI.
2. Go to `Workflows -> Import from File`.
3. Select `n8n/workflow.json`.
4. Configure credentials and endpoint placeholders.
5. Run a manual execution test before enabling schedule/webhook traffic.

## Live Demo
- https://jeffery-addae-portfolio-web.vercel.app/projects/client-intake-onboarding-automation
