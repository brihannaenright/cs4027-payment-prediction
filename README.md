# Card or cash? Predicting how a NYC yellow-taxi trip is paid

CS4207 group project. A classifier that predicts whether a yellow-taxi trip is paid by **card** (`payment_type` 1) or **cash** (`payment_type` 2), using data and task parallelism.

## What's in here

| Path                             | What it is                                                                 |
| -------------------------------- | -------------------------------------------------------------------------- |
| `notebooks/taxipay_pipeline.ipynb` | The project. Sections 0–5, covering setup, cleaning, feature extraction, model training, evaluation and reproducibility. |
| `results/taxipay_pipeline_executed.ipynb`, `results/taxipay_pipeline.html` | **The final run, with outputs.** Rockhill, all 33 months and 100% of trips (model search on a 10% sample). Start here to see the results. |
| `results/taxipay_pipeline_executed 5%.ipynb` | Earlier run on a 5% sample of January to September 2026. The poster's figures come from this run. |
| `results/taxipay_pipeline_executed 30%.ipynb` | Earlier run on a 30% sample of all 33 months (25.8M training trips), with the model search on all of that sample. |
| `requirements.txt`               | The libraries the notebook needs                                           |
| `scripts/`                       | Two scripts for running the notebook on Rockhill                           |
| `data/`, `prepared/`, `results/` | Created when the notebook runs (`data/` and `prepared/` are not committed) |

## Decisions

- **Data**: yellow taxi, January 2024 to September 2026 (33 months), in `/home/cs4207/data` on Rockhill. Other months are downloaded from the TLC site.
- **Split by time**: train January 2024 to June 2026, validate July 2026, test August and September 2026.
- **Sampling**: Rockhill keeps every trip (86M training trips) for cleaning, features, the final model and testing. The model search compares the 11 candidates on a fixed 10% sample of train, because running every candidate on all 86M trips ran out of memory on Rockhill; the best candidate is then refit on all of train. The laptop check keeps 2%, training on January 2026, validating on February and testing on March.
- **Label**: `is_cash` = 1 for cash, 0 for card. Other payment codes are dropped. Cash is the minority class, so we report precision, recall, F1 and PR-AUC for cash, not just accuracy.
- **Leakage**: `tip_amount` and `total_amount` are never used. The data records card tips automatically, while tips for cash aren't. This would end up telling our model the answer.

## Setting up the environment

1. **Clone and install:**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```

Open `notebooks/taxipay_pipeline.ipynb`, select your Python environment, then restart the kernel and run all cells. Start the kernel from the repository root or a folder inside it.

The notebook saves downloads to the repository-root `data/` folder, cleaned and feature tables to `prepared/`, and reports and plots to `results/`. It also reuses existing downloads in `notebooks/data/`. Section 0 prints the environment and configuration and saves them to `results/00_run_info.json`.

On Rockhill, run `bash scripts/run_notebook.sh` from the repository root to save the executed notebook and HTML report in `results/`.


### Reproducing the results

The notebook uses Python 3.12 and the dependencies listed in `requirements.txt`.

On a local machine, the notebook uses January to March 2026, sampling 2% of trips from each month. On Rockhill, it uses all 33 months, January 2024 to September 2026, with every trip (the model search uses a 10% sample of train).

All configuration settings, including the random seed and maximum worker count, are defined in Section 0. The notebook records the Python environment, hardware details and experiment configuration in `results/00_run_info.json`.

To reproduce the results, install the dependencies, restart the notebook kernel and run all cells in order. The notebook saves cleaned datasets to `prepared/` and experimental results to `results/`.

On Rockhill, `bash scripts/run_notebook.sh` executes the full notebook and saves an executed notebook and HTML report. The script also records execution logs in `logs/`.