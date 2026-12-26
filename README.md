<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/dataviz-dark.svg"><img src="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/dataviz-light.svg" width="100%" alt="Data Visualizer. Upload a CSV file and explore it with charts."></picture>

# Data Visualizer

A small Streamlit app for exploring CSV files. It shows a preview of the data, missing values and summary statistics, and can create scatter, line, bar, distribution, count and box plots. Sample datasets are included.

## How it works

```mermaid
flowchart LR
    A["Sample CSVs or user upload"] --> B["Validation"]
    B --> C["Pandas DataFrame"]
    C --> D["Dataset profile"]
    C --> E["Chart controls"]
    E --> F["Seaborn / Matplotlib figure"]
    F --> G["Streamlit dashboard"]
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run main.py
```

Uploads are limited to 25 MB. This can be changed with `MAX_UPLOAD_SIZE_MB`.

To run the tests, set `PYTHONPATH=src` and run `pytest -q`.

## Project structure

```text
data-visualizer/
|-- main.py                  # Streamlit entrypoint
|-- requirements.txt
|-- README.md
|-- .gitignore
|-- data/                    # sample CSV files
|-- src/
|   `-- data_visualizer/
|       |-- app.py           # UI orchestration
|       |-- config.py        # paths and limits
|       |-- data_io.py       # CSV loading and upload validation
|       |-- profiling.py     # reusable data profile logic
|       `-- plots.py         # chart validation and rendering
|-- tests/
|   |-- test_plots.py
|   `-- test_profiling.py
`-- .github/workflows/ci.yml
```

## Possible improvements

- Downloadable reports
- Correlation heatmaps
