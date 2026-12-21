# Top Companies Stock Data

An exploratory notebook applying classification methods to historical stock data.

## Notebook

- [`top-10-global-companies-stock-data-20.ipynb`](top-10-global-companies-stock-data-20.ipynb)

## Run locally

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

The notebook expects `top_10_stock_data.csv` at `/kaggle/input/top-10-global-companies-stock-data-2024/top_10_stock_data.csv`. Obtain the dataset separately and change the path for a local run. Models in this notebook are an exploratory exercise, not investment advice or a forecasting system.

## Source and license

This version adapts a classification workflow also used in the Mushroom Overload notebook. The related [Kaggle notebook](https://www.kaggle.com/code/hossamfakher/classification-using-machine-learning) by Hossam Fakher lists Apache-2.0. See [LICENSE](LICENSE) for upstream terms. Saved outputs and environment metadata were removed.
