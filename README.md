# ITS8080 Energy Data Science – HEMS project

Semester project for ITS8080 Energy Data Science (Tallinn University of Technology).
The notebook builds a data science workflow for a home energy management system (HEMS):
data dictionary and visualisation, time series decomposition, data cleaning and imputation,
feature engineering, baselines and walk-forward evaluation, statistical (AR) and machine learning
(gradient boosting) models, a 7-day rolling demand forecast with 80 % prediction intervals,
and a 24-hour linear optimisation of a home battery.

**View the notebook:** [nbviewer](https://nbviewer.org/github/chris-loog/hems-project/blob/main/notebooks/hems_project.ipynb)

## Structure

| Path | Content |
|---|---|
| `data/` | Dataset 253126: training, forecast and optimisation CSV files |
| `notebooks/hems_project.ipynb` | All code, Tasks 1–11 |
| `figures/` | Figures saved by the notebook |
| `requirements.txt` | Python packages |

## How to run

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/hems_project.ipynb
```

## Author

Chris Andreas Loog, 253126IAPM