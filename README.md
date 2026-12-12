# BasketDNA: Customer & Product Segmentation for Quick-Commerce

**Status:** Work in progress

## Dataset

This project uses real order data from Instacart, a US online grocery delivery app, shared on Kaggle with customer details removed. Download the 6 CSV files from [Kaggle](https://www.kaggle.com/datasets/psparks/instacart-market-basket-analysis). They aren't included here because of their size.

| Table | What it tells us |
|---|---|
| `orders` | Who placed each order and when (day, hour, days since the previous order) |
| `order_products__prior` | Which products were in each customer's earlier orders |
| `order_products__train` | Which products were in each customer's latest order |
| `products` | Each product's name, aisle and department |
| `aisles` | Names of the 134 aisles (narrow product categories) |
| `departments` | Names of the 21 departments (broad product categories) |

Full description of every table and column: [docs/data_dictionary.md](docs/data_dictionary.md)

## Project structure

- **data/**: dataset files, not included in the repo ([download from Kaggle](https://www.kaggle.com/datasets/psparks/instacart-market-basket-analysis))
- **docs/**: [data_dictionary.md](docs/data_dictionary.md), full description of all tables and columns
- **notebooks/**:
    - [00_load_and_save.ipynb](notebooks/00_load_and_save.ipynb): loads the CSVs and converts them to Parquet
    - [01_eda.ipynb](notebooks/01_eda.ipynb): explores how often and when customers order, basket sizes, top departments and aisles, and reorder rates
- **reports/figures/**: charts
- **src/**: reusable code
- [requirements.txt](requirements.txt): Python packages needed

## Setup

1. Clone the repository and create a virtual environment (Python 3.11):
   ```
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. Download the 6 CSV files from [Kaggle](https://www.kaggle.com/datasets/psparks/instacart-market-basket-analysis) into **data/raw/**.
3. Run **notebooks/00_load_and_save.ipynb** to convert them to Parquet.
4. Open **notebooks/01_eda.ipynb** to explore the data.