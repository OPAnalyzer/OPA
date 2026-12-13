# Orbital Perturbation Analyzer — Public Edition

OPA is a Python/PyQt6 desktop engineering application for inspecting generic orbital propagation, perturbations, eclipse geometry, GEO station-keeping indicators, and reference comparisons.

This repository is the **Public Mode** distribution. The default demonstration uses fictional `SYNTHETIC/DEMO` spacecraft and reference trajectories. Bundled scientific kernels, Earth-orientation data, and Sun-outage comparison schedules have separate provenance documented in [DATA_PROVENANCE.md](DATA_PROVENANCE.md). The application contains no private operator package and starts locked on every launch.

> Engineering notice: OPA is an analysis and education tool. It is not flight-certified and does not generate spacecraft commands.

## Install and run

Python 3.14 is the verified environment. From PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python run_opa.py
```

On Windows, `run_opa.cmd` is an equivalent relative-path launcher and contains
no machine-specific Python or user-directory path.

The first launch needs no private data and no network connection. The bundled short-span JPL ephemeris and IERS EOP series support the public scientific demonstrations. A public TLE catalogue is optional and is downloaded only when the user requests an update.

## Public features

- `PROPAGATION`: live synthetic telemetry, perturbation analysis, orbital view, propagation, GEO operations, and reference validation.
- `ECLIPSE`: generic Earth/Moon occultation analysis and synthetic reference events.
- Normal and Windows XP-inspired Retro themes, Azerbaijani/English UI, and safe per-user settings persistence.
- One public synthetic GEO profile plus user-created local profiles.

## Test

```powershell
$env:QT_QPA_PLATFORM = "offscreen"
$env:PYTHONPATH = (Resolve-Path src)
python -m compileall -q src scripts
python scripts/check_public_release.py
python -m unittest discover -s src -p "test_*.py"
python scripts/headless_smoke.py
```

See [headless testing](docs/HEADLESS_TESTING.md) for DPI and visual-QA commands.

## Settings and private extensions

Live configuration is stored under Qt's per-user application configuration directory, not in this repository. Writes are atomic and schema-validated. Admin unlock state, passwords, package paths, private profiles, and recent private projects are never persisted in ordinary configuration.

The optional `ADMIN ACCESS` system accepts only an externally provisioned, device-bound, signed and encrypted data package. The repository includes a fictional content example, but no signing key, device enrollment, password, or usable package. See [Admin extensions](docs/ADMIN_EXTENSIONS.md) and the [threat model](docs/THREAT_MODEL.md).

## License

OPA's original code and project-owned assets are licensed under the GNU General Public License, version 3 only (`GPL-3.0-only`); see [LICENSE](LICENSE). Third-party dependencies and scientific data retain their own terms and attribution; see [data and dependency provenance](DATA_PROVENANCE.md). The project uses the GPLv3 licensing route for PyQt6. See the [publication checklist](docs/PUBLICATION_CHECKLIST.md) for release verification.

## Contributing

OPA is co-developed by [Jamal Damirov (@cwmall)](https://github.com/cwmall)
and [Altay (@altay1yusifov)](https://github.com/altay1yusifov).

## Demonstration

![OPA public synthetic demonstration](docs/images/public-demo.png)

After installation, run `python run_opa.py` to open the public demonstration.
Explore PROPAGATION and ECLIPSE with the bundled synthetic profile. See
[the demo guide](docs/DEMO.md) for a short walkthrough and screenshot reproduction.

See [the contribution guide](CONTRIBUTING.md) for bug reports, development checks,
and scientific-change requirements. Use synthetic examples when reporting bugs.
The project is early-stage; feedback and reproducible comparisons are welcome.
