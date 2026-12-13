# Contributing to OPA

OPA is maintained at https://github.com/OPAnalyzer/OPA and licensed under
GPL-3.0-only. Contributions must be compatible with this license. Preserve
third-party notices and see DATA_PROVENANCE.md for bundled data and dependencies.

## Report a problem

Open an issue with the application version, operating system, Python version,
steps to reproduce, expected result, actual result, and relevant traceback.
Use synthetic data for a minimal example. Report security problems through
SECURITY.md instead of a public issue.

## Propose a change

Discuss substantial changes in an issue first. Branch from main and keep pull
requests focused. Explain the problem, the change, and the checks performed.
For orbital calculations, document units, reference frames, time scales, sources,
and numerical tolerances. Include a regression test for a corrected defect.
Never include operator data, credentials, signing keys, or private packages.

## Development checks

Follow README.md to create an environment and install pinned requirements.
Run its compile, public-release, unit-test, and headless smoke commands.
For GUI changes, also follow docs/HEADLESS_TESTING.md and attach screenshots
made with the bundled synthetic profile.

The only application version source is src/app_version.py. Follow AGENTS.md
when preparing an application release. Documentation-only changes do not
claim a new application version or a tested binary release.
