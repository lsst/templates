# Change log

## 2026-12-15

- Add `.github/workflows/authorsupdate.yaml` and a `make authors.yaml` target to rebuild the author list from a Google signup form. The nightly cron is commented out until the form and GitHub secrets are set up.
- Load the `orcidlink` package, which the lsst-texmf generated authors.tex now uses.
- GitHub Actions: run lander through `make lander`, which installs it from `requirements-lander.txt` in its own uv virtual environment (lander<2 needs setuptools<81 and six).
- Makefile: add `flat` target, which calls `lsst-texmf/bin/flatten.py` to produce a flattened submission directory (single expanded .tex, bibliography of cited entries only, class/style/figure files) and `authors.txt` target for the arXiv author list.
- Makefile: run the lsst-texmf helper scripts (`flat`, `authors.tex`, `authors.txt`, ...) with `$(UV_RUN) python` (`uv run`), as in RTN-115.
- GitHub Actions: install uv and the lsst-texmf requirements on the runner and build `authors.tex` there before the docker TeX build; update to `actions/checkout@v7`, `actions/setup-python@v7` and `docker/login-action@v4`.

## 2024-08-30

Creation
