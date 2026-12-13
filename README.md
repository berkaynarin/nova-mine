# nova-mine

Detecting ultra-processed foods (NOVA group 4) from nutrition-table values,
using Open Food Facts data.

## Setup

Python 3.12 is used. On macOS, XGBoost also needs OpenMP: `brew install libomp`.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m ipykernel install --user --name nova-mine
jupyter lab
```

## Folder structure

| Folder | Contents | In git? |
| --- | --- | --- |
| `data/raw/` | Downloaded Open Food Facts export | No (only `.gitkeep`) |
| `data/interim/` | Filtered France subset, before cleaning | Yes |
| `data/processed/` | Cleaned data and train/test split | Yes |
| `notebooks/` | Numbered notebooks, one per project stage | Yes |
| `src/` | Reusable code, added once two notebooks need it | Yes |
| `reports/figures/` | Figures used in the paper | Yes |

Check the setup by running `notebooks/00_setup_check.ipynb`.
