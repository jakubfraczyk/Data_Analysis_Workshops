# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is an educational data science repository ("Descriptive Statistics with Python") containing Jupyter notebooks and supporting data files. There is no backend/frontend application — the primary artifacts are `.ipynb` notebooks and a static MyST site.

### Running notebooks

- JupyterLab: `jupyter lab --no-browser --ip=0.0.0.0 --port=8888 --ServerApp.token=""`
- Execute a notebook headlessly: `jupyter execute <notebook>.ipynb --kernel_name=python3`
- The `~/.local/bin` directory must be on `PATH` for the `jupyter` command to work.

### Building the static site

- Install `mystmd` globally: `npm install -g mystmd`
- Build: `myst build --html` (output in `_build/html/`)

### Known issues

- `09-univariate.ipynb` has a pre-existing syntax error (Unicode en-dash U+2013 in a code cell). It will fail headless execution.
- `10-bivariate.ipynb` requires the `dfcorrs` git submodule which is not populated by default. It will fail on the cell that imports `dfcorrs.cramersvcorr`.
- `02-piping.ipynb` and `Report1.ipynb` use `dfply` which is installed but may have compatibility issues with newer pandas versions.
- Some notebooks (e.g. `airbnb.ipynb`) emit a JSON validation warning about `jetTransient` metadata from JetBrains IDEs; this does not affect execution.

### Linting

- No linter is configured in the repo. You can use `ruff check` for ad-hoc Python linting but expect false positives from solution snippet files in `solutions/`.

### Dependencies

- `requirements.txt` lists core packages (pandas, numpy, matplotlib, seaborn, altair, vega_datasets, jupyterlab_myst).
- Additional packages needed by notebooks: `scipy`, `plotly`, `scikit-learn`, `statsmodels`, `tabulate`, `missingno`, `dfply`, `pyjanitor`, `skimpy`, `yfinance`, `pmdarima`, `pyarrow`, `openpyxl`.
- All are installed by the update script via pip.
