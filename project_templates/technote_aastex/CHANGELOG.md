# Change log

## 2026-12-15

- Add `.github/workflows/authorsupdate.yaml` and a `make authors.yaml` target to rebuild the author list from a Google signup form. The nightly cron is commented out until the form and GitHub secrets are set up.
- GitHub Actions: run lander through `make lander`, which installs it from `requirements-lander.txt` in its own uv virtual environment (lander<2 needs setuptools<81 and six).
- Makefile: add `flat` target, which calls `lsst-texmf/bin/flatten.py` to produce a flattened submission directory (single expanded .tex, bibliography of cited entries only, class/style/figure files) and `authors.txt` target for the arXiv author list.
- Makefile: run the lsst-texmf helper scripts (`flat`, `authors.tex`, `authors.txt`, ...) with `$(UV_RUN) python` (`uv run`), as in RTN-115.
- GitHub Actions: install uv and the lsst-texmf requirements on the runner and build `authors.tex` there before the docker TeX build; update to `actions/checkout@v7`, `actions/setup-python@v7` and `docker/login-action@v4`.
- Makefile: add `authors.csv` target for the AAS author upload CSV.

## 2024-04-04

Migrate to AASTeX 6.31.

## 2020-06-05

Switch to GitHub Actions for continuous integration and deployment, replacing Travis CI.

## 2019-11-05

Updated the AURA copyright to "Association of Universities for Research in Astronomy, Inc. (AURA)."
