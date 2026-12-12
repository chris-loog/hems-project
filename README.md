ITS8080 Energy Data Science – HEMS project

Structure
data/ – training, forecast and optimization CSV files
notebooks/hems_project.ipynb – all code
figures/ – plots

How to run
bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/hems_project.ipynb

Run all cells from top to bottom. Random seeds are fixed in the first cell.

Author: Chris Andreas Loog