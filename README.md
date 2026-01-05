# Shopping Behavior Analytics

## About the Project
This thorough analysis dives into the shopping habits of 3,900 customers across various product categories. By leveraging transactional data, the project aims to uncover meaningful insights regarding customer segmentation, spending trends, and product performance to drive data-backed business strategies.

## Key Links
- **Dataset:** [Kaggle - Shopping Behavior Dataset](https://www.kaggle.com/datasets/saadaliyaseen/shopping-behaviour-dataset)
- **Live Dashboard:** [Interact with the Power BI Report](https://1drv.ms/p/c/815308E06578113F/IQCoeHp3qShGRIzabmVAqtCZAfPaZapUVjQy8d99rLhDyHg?e=uLi2mP)
### Screenshot (Dashboard)
<img width="1149" height="654" alt="image" src="https://github.com/user-attachments/assets/e569a14d-5199-4885-a2ef-32fb90080ae1" />

---

## Dataset Overview
The dataset provides a comprehensive view of customer interactions and transactions.

*   **Volume:** 3,900 Records
*   **Attributes:** 18 Columns

**Key Data Points:**
*   **Demographics:** Age, Gender, Location, Membership Status
*   **Transaction Info:** Product, Category, Cost, Size, Color, Seasonality
*   **Behavioral Metrics:** Discounts Usage, Frequency of Purchases, Ratings, Shipping Preferences
*   **Data Quality:** Minimal missing data (only ~37 missing values in 'Review Rating')

---

## Tech Stack
*   **Programming:** Python (Pandas, NumPy)
*   **Database:** MySQL, SQL
*   **Visualization:** Power BI
*   **Tools:** Excel

---

## Data Processing & Engineering
The data pipeline involved several key steps using Python:
1.  **Exploratory Data Analysis (EDA):** Initial inspection of the dataset structure and quality.
2.  **Imputation:** Filled missing 'Review Rating' values using category-based medians.
3.  **Standardization:** Normalized column names to `snake_case` for consistency.
4.  **Feature Engineering:**
    *   Constructed `age_group` bins for demographic analysis.
    *   Derived `purchase_frequency_days` to track engagement.
5.  **Clean up:** Removed irrelevant columns and loaded the refined dataset into PostgreSQL.

---

## SQL Analytics & Business Insights
Key business questions addressed through SQL queries included:
*   Revenue breakdown by gender.
*   Identifying high-value customers leveraging discounts.
*   Top-rated products (Top 5 by average stars).
*   Impact of shipping methods on average order value.
*   Comparative analysis: Subscribers vs. Non-subscribers.
*   Discount dependency analysis by product.
*   Customer Segmentation (New vs. Returning vs. Loyal).
*   Top selling items within each category.
*   Correlation between repeat purchases and subscription status.
*   Generational spending power (Revenue by Age Group).

---

## Power BI Dashboard
A dynamic and interactive dashboard was developed to bring the data to life.

**Key Dashboard Metrics:**
*   **Total Customer Base:** 3.9K
*   **Avg. Transaction Value:** $59.76
*   **Avg. Customer Rating:** 3.75

**Visualizations Include:**
*   Category-wise Revenue & Sales performance.
*   Demographic breakdowns (Age Group).
*   Subscription pattern analysis.
*   Interactive filters for deep-diving into specific segments.

---

## Major Findings
*   **Gender:** Male shoppers contribute a higher portion of total revenue.
*   **Shipping:** Customers opting for Express Shipping tend to spend slightly more per order.
*   **Loyalty:** Subscribers are key drivers of repeat business.
*   **Discounts:** Specific product lines are heavily reliant on price reductions to move inventory.
*   **Demographics:** Young Adults and Middle-Aged cohorts are the primary revenue drivers.
*   **Segments:** The majority of the user base falls into the 'Loyal' category.

---

## Strategic Recommendations
*   **Boost Retention:** Aggressively market subscription benefits to convert casual buyers.
*   **Reward Loyalty:** Implement a tiered rewards program for frequent shoppers.
*   **Refine Pricing:** Optimize discount structures to maintain margins without sacrificing volume.
*   **Social Proof:** Feature high-rated products prominently in marketing campaigns.
*   **Target Ad Spend:** Focus acquisition dollars on the most profitable age demographics.

---

## Conclusion
This project encapsulates the full data analytics lifecycle—from raw data cleaning in Python to complex querying in SQL and impactful storytelling in Power BI. It showcases a robust ability to derive actionable business intelligence from raw transactional data.
