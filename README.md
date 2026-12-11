# cropcast
Predicting crop yields from satellites and weather (Argentina, Brazil, USA).

## Setup
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp config/keys.env.example config/keys.env   # then fill in your keys
earthengine authenticate
```
You need a [USDA NASS Quick Stats API key](https://quickstats.nass.usda.gov/api) and a Google Earth Engine cloud project.

## Pipeline
Run the notebooks in `notebooks/` in this order:

1. `raw_data.ipynb` – download raw yield, weather and satellite data into `data/raw/`
2. `raw_usa_satellite.ipynb` – download USA satellite data
3. `assemble.ipynb` – build the modelling datasets in `data/final/`
4. `models.ipynb` – run experiments E1–E22 and write results to `results/`

`data/` (~15 GB) is not tracked in git as the notebook regenerates it. See [`data/README.md`](data/README.md) for every data source.

## Results
`results/` holds one CSV per experiment (`E*.csv`), the combined table `summary_fixed.csv`, SHAP importances (`shap_*.csv`), and summary plots (`summary_fixed_*.png`).

## License
MIT, see [LICENSE](LICENSE). Third-party data keeps its own terms.
