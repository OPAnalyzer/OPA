# Codex for Open Source application preparation

Status: draft; not submitted.

- GitHub username: cwmall
- Repository: https://github.com/OPAnalyzer/OPA
- Role: choose primary or core maintainer according to actual responsibilities.
- Email: use the email associated with the applicant's ChatGPT account.

## Project description

I co-develop OPA (Orbital Perturbation Analyzer), a Python/PyQt6 desktop
application for orbital propagation, perturbation analysis, eclipse geometry,
GEO station-keeping indicators, and scientific visualization. Its public
distribution includes synthetic demonstrations, automated tests, CI, security
documentation, and reference-comparison workflows. The project is early-stage;
we do not yet claim broad adoption.

I would use Codex to improve regression coverage, investigate numerical and GUI
defects, review proposed changes, and maintain documentation and release checks.
Our intended users include students and researchers learning orbital analysis.

## Evidence to confirm before submission

- GPL-3.0-only was approved on 2026-12-13; retain supporting ownership records for bundled artwork.
- Confirm the applicant's GitHub-linked contributions and repository permissions.
- Link actual maintenance PRs and releases; do not invent review responsibilities.
- Add actual user feedback or educational usage only when independently supported.
- The repository snapshot has 22 commits, including 13 authored as Jamal Damirov.
  An author name alone is not proof of GitHub account control.

## Release preparation

The current application source declares 2.54.0, not 2.43.5. Do not publish an
older tag to describe the current tree. Prepare a release from a reviewed commit
after licensing and current validation are complete. Follow AGENTS.md for any
user-visible application release and derive the version from src/app_version.py.

## Community introduction draft

We are developing OPA, a Python/PyQt6 orbital-analysis desktop application with
synthetic examples for propagation, perturbations, and eclipse geometry. We
would appreciate reproducible feedback from students and researchers on setup,
clarity, and numerical comparisons. Repository: https://github.com/OPAnalyzer/OPA

Share this after a fresh installation is verified.
No community post or application has been sent by preparing this document.
