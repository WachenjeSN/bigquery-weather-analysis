# BigQuery Weather Data Analysis

Exploring global daily temperature data with Google BigQuery and Python in Google Colab, and summarising seasonal patterns by fitting sine curves.

**Notebook:** `BigQuery_Weather_Data_Analysis.ipynb`

## Data

The notebook uses the BigQuery public dataset [`bigquery-public-data.noaa_gsod`](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=noaa_gsod&page=dataset) (NOAA Global Surface Summary of the Day). Temperatures are in °F.

## What it does

1. Selects weather stations with at least 90% temperature coverage in 2022 and maps them.
2. Plots daily average, maximum and minimum temperature for a chosen station (default: San Francisco International Airport), for 2022 and for 2005–2022.
3. Fits a sinusoidal model to daily average temperature with `scipy.optimize.curve_fit`, estimating amplitude, frequency, phase shift and mean.
4. Repeats the fit for a random sample of stations plus selected extreme ones, reporting annual temperature range and mean absolute error.
5. Writes the station summaries back to a BigQuery table.

## Requirements

- A Google Cloud project with BigQuery access ([BigQuery sandbox](https://cloud.google.com/bigquery/docs/sandbox) is a no-cost option, with limits)
- Google Colab
- Python packages: `pandas`, `numpy`, `scipy`, `plotly`, `chart_studio`, `google-cloud-bigquery`

## How to run

1. Open the notebook in Google Colab.
2. Run the setup cells and sign in to your Google account.
3. Replace the default `project_id` with your own project ID.
4. Run the remaining cells in order. Use the forms to change the station, years or sample size.

**Note:** Queries count towards your BigQuery usage, and sampling many stations can take hours. The final section creates or replaces a table in your project. The optional clean-up cell can delete the table or the whole dataset, so check its setting before running it.

## Credit and license

Based on a sample notebook by Alok Pattani, Copyright 2023 Google LLC, licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). This is not an official Google product.
