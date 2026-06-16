# Retail Intelligence & Market Basket Analysis

## Project Overview
This project simulates a real-world consulting engagement for a retail company operating both physical stores and an online grocery platform. The company had accumulated large volumes of transactional sales data but lacked visibility into customer purchasing behavior, product relationships, customer value, and cross-selling opportunities.

**Objective:** Transform raw transactional data into actionable business intelligence through data analysis, customer segmentation, market basket analysis, and data-driven recommendations.

## Key Business Questions Answered
- **Sales Performance:** Which products drive the highest sales activity? Which departments generate the most revenue?
- **Customer Behavior:** How do customers purchase over time? Which customers provide the greatest business value? Which customer segments require retention strategies?
- **Product Relationships:** Which products are frequently purchased together? What cross-selling opportunities exist?
- **Decision Making:** How should products be placed? Which promotions should be created? How can inventory planning be improved?

## Dataset
**Source:** [Instacart Online Grocery Shopping Dataset](https://www.kaggle.com/datasets/psparks/instacart-market-basket-analysis) (Kaggle)

**Size:** 3.4M+ transactions | 206K+ customers | 49.7K+ products

**Tables:**
- `orders.csv` - Order metadata (timing, customer ID)
- `products.csv` - Product names with department/aisle mapping
- `departments.csv` - Department names
- `aisles.csv` - Aisle names
- `order_products__prior.csv` - Historical purchase data
- `order_products__train.csv` - Test purchase data

## Methodology

### 1. Data Understanding & Validation
- Explored table relationships and data quality
- Confirmed no missing value imputation needed (NaN values in `days_since_prior_order` were valid for first orders)
- No duplicates found across key tables

### 2. Exploratory Data Analysis (EDA)
- Analyzed product popularity, department performance, and temporal patterns
- Identified peak shopping times and top-selling products

### 3. Feature Engineering
- Created transaction baskets for market basket analysis
- Built customer metrics for RFM segmentation

### 4. Market Basket Analysis (Apriori Algorithm)
- Discovered product associations using support, confidence, and lift metrics
- Identified the strongest product pairs for cross-selling opportunities

### 5. Customer Segmentation (RFM Analysis)
- Segmented customers based on Recency, Frequency, and Monetary value (frequency used as proxy)
- Created 7 distinct customer segments with tailored retention strategies

### 6. Business Recommendations
- Converted findings into actionable business decisions
- Provided recommendations for product bundling, promotions, and customer retention

## Key Findings

### Top Products & Departments
| Rank | Product | Orders |
|------|---------|--------|
| 1 | Banana | 491,291 (14.9% of baskets) |
| 2 | Bag of Organic Bananas | 394,930 |
| 3 | Organic Strawberries | 275,577 |

**Top Department:** Produce (29% of order volume)

### Temporal Patterns
- **Peak Day:** Sunday
- **Peak Hour:** 10 AM
- **Average Basket Size:** 10.1 items

### Strongest Product Associations
| Rule | Lift | Confidence |
|------|------|------------|
| Organic Cilantro → Limes | 5.89 | 25.6% |
| Organic Onion → Organic Garlic | 5.78 | 19.6% |
| Limes → Large Lemon | 4.07 | 19.3% |

### Customer Segments
| Segment | Count | % | Avg Orders | Action Priority |
|---------|-------|---|------------|-----------------|
| Hibernating | 65,490 | 31.8% | 6.3 | Re-engagement |
| Loyal | 39,449 | 19.1% | 21.8 | Rewards |
| At Risk | 35,999 | 17.5% | 19.2 | **Urgent** |
| Champions | 26,248 | 12.7% | 46.0 | VIP Program |

### Reorder Behavior
- **Highest Reorder Rate:** Whole Organic Milk (91.4%)
- **Banana Reorder Rate:** 83.9%
- **Insight:** High reorder products are ideal for subscription models

## Business Recommendations

### Immediate Actions (0-30 Days)
1. **Product Placement:** Place Organic Cilantro next to Limes in the produce section
2. **Bundle Creation:** Launch "Soup Starter Kit" (Onion + Garlic) at 10% discount
3. **Customer Targeting:** Re-engagement campaign for 65,490 hibernating customers

### Strategic Initiatives (30-90 Days)
1. **Loyalty Program:** VIP tier for 26,248 Champion customers
2. **Subscription Model:** Auto-delivery for high-reorder items (milk, bananas)
3. **Time-based Promotions:** Sunday morning flash sales (peak 10 AM)

### Long-term Opportunities (90+ Days)
1. **Recommendation Engine:** Deploy personalized recommendations based on association rules
2. **Inventory Optimization:** Guaranteed stock for top 20 produce items
3. **Cross-sell Automation:** Real-time offers for complementary items

## Technical Stack
- **Data Analysis:** Python (Pandas, NumPy, Scikit-learn)
- **Market Basket Analysis:** Apriori algorithm (mlxtend)
- **Customer Segmentation:** RFM analysis
- **Visualization:** Matplotlib, Seaborn
- **Business Intelligence:** Power BI Dashboard
- **Application:** Next.js (React) retail intelligence app

## Project Structure
Market Basket Analysis (Apriori Algorithm)/
├── data/
│ ├── raw/ # Original CSV files
│ ├── processed/ # Cleaned data
│ └── final/ # Engineered datasets
├── notebooks/ # Analysis notebook
├── outputs/
│ ├── figures/ # All charts and visualizations
│ ├── reports/ # JSON summaries, recommendations
│ └── association_rules/ # Apriori results (CSV)
├── models/ # (Reserved for future use)
└── project files/ # Documentation


## How to Reproduce This Analysis
1. Clone this repository
2. Install dependencies: `pip install -r requirements.txt`
3. Open `notebooks/analysis.ipynb` in Jupyter or Google Colab
4. Run cells sequentially

## Key Deliverables
- ✅ Cleaned transaction dataset (`data/processed/orders_clean.csv`)
- ✅ Transaction baskets for Apriori (`data/final/transaction_baskets.pkl`)
- ✅ Association rules (`outputs/association_rules/association_rules.csv`)
- ✅ Customer RFM segments (`data/final/customer_segments.csv`)
- ✅ Executive summary (`outputs/reports/executive_summary.txt`)
- ✅ Business recommendations (`outputs/reports/business_recommendations.json`)

## Author
**Goodness Osifo** - Data Science & Analytics Project

## Acknowledgments
- Instacart for providing the dataset
- Open-source libraries: Pandas, NumPy, Matplotlib, Seaborn, mlxtend

## License
This project is for portfolio/demonstration purposes only. The dataset is provided by Instacart for educational use.

---
*For the interactive retail intelligence app built on these insights, check my next Repo
