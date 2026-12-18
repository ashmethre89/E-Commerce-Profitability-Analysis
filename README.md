# E-Commerce-Profitability-Analysis
## 1. Problem Statement:
While top-line revenue looks healthy, the CEO suspects that not all product categories and sales channels are actually profitable once you account for shipping, returns, platform fees, and marketing costs.

The company did $1M+ in gross revenue over the past two years, but net margins have been shrinking. The CEO wants to know which product categories and sales channels are truly profitable after all costs, which marketing platforms are delivering the best return on ad spend, and whether the return rate is eating into margins.

## 2. Objective: 
Perform profitability analysis by connecting order-level transaction data with product costs and marketing spend to find out where the company is actually making (and losing) money. Three datasets: order-level transactions, a product catalog with cost data, and monthly marketing spend by platform

## 3. Business Questions:
1. What is the average profit margin by product category? Which categories are the most and least profitable, and what is driving the difference (product cost, shipping, returns, or discounts)?

2. How does profitability differ across sales channels (Website, Mobile App, Marketplace, Social Commerce)? Which channel has the best and worst profit per order after accounting for platform fees?

3. What is the return rate by category and channel? Estimate how much total revenue was lost to returns over the analysis period.

4. Analyze the marketing spend data: Which advertising platform delivers the best ROAS (Return on Ad Spend)? Are there any platforms where the company is spending money but not getting a positive return?

5. If the CEO asked you to cut 20% of the marketing budget, which platforms and months would you recommend reducing spend on? Support your recommendation with data.

  •  Profit by category and channel (after all costs)

  •  Top performing Marketing platform

  •  Total revenue lost to returns

  •  Impact of returns on net margin

# E-commerce Profitability Analysis
## Key Insights & Business Recommendations

### Key Business Insights

1. **Overall Profitability:** The business generated $277.97K in gross revenue and $236.32K in net revenue across 2,000 orders, resulting in $56.33K in profit and an overall profit margin of 23.84%.

2. **Cost Drivers:** Product costs (61.64%) and shipping costs (28.39%) account for approximately 90% of total expenses, making them the biggest opportunities for cost optimization.

3. **Product & Channel Performance:** Electronics is the most profitable category ($13.97K profit, 31.13% margin), while Books has the lowest margin (11.94%). Website and Mobile App are the largest profit-generating sales channels.

4. **Returns Impact:** The overall return rate is 7.20%. Electronics has the highest category return rate (8.61%), while Social Commerce has the highest channel return rate (9.14%). Returned orders account for approximately $13.57K in negative profit.

5. **Marketing Effectiveness:** Marketing spend of approximately $503.5K generated $8.15M in attributed revenue, with an overall ROAS of 16.18. Performance varies significantly across platforms, highlighting opportunities to improve budget allocation.

### Business Recommendations

1. **Optimize Major Cost Drivers:** Focus on supplier negotiations, product sourcing, and shipping efficiency to address the largest contributors to total costs.

2. **Improve Category & Channel Profitability:** Review pricing, discounting, and cost structures in lower-margin categories such as Books and evaluate opportunities to improve Marketplace and Social Commerce profitability.

3. **Reduce Return-Related Losses:** Investigate return reasons in Electronics, Books, and Clothing, and examine the higher return rate associated with Social Commerce.

4. **Optimize Marketing Investment:** Reassess lower-ROAS campaigns and evaluate reallocating budget toward stronger-performing platforms. A 20% budget-reduction scenario estimated that an efficiency-first approach could reduce attributed revenue by approximately 12.16%, based on historical ROAS assumptions. This is a scenario estimate, not a guaranteed outcome.

### Conclusion

The analysis demonstrates that improving profitability requires more than increasing revenue. Better cost management, stronger category and channel economics, fewer avoidable returns, and data-driven marketing allocation can help the business make more informed decisions and improve overall profitability.

### Tools & Technologies

SQL | Python (Pandas, NumPy, Matplotlib) | Power BI | DAX
