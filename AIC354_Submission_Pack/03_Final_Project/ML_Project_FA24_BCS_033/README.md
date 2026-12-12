# ML_Project_FA24_BCS_033: reproduction of Dubey, Choudhary & Sharma (2021)

Fatima Khan, FA24-BCS-033, Section B. Course: Machine Learning Fundamentals (AIC354).

Paper: A. K. Dubey, K. Choudhary, R. Sharma, "Predicting Heart Disease Based on Influential Features with Machine Learning", Intelligent Automation & Soft Computing 30(3), 929-943, 2021. https://doi.org/10.32604/iasc.2021.018382

Everything is in one notebook: `ML_Project_FA24_BCS_033.ipynb` (already executed, outputs visible).

## Run on Google Colab (CPU runtime is enough)

1. Put this folder in a public GitHub repo (keep `data/raw/` and `results/`).
2. In Colab: File > Open notebook > GitHub, paste the repo address, open the notebook.
3. In the first code cell set `REPO_URL = "https://github.com/<user>/<repo>.git"`. The notebook clones the repo, so the data and cached results are available. (Alternative: set `DATA_BASE_URL` to the raw address of `data/raw`, or upload the two data files when prompted.)
4. Optional GPU: Runtime > Change runtime type > T4 GPU > Save. Colab restarts, so run all cells again. The models use scikit-learn (CPU), so results do not change; section 1b only shows the runtime and a GPU demo. Colab does not guarantee a GPU.
5. Runtime > Run all. With the cached `results/` folder the notebook finishes in a couple of minutes; deleting the cache recomputes the 30 repeated runs (about 9 minutes on one CPU core).

## Run locally

`pip install -r requirements.txt`, then open the notebook in Jupyter from this folder and run all cells.

## Contents

- `data/raw/`: unmodified UCI files (Heart Disease/Cleveland, Statlog Heart). Sources: https://archive.ics.uci.edu/dataset/45/heart+disease and https://archive.ics.uci.edu/dataset/145/statlog+heart (CC BY 4.0).
- `results/`: cached repeated runs and `comparison_tables.xlsx`.
- `figures/`: all figures.
- `requirements.txt`: library versions used.

Seeds and configuration are in the notebook's configuration cell (seed 42; repeats 0-29).

AI-assistance disclosure: Claude (Anthropic) helped write the code and documentation; every reported result comes from executing the notebook.
