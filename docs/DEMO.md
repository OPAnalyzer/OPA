# Public demonstration

Install the pinned requirements following README.md, then run `python run_opa.py`.
No account, private package, or live spacecraft data is required for this demo.

1. Start with the bundled synthetic GEO profile in PROPAGATION.
2. Inspect the orbital view and the available propagation/perturbation pages.
3. Switch to ECLIPSE to explore occultation geometry.
4. Try the English/Azerbaijani languages and Normal/Retro themes.

The demonstration illustrates software behavior; it does not establish
flight readiness or independently validated numerical accuracy.

To reproduce the README screenshot in an isolated temporary configuration:

```powershell
python scripts/headless_smoke.py --screenshot docs/images/public-demo.png
```

The smoke script checks that admin access is locked, visits the public tabs,
exercises both languages and themes, and captures the initial public workspace.
