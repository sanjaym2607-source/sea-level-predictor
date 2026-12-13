# 🌊 Sea Level Predictor

![Python](https://img.shields.io/badge/Python-3.8%2B-blue) ![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458) ![License](https://img.shields.io/badge/License-MIT-green)

Analyses 130+ years of sea level data and uses **linear regression** to predict how much the sea level could rise by **2050**.

Built as part of the [freeCodeCamp Data Analysis with Python](https://www.freecodecamp.org/learn/data-analysis-with-python/) certification.

![Sea level plot](sea_level_plot.png)

## What it does

1. Loads `epa-sea-level.csv` (CSIRO adjusted sea level, 1880–2013).
2. Draws a **scatter plot** of sea level against year.
3. Fits a **line of best fit on all data** (1880 onward) and extends it to 2050.
4. Fits a **second line using only data from 2000 onward** and extends it to 2050.
5. Saves the chart as `sea_level_plot.png`.

## Results

| Line of best fit | Rise per year | Predicted sea level in 2050 |
|---|---|---|
| All data (1880–2013) | ≈ 0.063 inches | ≈ 10.2 inches |
| Since 2000 only | ≈ 0.166 inches | ≈ 15.4 inches |

The rate of rise since 2000 is roughly **2.6× faster** than the long-term average, which is why the green line climbs more steeply than the red one.

## Tech stack

- **Python** – core language
- **pandas** – reading and filtering the dataset
- **SciPy** (`linregress`) – linear regression
- **Matplotlib** – plotting

## Project structure

```
sea-level-predictor/
├── sea_level_predictor.py   # draw_plot(): the analysis and chart
├── main.py                  # runs the plot, then the tests
├── test_module.py           # unit tests
├── epa-sea-level.csv        # dataset
├── sea_level_plot.png       # generated chart
└── requirements.txt         # dependencies
```

## Getting started

```bash
# 1. Clone the repository
git clone https://github.com/sanjaym2607-source/sea-level-predictor.git
cd sea-level-predictor

# 2. (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the project (draws the plot and runs the tests)
python main.py
```

## Running the tests

`main.py` runs the tests automatically. You can also run them directly:

```bash
python -m unittest test_module
```

## Acknowledgements

- Project brief and tests by [freeCodeCamp](https://www.freecodecamp.org/).
- Data: CSIRO adjusted sea level, from the dataset provided by freeCodeCamp.

## License

The code I wrote for this project (my solution) is released under the [MIT License](LICENSE).

The project template, `main.py`, `test_module.py`, and the dataset (EPA / CSIRO / NOAA) come from freeCodeCamp or the original data sources. They are not covered by my license and remain the property of their respective owners.
