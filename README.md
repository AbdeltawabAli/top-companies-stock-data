# Top Companies Stock Data

Historical stock table exploration with classification examples, not a forecasting service.

## How it works

1. Load the historical table and inspect distributions and missing values.
2. Apply feature imputation, encoding, or scaling as defined in the notebook.
3. Compare decision-tree and random-forest classification on the experiment's own split.

## Run locally

**Stack:** Python, Jupyter Notebook. See [requirements.txt](requirements.txt) for the project libraries.

1. Open a local copy of the repository in a terminal.
2. Get an authorized `top_10_stock_data.csv` and update the Kaggle directory reference in the notebook.
3. Install the dependencies and start Jupyter:

   ```bash
   python -m pip install -r requirements.txt
   jupyter notebook top-10-global-companies-stock-data-20.ipynb
   ```

4. Select the notebook you want to run, review any platform-specific paths or setup cells, then execute it from the top. Previously saved outputs are not required.

## Repository layout

- [`LICENSE`](LICENSE): License and its terms.
- [`requirements.txt`](requirements.txt): Python dependencies.
- [`top-10-global-companies-stock-data-20.ipynb`](top-10-global-companies-stock-data-20.ipynb): Project notebook.

## Scope

No data or saved findings are bundled. The classification setup does not show that future prices can be predicted and is not investment advice.

## Source and license

This version adapts a classification workflow also used in the Mushroom Overload notebook. The related [Kaggle notebook](https://www.kaggle.com/code/hossamfakher/classification-using-machine-learning) by Hossam Fakher lists Apache-2.0. See [LICENSE](LICENSE) for upstream terms. Saved outputs and environment metadata were removed.
