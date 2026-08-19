# 🍷 Product Cluster Analysis

Optimize inventory, marketing, and product mix decisions by grouping similar beverage products for deeper market analysis.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?logo=scikitlearn)
![Status](https://img.shields.io/badge/status-active-success)

> **Note:** Replace repository links and image paths with your actual project URLs once uploaded to GitHub.

---

## 📌 Overview

The beverage market is highly diverse: while alcoholic categories remain market leaders, non-alcoholic and specialty segments are showing rising demand. This project builds an end-to-end data processing and machine learning pipeline to group retail and warehouse beverage data into actionable clusters. 

By analyzing specific attributes across diverse categories—including Wine, Beer, Kegs, Liquor, Non-Alcohol, REF, and Dunnage—this tool helps stakeholders understand consumer preferences, isolate market trends, and optimize logistical decisions.

---

## 🎯 Key Findings & Insights

Through the use of K-Means clustering, the analysis revealed significant market patterns:

* **Distinct Categorical Groupings:** Clear, distinct clusters were identified for wine, beer, kegs, liquor, non-alcohol, dunnage, and REF.
* **Unique Market Trends:** Liquor and wine clusters demonstrated unique trends and segmentations compared to other alcoholic beverages.
* **Functional Segmentation:** Logistics-related products (Dunnage and REF) stood completely apart from consumable beverages due to their distinct functional roles.
* **Attribute Similarities:** The clustering successfully mapped similarities in product attributes, highlighting clear divides between alcoholic and non-alcoholic categories.

---

## 🧠 What This Project Demonstrates

This notebook showcases advanced data wrangling, feature engineering, and unsupervised machine learning:

* **Advanced Text Parsing (Regex):** Extracted precise volume metrics (ML, OZ, Liters) and multi-pack unit counts directly from unstructured `ITEM DESCRIPTION` strings.
* **Data Imputation & Standardization:** Dynamically calculated missing liquid volumes using standard conversion constants (e.g., `ML_PER_OZ = 29.5735`, `ML_PER_LITER = 1000`) to ensure dataset completeness.
* **Entity Cleaning:** Systematically stripped corporate suffixes (`INC`, `LLC`, `CORP`, etc.) from supplier names to create unified categorical groupings.
* **Robust Preprocessing:** Handled categorical variables using `LabelEncoder` and mitigated the impact of outliers on numerical sales data using `RobustScaler`.
* **Unsupervised Clustering:** Deployed K-Means clustering to segment the product mix, utilizing Principal Component Analysis (PCA) and Silhouette Scores for model evaluation and visualization.
* **Correlation Tracking:** Generated Seaborn heatmaps to track statistical relationships between retail sales, warehouse transfers, and product volumes.

---

## 📂 Dataset Information

**Source:** `Warehouse_and_Retail_Sales1.csv`

| Feature Set | Columns Used |
| :--- | :--- |
| **Temporal Data** | `YEAR`, `MONTH` |
| **Sales Metrics** | `RETAIL SALES`, `RETAIL TRANSFERS`, `WAREHOUSE SALES` |
| **Engineered Features** | `ml_amount`, `oz_amount`, `total_units`, `item_name`, `SUPPLIER_NEW` |

> *Place `Warehouse_and_Retail_Sales1.csv` in your working directory or Colab environment before running the pipeline.*

---

## 📈 Business Implications

Applying clustering insights directly impacts the bottom line by driving strategic decision-making:

1. **📊 Data-Driven Inventory Management:** Align stock levels and warehouse operations with actual cluster demand patterns.
2. **🤝 Enhanced Cross-Selling Strategies:** Identify complementary beverage products to create bundled promotions.
3. **🏪 Optimized Product Placement:** Strategically organize physical and digital shelves based on cluster similarities.
4. **🍷 Refined Product Mix Decisions:** Focus marketing and procurement on high-performing clusters to maximize overall sales.

---

## 🛠️ Tech Stack

| Category | Tools & Libraries |
| :--- | :--- |
| **Data Manipulation** | `pandas`, `numpy`, `re` (Regex) |
| **Machine Learning** | `scikit-learn` (`KMeans`, `LabelEncoder`, `RobustScaler`, `PCA`) |
| **Visualization** | `matplotlib`, `seaborn`, `plotly.express` |
| **Environment** | Jupyter Notebook / Google Colab |

---

## 🚀 Setup & Usage

### Option 1 — Run in Google Colab (Recommended)
1. Click the **"Open In Colab"** badge at the top of this file.
2. Upload `Warehouse_and_Retail_Sales1.csv` to the active Colab session `/content/` directory.
3. Run all cells sequentially (**Runtime → Run all**).

### Option 2 — Run Locally
```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/Product_Cluster_Analysis.git
cd Product_Cluster_Analysis

# 2. Create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install required dependencies
pip install pandas numpy matplotlib seaborn scikit-learn plotly

# 4. Launch Jupyter Notebook
jupyter notebook Product_Cluster_Analysis.ipynb
```

---

## 🗺️ Next Steps & Future Analysis

* Conduct deeper analytical dives into category-specific trends (e.g., zooming in exclusively on the Liquor segment).
* Explore more advanced clustering algorithms (like DBSCAN or Hierarchical Clustering) for enhanced sub-segmentation.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome. Feel free to check the [issues page](https://github.com/Rohan_Rg30/Predicting_Hotel_Reservation_Cancellations/issues) or open a pull request.

## 📜 License

**© Spinnaker Analytics**. All rights reserved.
This project was assigned by Spinnaker Analytics and is the property of Spinnaker Analytics. It is shared publicly on GitHub for portfolio/demonstration purposes only. No part of this code, dataset pipeline, or documentation may be copied, redistributed, or used commercially without written permission from Spinnaker Analytics.

## 🙋 Author

**Rohan Gaikwad — Data Scientist** - [LinkedIn](https://www.linkedin.com/in/rohan-gaikwad-8b1976418)

---
<p align="center">⭐ If you found this project useful, consider giving it a star!</p>
