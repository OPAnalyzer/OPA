# Publication checklist

## Automated gate

- [x] `python scripts/check_public_release.py` passes with the external private denylist.
- [x] Full unit/GUI suite passes offscreen (130 tests on the release workstation).
- [x] DPI smoke matrix passes at 100%, 125%, 150%, and 200%.
- [x] A tracked-files-only fresh copy installs into a new virtual environment and launches.
- [x] No file is 100 MB or larger.
- [x] `git ls-files` inventory contains only intended public files.
- [x] GitHub secret scanning and push protection enabled on 2026-12-13.
- [x] Dependabot security updates enabled (verified on 2026-12-13).
- [ ] A dedicated dependency-review workflow has not been added.

## Manual legal/security gate

- [ ] Code ownership is confirmed for every source file.
- [ ] Authorship and redistribution rights are confirmed for the selected OPA emblem and mission-banner raster artwork.
- [x] GPL-3.0-only approved by the project owner on 2026-12-13; see LICENSE.
- [x] The PyQt6 GPLv3 licensing route is approved.
- [ ] NAIF acknowledgement/rules and USNO/IERS attribution are retained.
- [ ] All remaining release gates are reviewed before publishing a release (the repository is already public).
- [x] GitHub private vulnerability reporting enabled on 2026-12-13.
- [ ] Signing private keys, enrollment files, packages, passwords, and quarantine paths are outside Git and backed up securely.

## History gate

This supplied working tree had no `.git` directory, so previous commits could not be audited. If it is connected to an older repository, scan every commit and object before publication. If private data exists in history, make a verified backup and perform a reviewed history rewrite; do not delete history blindly.
