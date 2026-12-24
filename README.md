# Crime Series Linkage

A team capstone exploring whether spatial, temporal and incident features can help flag homicide incidents that may belong to the same series. It is a decision-support idea only: it does not identify or rank suspects.

**Team:** Aiden Thakur, Evan Blem, Sierra Fairbanks

## Status

This repository holds the data download script, exploratory analysis and a draft design report. The similarity scoring and clustering described in the report are not in this repository yet.

## What the exploration found

- **CODE homicide extract:** 36,699 incidents, 20 US cities, 2007-2022. Coordinates and incident time are complete; location type is missing for about 49%. There is no victim information.
- **Murder Accountability Project data:** 638,454 records, 1980-2014, with a 70.2% clearance rate.

## Layout

    data/        homicide_data.csv (CODE extract)
    notebooks/   01_map_eda, 02_code_eda
    src/         download_homicides.py
    report/      main.tex (draft)

## Run it

    python -m venv .venv
    source .venv/bin/activate      # Windows: .venv\Scripts\activate
    pip install -r requirements.txt
    python src/download_homicides.py   # optional: rebuilds the CSV
    jupyter notebook notebooks/

`01_map_eda` also needs `data/HomocideData.csv`, which is not included ([download](https://www.kaggle.com/datasets/mrayushagrawal/us-crime-dataset)).

## Data sources

- [Crime Open Database](https://osf.io/zyaqn/), Matthew Ashby
- [US crime dataset on Kaggle](https://www.kaggle.com/datasets/mrayushagrawal/us-crime-dataset)
