# Operator Proof Cockpit

A static review cockpit for a B2B AI workflow pilot.

## Brief
Create a product/service pilot landing page for founders and technical operators reviewing an AI agent workflow dashboard with deploy evidence, QA status, and proof artifacts.

## Recipe registry
Selected recipes:
- product-cockpit

Visual preset: `cockpit-dark`

auto_recipe_selection: Auto-selected product-cockpit because matched product language, matched service language, matched pilot language, matched agent language, matched workflow language, matched AI language, matched dashboard language, matched review language, matched proof language, matched artifacts language, matched QA language, matched deploy language, matched operators language, matched founders language, matched B2B language, matched dev/technical language, proofArtifacts provided (2), proof section detected, workflow section detected, and boundaries section detected.

Auto-selection signals:
- matched product language
- matched service language
- matched pilot language
- matched agent language
- matched workflow language
- matched AI language
- matched dashboard language
- matched review language
- matched proof language
- matched artifacts language
- matched QA language
- matched deploy language
- matched operators language
- matched founders language
- matched B2B language
- matched dev/technical language
- proofArtifacts provided (2)
- proof section detected
- workflow section detected
- boundaries section detected

Registry commands:
```bash
npm run list:recipes
npm run score:recipes
npm run recommend:recipes -- --brief "Create a product/service pilot landing page for founders and technical operators reviewing an AI agent workflow dashboard with deploy evidence, QA status, and proof artifacts."
```

## Audience
- B2B founders evaluating an AI workflow pilot
- Technical operators who need QA, deploy, and proof artifacts before review

## Live URL
https://castiliad.github.io/agentsite-auto-recipe-20260515225236/

## Repository
https://github.com/castiliad/agentsite-auto-recipe-20260515225236

## Local development
```bash
npm install
npm run dev
```

## QA
`npm run qa` is the fast local gate. Browser/mobile visual QA is explicit so normal edits stay quick.

## Recipe-enabled generation
Selecting `recipes: ["product-cockpit"]`, `visualPreset: "cockpit-dark"`, or `visualPreset: "product-cockpit"` renders the cockpit UI template instead of only recording metadata. The output remains static-safe: no analytics, payments, backend, authentication, live telemetry, fake metrics, customer logos, or quoted endorsements.

```bash
npm run qa
npm run test:visual
npm run qa:full
npm audit --audit-level=moderate
```

Visual QA builds and serves the static site, checks desktop and mobile layouts, fails on console/page errors, horizontal overflow, missing hero/nav/CTA visibility, broken hash anchors, and visible nav ellipses, then writes screenshots to `.agent/audits/screenshots/`. If Chromium is not installed yet, run `npx playwright install chromium` once.

## Deploy verification
```bash
LIVE_URL="https://castiliad.github.io/agentsite-auto-recipe-20260515225236/" \
EXPECT_TEXT="Operator Proof Cockpit" \
REPO="castiliad/agentsite-auto-recipe-20260515225236" \
npm run verify:deploy
```

## Agent maintenance notes
- Read `AGENTS.md` before editing.
- Keep visible copy aligned with `.agent/site.contract.yaml` and `.agent/brand.contract.yaml`.
- Payment mode is disabled in `.agent/payment.contract.yaml`; do not add payment links without explicit approval.
- Deployment is GitHub Pages via `.github/workflows/deploy.yml`.
