# Superstore Sales Analysis (Python EDA)

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-EDA%20%26%20Cleaning-150458.svg)
![Matplotlib](https://img.shields.io/badge/Matplotlib%20%26%20Seaborn-Visualizations-orange.svg)

**Case Study:** [View Interactive Case Study on Portfolio](https://mahmoud-abdelhafez1.github.io/mahmoud-portfolio/projects/superstore-python-eda.html)

---

## 1. Project Overview
Exploratory data analysis (EDA) of the **Sample Superstore 2019** retail dataset (`9,994` line items across `5,009` orders) using Python, Pandas, NumPy, Matplotlib, and Seaborn. The notebook audits data quality, engineers time and shipping features, reviews numerical outliers using IQR, and summarizes commercial KPIs across categories, sub-categories, regions, and discount tiers.

## 2. Business Problem
High top-line retail revenue can conceal unprofitable product lines and margin-eroding discount levels. Stakeholders needed a structured analysis explaining which product categories, regions, and discount practices drive or weaken net profitability.

## 3. Dataset Description
- **Source File:** `data/Sample - Superstore 2019.xls` (`9,994` rows &times; `21` columns)
- **Key Fields:** `Order ID`, `Order Date`, `Ship Date`, `Ship Mode`, `Segment`, `City`, `State`, `Region`, `Category`, `Sub-Category`, `Sales`, `Quantity`, `Discount`, `Profit`.

## 4. Tools & Technologies
- **Python:** `pandas`, `numpy`, `xlrd`
- **Visualization:** `matplotlib`, `seaborn`
- **Environment:** Jupyter Notebook

## 5. Data Cleaning & Preparation
- Verified zero duplicate rows and converted `Order Date` and `Ship Date` to proper datetime types.
- Investigated the `11` missing `Postal Code` values (concentrated in Burlington, Vermont).
- Engineered analytical features: `Year`, `Month`, `Month Name`, `Day Name`, `Shipping Days`, `Profit Margin %`, `Sales per Item`, and `Sales Performance` tiers (`Low`, `Medium`, `High`).
- Audited numerical outliers with the **IQR method**, retaining valid high-value transactions so enterprise orders were not artificially dropped.

## 6. Key Performance Indicators

| KPI | Verified Value |
| --- | ---: |
| Total Sales | `$2,297,200.86` |
| Total Profit | `$286,397.02` |
| Profit Margin | `12.47%` |
| Total Orders | `5,009` |
| Average Discount | `15.62%` (`~16%`) |
| Top Category | `Technology` |

## 7. Key Findings
- **Technology Leads Performance:** Technology generates `$836,154` (`~36.4%` of sales) and `$145,455` in profit, whereas Furniture yields `$742,000` in sales with only `$18,451` in profit (`3.88%` average line margin).
- **High Sales vs. Profit Divergence:** `Copiers` deliver the highest sub-category profit (`+$55,617.82`), while `Tables` (`-$17,725.48`), `Bookcases` (`-$3,472.56`), and `Supplies` (`-$1,189.10`) operate at a net loss.
- **Discount Erosion:** `Discount` correlates negatively with `Profit` (`r = -0.22`); average order-line profit turns negative at `30%+` discounts (reaching `-$310.70` average loss at `50%` discount).
- **Regional & Annual Growth:** The **West** region drives the largest share of sales (`~31.6%`), and annual performance improved steadily to peak in **2019** (`$733,215` sales, `$93,439` profit).

## 8. Business Recommendations
- Audit pricing, freight costs, and promotional discounts on **Tables** and **Bookcases** to stop Furniture margin leakage.
- Cap aggressive promotional discounting above `20%`, where average transaction profitability turns negative.
- Focus Q4 inventory and marketing investment on high-margin Technology lines such as **Copiers** and **Phones**.

## 9. Dashboard Preview

### Category & Yearly Performance
![Dashboard 1](images/Dashbord1.png)

### Sub-Category Profitability & Shipping Margins
![Dashboard 2](images/Dashbord2.png)

### Monthly Trends, Correlations & Discount Impact
![Dashboard 3](images/Dashbord3.png)

## 10. Project Structure
```text
superstore-sales-analysis/
├── data/
│   └── Sample - Superstore 2019.xls
├── images/
│   ├── Dashbord1.png
│   ├── Dashbord2.png
│   └── Dashbord3.png
├── superstore_sales_analysis .ipynb
├── requirements.txt
└── README.md
```

## 11. How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/Mahmoud-Abdelhafez1/superstore-sales-analysis.git
   cd superstore-sales-analysis
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `superstore_sales_analysis .ipynb` in Jupyter Notebook or VS Code and run all cells from top to bottom.

## 12. Author
**Mahmoud Mohamed Abdelhafez** — Aspiring Data Analyst ([Portfolio](https://mahmoud-abdelhafez1.github.io/mahmoud-portfolio/) · [LinkedIn](https://www.linkedin.com/in/mahmoud-mohamed-abdelhafez))
