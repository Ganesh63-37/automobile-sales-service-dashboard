# Automobile Sales & After-Sales Service Dashboard

An end-to-end data analytics project: **Python (Pandas)** for cleaning and **Power BI** for a 5-page interactive dashboard covering vehicle sales, customers, after-sales service and dealer performance.

## Dataset
Synthetic data (no real customers), generated with `scripts/generate_data.py` and deliberately made messy to practise real-world cleaning.

| Table | Rows (clean) | Description |

| dealers | 60 | Dealer, city, state, region |
| sales | 100,000 | One vehicle sale per row |
| service | 70,400 | After-sales service visits linked to sales |


## Tools
Python (Pandas, NumPy), Jupyter Notebook, Power BI Desktop, DAX, Git/GitHub

## Workflow
1. **Get** raw data 
2. **Clean** in Python removed duplicates, standardised text, fixed mixed date formats, handled invalid and missing values, added features
3. **Model** in Power BI: star-style relationships plus a Calendar table
4. **Measure** with 20+ DAX measures 
5. **Visualise** in a 5-page dashboard


Page  Focus 
1. Executive Summary | Total business revenue, sales vs service revenue, ratings 
2. Sales Performance | Monthly trend, top models, discounts, body type and fuel mix 
3. Customer Insights | Age group, gender, payment mode, ratings 
4. After-Sales Service | Visits by type, workshop days, cost trend, cancellations 
 5. Dealer Performance | Dealer ranking, sales vs service quality 


## Key Numbers
| Metric | Value |
| Sales revenue | ₹12,803 crore |
| Units sold | 100,000 |
| Avg selling price | ₹12.8 lakh |
| Avg discount | 4.04% |
| Service revenue (completed visits) | ₹57.7 crore |
| Service visits | 70,400 |
| Cars with at least one service visit | 48.5% |
| Loan-financed purchases | 60.8% |
| EV share | 6.9% |

## Key Insights
- **West** is the top region by revenue (about ₹4,290 crore), ahead of North and South; **East** is the smallest.
- **Maruti Suzuki** leads revenue and volume, while **Toyota** ranks second in revenue despite far fewer units because of its higher price points.
- Roughly **60%** of buyers use a loan, so finance partnerships matter for sales.
- **Paid Service** is the most common visit type (34%), followed by Free Service (28%); Warranty Repair makes up about 12% of visits.
- Yearly revenue is stable at about ₹2,500-2,600 crore, since the data is synthetic and has no built-in growth trend.


## Author
**Ganesh Dayanand Shinde** 
