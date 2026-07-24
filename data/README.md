# Dataset

**Source:** [DataCo Smart Supply Chain for Big Data Analysis](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) (Kaggle), originally distributed by DataCo Global. 180,519 order-line records across ~53 columns covering customers, products, shipping, and financials for a global e-commerce operation.

**File expected here:** `DataCoSupplyChainDataset.csv` (`encoding='latin-1'`)

The raw CSV is **not committed to this repository** — it's a third-party dataset that comfortably exceeds the size where committing raw data to Git is good practice. Download it from the Kaggle link above and place it in this folder before running the notebook. `.gitignore` already excludes it.

See **[data_dictionary.md](data_dictionary.md)** for the full column-by-column reference, including every engineered feature used downstream.
