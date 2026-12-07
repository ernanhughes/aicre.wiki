# AIRCE · AI Risk Classification & Evidence Workbench

**From unstructured evidence to defensible AI governance decisions.**

AIRCE is a standalone follow-up implementation of the Modulos Senior AI
Product Engineer practical exercise (Option B): *assess whether an AI use
case is high-risk under the EU AI Act*. You describe an AI system in plain
language; language-model intelligence proposes evidence-backed facts,
deterministic rules derive the regulatory route, and authorised humans
verify and approve — every step recorded, replayable, and auditable.

This project is an independent engineering demonstration. It is not
affiliated with or endorsed by Modulos.

> **Try it — one command, no API key:** `git clone https://github.com/ernanhughes/aicre.git`,
> `cd aicre`, `docker compose up --build`, then open
> **http://127.0.0.1:8000/app/** and press **Start Demonstration**.
> Start with [Quick Start](quickstart) and the [Guided Demonstration](five-minute-demo).

## Product tour

![AIRCE overview with one-click offline demonstration](https://raw.githubusercontent.com/ernanhughes/aicre/main/docs/screenshots/01-overview.png)

**1 · Understand it in 30 seconds.** The Overview with a Start Demonstration
panel: temporary demo identities on an isolated database, no tokens, no setup.
A hiring manager explores real role enforcement in minutes.

![Assessment inventory with three preloaded demo cases](https://raw.githubusercontent.com/ernanhughes/aicre/main/docs/screenshots/02-assessments.png)

**2 · From dossier to decision.** A runnable draft, an abstention awaiting
evidence, and an approved HIGH_RISK recruitment case. Propose, verify,
determine, authorise — with the audit trail to prove it.
See [Assessment Workflow](assessment-workflow).

![Deterministic classification trace with resolved citations](https://raw.githubusercontent.com/ernanhughes/aicre/main/docs/screenshots/04-classification-trace.png)

**3 · Deterministic, inspectable reasoning.** The model never classifies:
versioned rules evaluate scope, prohibitions, Annex routing and exception
conditions, each step resolved to pinned regulatory provisions.
See [Regulatory Classification](regulatory-classification).

![Evaluation Lab with regression, development matches and blocked held-out](https://raw.githubusercontent.com/ernanhughes/aicre/main/docs/screenshots/05-evaluation-lab.png)

**4 · Measured intelligence.** Rule regression 28/28; first live development
run 21/24 decisive facts with preserved failures; held-out evaluation honestly
**blocked** until labels are independently reviewed and frozen.
See [Evaluation Laboratory](evaluation-lab) and [Measured Results](measured-results).

![Security and audit page with role enforcement and integrity limits](https://raw.githubusercontent.com/ernanhughes/aicre/main/docs/screenshots/08-security-audit.png)

**5 · Trust boundaries.** Role matrix, separation-of-duties enforcement,
disclosure controls and an explicit integrity boundary: tenant isolation,
audit anchoring and production identity are **not implemented**.
See [Security Boundaries](security-boundaries).

All screenshots are captured from the running application and stored in the
[main repository screenshots folder](https://github.com/ernanhughes/aicre/tree/main/docs/screenshots).

## Documentation map

- **Getting started:** [Help Index](index) · [Quick Start](quickstart) ·
  [Docker Installation](docker) · [Guided Demonstration](five-minute-demo)
- **User guide:** [Assessment Workflow](assessment-workflow) ·
  [Evidence Submission](evidence-submission) ·
  [Fact Verification](fact-verification) ·
  [Regulatory Classification](regulatory-classification) ·
  [Human Review](human-review) ·
  [External Project Assessments](external-projects)
- **Intelligence and evaluation:** [Model Providers](model-providers) ·
  [API Key Configuration](api-key-configuration) ·
  [Evaluation Laboratory](evaluation-lab) · [Evidence Quality](evidence-quality) ·
  [Cost Explorer](cost-explorer)
- **Engineering:** [Architecture](architecture) ·
  [Backend and Database](backend-database) ·
  [Coding-Agent Accountability](agent-accountability) ·
  [Performance](performance) · [Failure Recovery](failure-recovery)
- **Security and deployment:** [Authentication and Roles](authentication-roles) ·
  [Security Boundaries](security-boundaries) · [Deployment](deployment)
- **Modulos demonstration:** [Practical Exercise](practical-exercise) ·
  [Capability Index](capability-index) · [Measured Results](measured-results) ·
  [Known Limitations](limitations)

## What is demonstrated, and what is not

Completed and measurable: natural-language dossier intake, source-bound fact
proposals, analyst verification, deterministic classification with citations,
independent reviewer approval, evaluation and cost accounting, failure
handling, audit, Docker demo distribution. Pending qualification: held-out
evaluation (blocked), external benchmark verdicts (prepared only),
independent legal accuracy (unmeasured), production deployment (not qualified).
See [Known Limitations](limitations) — no production regulatory qualification
is claimed anywhere in AIRCE.

## Canonical source

These pages are generated from `docs/help/` in the
[main repository](https://github.com/ernanhughes/aicre). Do not edit them
here; propose documentation changes against the canonical source and
re-synchronise. The same pages are served offline inside the application Help
page. Screenshots render from the main repository; when the application UI
changes, re-capture them there first.