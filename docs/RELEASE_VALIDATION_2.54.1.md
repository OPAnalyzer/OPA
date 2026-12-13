# 2.54.1 validation

Executed on Windows with Python 3.14 in a freshly created virtual environment
on 2026-12-13, installing requirements.txt without changing pinned dependencies.

- Compile check: passed for src, scripts, and run_opa.py.
- Dependency check (`pip check`): passed.
- Unit/GUI suite: 156 tests passed in 95.265 seconds, QT_QPA_PLATFORM=offscreen.
- Public-release scan: passed (no external private denylist supplied).
- Headless smoke: passed at 100%, 125%, 150%, and 200% scale.
- Screenshot: captured from a locked synthetic session and visually inspected;
  see images/public-demo.png.
- Git diff whitespace check: passed.

These checks do not constitute flight certification, independent numerical
validation, a complete history/asset-rights audit, or evidence of user adoption.
GitHub Actions provides the separate Windows/Linux CI record for the release.
