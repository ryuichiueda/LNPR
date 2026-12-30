# how to use Jupyter Notebook 7 with venv

1. execute the following command sequence in `LNPR` repository.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install ipykernel notebook matplotlib scipy ipympl ipywidgets pandas seaborn
python -m ipykernel install --user --name=lnpr --display-name "Python (.venv)"
```

2. use the following command to launch Jupyter Notebook

```bash
python -m notebook
```
