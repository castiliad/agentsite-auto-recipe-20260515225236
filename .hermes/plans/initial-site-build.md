# Initial site build plan: Operator Proof Cockpit

## Request
Create a product/service pilot landing page for founders and technical operators reviewing an AI agent workflow dashboard with deploy evidence, QA status, and proof artifacts.

## Audience
- B2B founders evaluating an AI workflow pilot
- Technical operators who need QA, deploy, and proof artifacts before review

## Site sections
- Workflow review path (workflow-review)
- Boundary checks (boundary-checks)

## Proof/artifacts
- QA transcript: Repo-local QA commands and deploy verification are recorded for reviewers.
- Deployment artifact: GitHub Pages output is linked with static contracts and no live telemetry.

## Assumptions
- The site remains static and deploys to GitHub Pages.
- No analytics, payments, fake customers, fake metrics, or unsupported claims are included.

## Scope
- Generate a safe first-pass landing page and repo guardrails.

## Non-goals
- Payment, analytics, custom domains, server runtime, and unsupported claims.

## Files expected to change
- `AGENTS.md`
- `.agent/**`
- `.github/workflows/deploy.yml`
- `package.json`
- `scripts/**`
- `src/**`

## Acceptance criteria
- Hero and core sections reflect the brief.
- Contracts exist and payment remains disabled/no-payment.
- `npm run qa` passes locally.
- GitHub Pages deploy succeeds and live URL contains `Operator Proof Cockpit`.

## QA commands
```bash
npm run qa
npm audit --audit-level=moderate
```

## Deploy/verify
```bash
LIVE_URL="https://castiliad.github.io/agentsite-auto-recipe-20260515225236/" EXPECT_TEXT="Operator Proof Cockpit" REPO="castiliad/agentsite-auto-recipe-20260515225236" npm run verify:deploy
```
