# Dairy Sales Analysis

## Project Overview

This project analyzes dairy sales, production, inventory, and revenue data to understand business performance and identify opportunities for improvement.

The project uses Python for data analysis and Power BI to create an interactive dashboard that presents key business metrics and insights.

## Tools and Technologies

* **Python** – Data analysis and calculations
* **Pandas** – Data manipulation and analysis
* **Matplotlib / Seaborn** – Data visualization
* **Jupyter Notebook** – Analysis environment
* **Power BI** – Interactive dashboard
* **GitHub** – Project hosting

## Project Workflow

1. Data loading and inspection
2. Data cleaning and preprocessing
3. Exploratory data analysis
4. Product-wise and location-wise sales analysis
5. Revenue and production analysis
6. Inventory and stock analysis
7. Production reduction scenario analysis
8. Business insights and recommendations
9. Power BI dashboard creation

## Power BI Dashboard

The dashboard contains two pages:

### Page 1: Business Overview

* Total revenue
* Total quantity sold
* Revenue by product
* Revenue by location
* Revenue by sales channel

### Page 2: Inventory and Operations

* Production vs. sales by product
* Stock excess by product
* Total production

## Key Insights and Recommendations

### Key Insights

* **Inventory Analysis:** Stock excess was calculated by subtracting the minimum stock threshold from the available stock quantity. Negative values indicate stock below the defined threshold and may require replenishment.
* **Stock Shortages:** The analysis identified records where stock levels were below their minimum stock thresholds. These records can help identify products and locations that need attention.
* **Production vs. Sales:** Comparing production quantity with recorded sales helps identify potential gaps between supply and demand.
* **25% Production Reduction Scenario:**

  * Original production: 2,165,322.74
  * Production after a 25% reduction: 1,623,992.055
  * Recorded sales: 1,073,011
  * Reduction in production: 541,330.685
  * Remaining production after recorded sales: 550,981.055

  In this hypothetical scenario, production remains above recorded sales even after a 25% reduction. This suggests potential for reducing excess production, subject to demand, inventory, and operational constraints.

### Recommendations

* Monitor stock levels regularly and identify products that fall below their minimum stock thresholds.
* Review production quantities against sales patterns to reduce the possibility of overproduction.
* Analyze product-wise and location-wise performance when planning production and distribution.
* Pay attention to shelf life and storage conditions to help reduce potential spoilage and wastage.
* Use the production-reduction scenario as a basis for further analysis rather than applying a fixed reduction without considering demand.

**Note:** The production-reduction scenario is an analytical simulation. It does not establish actual savings or confirm that a 25% production reduction would be suitable in practice. The dataset also contains quantities expressed in liters and kilograms, so combined quantity totals should be interpreted cautiously.



Dairy-Sales-Analysis/
│
├── README.md
├── dairy_analysis.ipynb
├── dairy_dataset.csv
├── dashboard/
│   ├── dashboard.pbix
│   └── screenshots/
│
└── visuals/