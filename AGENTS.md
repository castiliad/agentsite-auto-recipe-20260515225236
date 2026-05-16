# AGENTS.md

## Mission
Operator Proof Cockpit is a static AgentSite generated from this requester brief: Create a product/service pilot landing page for founders and technical operators reviewing an AI agent workflow dashboard with deploy evidence, QA status, and proof artifacts.

## Audience
- B2B founders evaluating an AI workflow pilot
- Technical operators who need QA, deploy, and proof artifacts before review

## Stack
- Astro static site
- Astro production build checks
- GitHub Pages via GitHub Actions
- Lightweight repo-local scripts in `scripts/`

## Recipe registry
Selected recipes: product-cockpit
Visual preset: cockpit-dark
auto_recipe_selection: Auto-selected product-cockpit because matched product language, matched service language, matched pilot language, matched agent language, matched workflow language, matched AI language, matched dashboard language, matched review language, matched proof language, matched artifacts language, matched QA language, matched deploy language, matched operators language, matched founders language, matched B2B language, matched dev/technical language, proofArtifacts provided (2), proof section detected, workflow section detected, and boundaries section detected.

Use `npm run list:recipes`, `npm run score:recipes`, and `npm run recommend:recipes` before applying or changing registered patterns. Recipe guidance is static-safe composition guidance, not permission to add live data, analytics, payments, or unsupported claims.

## Safe edit boundaries
Agents may safely edit:
- `src/components/**`, `src/pages/**`, `src/styles/**`
- Copy that remains consistent with `.agent/site.contract.yaml` and `.agent/brand.contract.yaml`
- Supported claims listed in `.agent/site.contract.yaml`
- Documentation, runbooks, and plan files that reflect actual behavior

## Approval-required changes
Get explicit human approval before:
- Adding analytics, cookies, tracking pixels, or third-party forms
- Adding payment links or enabling payment mode
- Configuring custom domains or DNS
- Making unsupported claims, customer references, benchmarks, or availability promises
- Changing deployment target away from GitHub Pages
- Introducing server-side runtime or a database

## QA commands
Run before handoff:
```bash
npm run qa
```

Individual gates:
```bash
npm run check:contract
npm run check:claims
npm run check:seo
npm run check:links
npm run build
```

## Feature-request process
1. Capture the natural-language request as a short brief.
2. Compare it with `.agent/site.contract.yaml`, `.agent/brand.contract.yaml`, and `.agent/payment.contract.yaml`.
3. Record assumptions and acceptance criteria in an issue or plan file.
4. Implement the smallest coherent change.
5. Run QA and include command output summary in the handoff.
6. Deploy only after checks pass.
7. Verify the live URL contains expected current copy.
