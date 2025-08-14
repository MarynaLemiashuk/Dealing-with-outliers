## **Price Distribution and Outlier Handling**

This snippet visualizes and cleans the **Price** feature in the dataset.

**Steps:**
1. Plot the distribution of `Price` using **Seaborn's `displot`** to understand its spread and shape.
2. Calculate the **99th percentile** (`quantile(0.99)`) to identify extreme outliers.
3. Filter out values above this threshold to create a cleaned dataset (`data_1`).
4. Use `describe(include='all')` to summarize the cleaned data with statistics for all columns.

**Purpose:**
- Helps **detect and remove outliers** in the target variable.
- Provides a **more robust dataset** for analysis and modeling.
