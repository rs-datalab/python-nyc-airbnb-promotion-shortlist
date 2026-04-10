# NYC Airbnb Promotion Shortlist

## Overview

This project uses the NYC Airbnb 2019 dataset to identify listings that Airbnb could promote in a social media campaign. The notebook focuses on practical data cleaning, filtering, and simple reporting using Python and pandas.

The result is a shortlist of listings that meet a defined set of promotion criteria, along with supporting outputs such as borough counts and a separate luxury listing view.

## Objective

The goal of this project is to:

- clean the NYC Airbnb dataset for analysis
- apply campaign-style business rules to identify promotion-ready listings
- generate a shortlist of listings that look like strong “best deal” candidates
- produce simple outputs that can support campaign planning

## Dataset

**Source:** Kaggle — AB_NYC_2019.csv  
https://www.kaggle.com/datasets/venkatreddykonasani/ab-nyc-2019csv

The dataset includes listing-level information such as:

- price
- minimum nights
- review counts
- last review date
- availability
- borough and neighborhood information

## Tools

- Python
- pandas

## What This Project Does

The notebook follows a practical data-cleaning and filtering workflow:

- loads and inspects the NYC Airbnb dataset
- reviews missing data and its effect on analysis coverage
- removes incomplete and duplicate rows
- keeps only the columns needed for the business question
- converts `last_review` to datetime format
- applies promotion rules to identify eligible listings
- sorts shortlisted listings for easier review
- creates a borough-level count of shortlisted listings
- runs a separate bonus analysis for luxury listings in Brooklyn and Manhattan
- exports final outputs to CSV and text files

## Highlights

Results from this run include:

- total rows in the dataset: **48,895**
- rows remaining after dropping missing values: **38,821**
- listings potentially excluded due to incomplete data: **10,074**
- promotion-ready listings found: **554**

### Shortlist by borough

- Brooklyn: **231**
- Manhattan: **143**
- Queens: **133**
- Bronx: **29**
- Staten Island: **18**

### Bonus: Luxury analysis

Using the following criteria in Brooklyn and Manhattan:

- price **$1000+**
- minimum stay **1–2 nights**

Luxury listings found: **61**

## Outputs

Running the notebook creates:

- `nyc_airbnb_promotion_shortlist.csv` — final promotion shortlist
- `neighbourhood_counts.txt` — borough breakdown of shortlisted listings
- `nyc_airbnb_luxury_brooklyn_manhattan.csv` — luxury listings in Brooklyn and Manhattan

## Project Structure

```text
python-nyc-airbnb-promotion-shortlist/
├── notebooks/
│   └── nyc_airbnb_promotions_shortlist.ipynb
├── outputs/
│   ├── neighbourhood_counts.txt
│   ├── nyc_airbnb_luxury_brooklyn_manhattan.csv
│   └── nyc_airbnb_promotion_shortlist.csv
├── README.md
└── requirements.txt
```

## How to Run

1. Download `AB_NYC_2019.csv` from Kaggle.
2. Place the dataset in the project folder or update the path in the notebook.
3. Open the notebook in Jupyter Notebook, JupyterLab, or VS Code.
4. Run the notebook from top to bottom.
5. Review the exported files in the `outputs/` folder.

## Notes

- The shortlist uses `dropna()`, so listings with missing values in required fields are excluded.
- `last_review` is converted to datetime to support sorting and readability.
- The output is designed as a simple business shortlist rather than a predictive recommendation model.
- This project focuses on clear filtering logic and reporting outputs.

## Future Improvements

Potential next steps include:

- adding simple visualizations for shortlist distribution by borough or price
- testing alternative promotion criteria
- including room type or host concentration in the screening logic
- adding a scoring approach instead of a strict rules-only filter