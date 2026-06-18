# Data Quality & Audit Report

## 1. Duplicate Records
* **Issue:** Found anomalous suffixes (`_DUP`) attached to standard order IDs in `orders.csv`. 
* **Treatment:** Stripped the `_DUP` suffix using string manipulation and dropped the resulting duplicate rows to ensure order counts and monetary totals remain accurate.

## 2. Missing Values
* **Issue:** The `rating` column in `orders.csv` contained missing values which would interfere with numerical aggregation.
* **Treatment:** Imputed missing ratings using the median rating score before applying any groupby or averaging functions. Unmapped categorical variables in `customers.csv` (like missing loyalty tiers) were left as 'None' or 'Unknown' as they represent a valid customer state.

## 3. Outliers
* **Issue:** Extreme high-value purchases (up to ₹24,789) were present in `gross_amount`.
* **Treatment:** Capped `gross_amount` at the 99th percentile. This prevents high-leverage outliers from heavily skewing future model weights and RFM monetary groupings.

## 4. Data Leakage Prevention (Critical)
* **Issue:** `orders.csv` contained future records bridging into the target window. 
* **Treatment:** Filtered the transaction history to strictly include orders where `order_date <= 2025-09-30`. Any data occurring after the snapshot date was removed prior to aggregating features.