# Pizza Sales Analysis | Power BI Dashboard

## Project Overview

An interactive Power BI dashboard built using the Maven Analytics Pizza Sales dataset to analyse sales performance, ordering patterns, and product trends.

## Dataset

- **Source:** [Maven Analytics – Pizza Sales Dataset](https://www.mavenanalytics.io/)
- **Data:** Pizza sales transactions over one year (January–December).
- **Records:** 48,620 order details.
- **Key Columns:** Order ID, Order Date, Order Time, Pizza Name, Pizza Category, Pizza Size, Quantity, and Total Price.

The dataset contains transaction-level pizza sales information used to identify sales trends, customer ordering patterns, and product performance.

## Tools Used

- Microsoft Power BI
- DAX
- Maven Analytics Dataset

## Key Metrics

- Total Revenue
- Total Orders
- Total Pizzas Sold
- Average Order Value
- Average Pizzas Per Order

## DAX Measures

**1. Total Revenue**
```dax
Total Revenue = SUM(pizza_sales[total_price])
```

**2. Total Orders**
```dax
Total Orders = DISTINCTCOUNT(pizza_sales[order_id])
```

**3. Total Pizzas Sold**
```dax
Total Pizzas Sold = SUM(pizza_sales[quantity])
```

**4. Average Order Value**
```dax
Average Order Value =
DIVIDE([Total Revenue], [Total Orders], 0)
```

**5. Average Pizzas Per Order**
```dax
Average Pizzas Per Order =
DIVIDE([Total Pizzas Sold], [Total Orders], 0)
```

## Key Insights

- **Peak Ordering Hours:** Weekday orders peak between 12 PM and 1 PM, while Friday and Saturday remain busy into the evening.
- **Pizza Size:** Large pizzas contribute approximately 46% of total revenue.
- **Top Products:** Chicken pizzas occupy all three top positions by revenue.
- **Category Performance:** All four pizza categories contribute approximately 23–27% of revenue.

## Dashboard Analysis

- Overall sales performance and KPIs.
- Daily and monthly sales trends.
- Peak ordering days and hours.
- Pizza category and size analysis.
- Top and bottom-performing pizzas.

## Learning Outcomes

- Data analysis and visualization.
- KPI creation using DAX.
- Sales trend and product performance analysis.
- Business insights and data storytelling.

---

**Tools:** Microsoft Power BI | DAX
