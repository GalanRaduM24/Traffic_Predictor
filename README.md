# Urban Traffic Flow Forecasting with Graph Neural Networks

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/GalanRaduM24/Traffic_Predictor/blob/main/traffic_forecasting.ipynb)

Applied Machine Learning project comparing classical baselines, LightGBM, GRU, STGCN, and Graph WaveNet on **METR-LA** (Los Angeles motorway sensors) and **Cluj-Napoca** (HERE Maps urban segments) for 15-, 30-, and 60-minute traffic speed forecasting.

## Contents
- `traffic_forecasting.ipynb` — Full experiment notebook (EDA, baselines, LightGBM, GRU, STGCN, Graph WaveNet, resource profiling, graph analysis, and report)
- `traffic_forecasting_report.html` — Rendered HTML report (open directly in any browser)
- `data/metr_la/` — METR-LA dataset (`metr-la.h5`, `adj_mx.npy`, `adj_mx_mapping.json`, `sensor_locations.csv`)
- `data/here_romania/` — Pre-cached Cluj-Napoca matrix (`cluj_wide.npz`, `cluj_nodes.csv`)
- `figures/` & `results/` — Generated plots and evaluation CSVs

> **Note on `cluj.csv`:** The raw 317 MB `data/here_romania/cluj.csv` exceeds GitHub's 100 MB file limit and is omitted; the notebook loads the pre-cached `cluj_wide.npz` and `cluj_nodes.csv` directly.

## Running in Google Colab
Click the **Open In Colab** badge above, switch to a GPU runtime (**Runtime → Change runtime type → T4 GPU**), and run the cells. When opened in Colab, Cell 1 automatically clones this repository (including `data/`) into `/content/Traffic_Predictor`.
