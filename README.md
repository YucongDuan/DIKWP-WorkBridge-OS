# DIKWP WorkBridge OS

Created by Yucong Duan (段玉聪).

DIKWP WorkBridge OS is an open-source, offline-first workforce transition system for the AI era. It helps governments, enterprises, schools, unions, and community organizations convert AI-related job disruption into auditable employment guidance, reskilling plans, development-only personnel assessment, and performance reform.

The system is designed for China and other jurisdictions that need practical tools for AI-driven labor-market transition. It does not make automated hiring, firing, salary, promotion, disciplinary, credit, insurance, or welfare eligibility decisions. It produces explainable, consent-aware, human-review-first transition guidance.

## What it does

- Task-level AI exposure and augmentation analysis.
- Role transition matrix.
- Worker development guidance cards, with consent and privacy boundaries.
- Performance metric reform playbook.
- Reskilling voucher plan.
- Social risk register.
- Governance boundary and action limits.
- DIKWP ledger for work, skills, intent, evidence, and residuals.
- Static boundary audit for offline safety.

## Why DIKWP

DIKWP turns employment transition into a structured semantic process:

- D / Data: task facts, skill evidence, workload signals, worker constraints.
- I / Information: task exposure, role pressure, learning gaps, equity barriers.
- K / Knowledge: labor transition models, job redesign principles, reskilling pathways.
- W / Wisdom: fairness, dignity, worker protection, non-discrimination, review rights.
- P / Purpose: employment continuity, augmentation, productivity with social protection.
- R / Reliability: source strength, evidence gaps, risk rating, review status, residuals.

## Quick start

```bash
pip install -e .
workbridge analyze examples/sample_ai_workforce_transition_case.json --out outputs/demo
workbridge static-audit src --out outputs/demo/static_boundary_audit_report.json
```

## Intended use

This project is intended for:

- AI workforce transition planning.
- Reskilling and employment guidance.
- AI adoption social-risk review.
- Development-only personnel support cards.
- Performance metric reform.
- Public-sector and enterprise AI transition pilots.

## Prohibited use

Do not use this system for:

- Automated firing, hiring, promotion, salary, discipline, or ranking.
- Individual worker replacement scoring.
- Labor-law avoidance.
- Discriminatory profiling.
- Hidden worker surveillance.
- Union-busting or retaliation.
- Removing human review from high-impact employment decisions.

## Strategic note

This repository is designed as a GitHub-ready open-core seed for the DIKWP ecosystem. The open-source layer builds adoption and trust; official DIKWP review, certification, training, enterprise deployment, localized country templates, and sector-specific adapter packs can remain value-capture layers for Yucong Duan and the DIKWP ecosystem.
