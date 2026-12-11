# UK Road Collision Analytics
[![CI](https://github.com/maryam843/uk-road-collision-analytics/actions/workflows/ci.yml/badge.svg)](https://github.com/maryam843/uk-road-collision-analytics/actions/workflows/ci.yml)

Road safety money often goes where the most crashes are counted, but busy roads have more crashes simply because more people drive on them. This project uses 15 years of official Department for Transport data for Great Britain (2005 to 2019) to find where each journey is actually most dangerous.

## Key results

- **The data matches the official figures exactly** in every year, checked against the government's published totals (table RAS0101) before any analysis.
- **Crash counts and risk point to different places.** On major roads, 174 of 273 count hotspots are also high-risk per vehicle-km. The other 99 are busy roads with normal risk, and a count map misses 81 high-risk places.
- **Severity is hard to predict before a crash.** The model ranks risk better than chance (the 10% of collisions it rates riskiest hold 17.4% of the serious ones), so it is a ranking aid, not a predictor for single crashes.
- **A simple baseline forecasts monthly collisions best** on 2017 to 2019; SARIMA did not beat it.

![Two maps of Great Britain on the same hexagons: hotspots of serious collision counts on the left, hotspots of serious collision risk per vehicle-km on the right](reports/figures/08_count_vs_rate_hotspots.png)

*Left: hotspots of killed or seriously injured (KSI) collision counts on all roads. Right: hotspots of KSI risk per vehicle-km on major roads. Interactive maps: [`hotspot_map.html`](reports/hotspot_map.html) and [`traffic_adjusted_map.html`](reports/traffic_adjusted_map.html) (download and open in a browser).*

**Tools:** Python, pandas, statsmodels, scikit-learn, LightGBM, SHAP, H3, PySAL (esda), folium, pytest, GitHub Actions

## Data

- **Source:** Department for Transport, [Road Safety Data (STATS19)](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data), 2,287,427 collisions from 2005 to 2019, with official totals from table [RAS0101](https://www.gov.uk/government/statistical-data-sets/reported-road-accidents-vehicles-and-casualties-tables-for-great-britain) and traffic counts from [DfT road traffic statistics](https://roadtraffic.dft.gov.uk/downloads).
- **Licence:** Open Government Licence v3.0, see [DATA_LICENSE.md](DATA_LICENSE.md).
- **Not in the repo:** the files are large, so `python -m src.download` fetches them at run time. See [data/README.md](data/README.md).
- **Kaggle copy not used:** notebook 00 audits a widely shared Kaggle copy of the same data and finds 2008 missing and duplicated 2012 rows.

## Approach

1. **Clean and reconcile:** decode every coded field with the DfT data guide, flag bad coordinates, and match the yearly totals to RAS0101 before any analysis.
2. **Hotspots:** H3 hexagons and Getis-Ord Gi\* hotspots, first by crash count, then by KSI per vehicle-km on major roads, matching each collision to the nearest traffic count on the same road.
3. **Severity model:** pre-crash features only, trained on 2005 to 2015 and tested on 2017 to 2019, compared with a base-rate baseline.
4. **Forecast:** SARIMA and ETS against two simple baselines, tested on 2017 to 2019.
5. **Patterns:** clusters of collision contexts and unusual days (notebooks 06 and 07).

## Limitations

- **Police-reported injury collisions only.** From about 2016 many forces changed how they record serious injuries, so part of the later rise in serious collisions comes from the new definition.
- **Risk per vehicle-km covers major roads only,** and most traffic flows there are DfT estimates rather than counts.
- **The severity signal is weak,** especially on urban 30 mph roads, where most collisions happen.

## How to run

Python 3.11. The full run needs about 2.6 GB of disk, 4.5 GB of RAM and 35 minutes on 4 CPU cores. No GPU.

```bash
git clone https://github.com/maryam843/uk-road-collision-analytics.git
cd uk-road-collision-analytics
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt jupyter==1.1.1
ruff check . && pytest -q          # same as CI, synthetic fixtures, no data needed
```

Full pipeline (`DATA_DIR` is optional; the default is `data/` in the repo):

```bash
export DATA_DIR=/path/to/data
python -m src.download
python -m src.clean
for nb in notebooks/0[1-8]_*.ipynb; do
  jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=3600 --output-dir out "$nb"
done
```

Notebook 00 needs the Kaggle CSV at `DATA_DIR/kaggle/ukroadaccident.csv`, supplied by hand; without it, its cells skip with a message.

## Repo structure

```text
uk-road-collision-analytics/
├── .github/workflows/ci.yml   install, ruff check, pytest on Python 3.11
├── src/                       download, clean, features, evaluate, spatial, traffic
├── notebooks/                 00 to 08, executed with outputs saved
├── tests/                     pytest suite on synthetic fixtures (tests/fixtures/)
├── reports/figures/           PNG figures from the notebooks
├── reports/results/           small result files from notebooks 00, 03 and 07
├── reports/*.html             2 interactive folium maps
├── data/README.md             where raw and processed data go (nothing committed)
├── DATA_LICENSE.md            OGL v3.0 attribution for the DfT data
└── LICENSE                    MIT licence for the code
```

## Licence and credits

- Code: MIT licence, see [LICENSE](LICENSE).
- Data: Contains public sector information licensed under the Open Government Licence v3.0. Source: Department for Transport, Road Safety Data (STATS19) and Road traffic statistics. See [DATA_LICENSE.md](DATA_LICENSE.md).
- Map tiles in the HTML maps: © OpenStreetMap contributors.
