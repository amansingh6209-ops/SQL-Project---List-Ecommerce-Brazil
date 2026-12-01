# Analyzing Target's Operations in Brazil (2016–2018) — SQL Case Study

## Project Overview

This end-to-end SQL case study analyzes **99,441 orders** placed across Brazil between **September 2016 and October 2018** across 7 relational tables (`customers`, `orders`, `order_items`, `payments`, `products`, `sellers`, and `geolocation`) to uncover customer demand patterns, economic growth, freight/delivery bottlenecks, and payment preferences.

## Database Schema & Relationships

The `olist_ecommerce` database follows a star/snowflake relational structure centered around `orders`:
* **`orders`** links to **`customers`** via `customer_id`
* **`orders`** links to **`order_items`** and **`payments`** via `order_id`
* **`order_items`** links to **`products`** via `product_id` and **`sellers`** via `seller_id`
* **`customers`** and **`sellers`** map to **`geolocation`** via `zip_code_prefix`

> **Schema / EER Diagram**
> ![Database Schema](images/schema_diagram.png)

---

## 1. Initial Exploration:

### Dataset Structure & Row Counts
Checked the row counts across all 7 tables in the `olist_ecommerce` schema.

```sql
SELECT 'customers' AS table_name, COUNT(*) AS row_count FROM customers
UNION ALL
SELECT 'geolocation', COUNT(*) FROM geolocation
UNION ALL
SELECT 'order_items', COUNT(*) FROM order_items
UNION ALL
SELECT 'orders', COUNT(*) FROM orders
UNION ALL
SELECT 'payments', COUNT(*) FROM payments
UNION ALL
SELECT 'products', COUNT(*) FROM products
UNION ALL
SELECT 'sellers', COUNT(*) FROM sellers;
```

**Output:**

![Table Row Counts](images/1.1.png)

---

### Order Time Range & Geographic Reach

```sql
-- Time range of orders
SELECT 
    MIN(order_purchase_timestamp) AS first_order,
    MAX(order_purchase_timestamp) AS last_order
FROM orders;

-- Count of unique cities and states
SELECT 
    COUNT(DISTINCT customer_city) AS city_count,
    COUNT(DISTINCT customer_state) AS state_count
FROM customers;
```

**Key Findings:**
* **Time Range:** `2016-09-04 21:15:19` to `2018-10-17 17:30:18` (~25.5 months of operational data).
* **Geographic Coverage:** **4,119 unique cities** across all **27 Brazilian states** (26 states + Federal District).

**Output:**

![Time Range and Geo Count](images/1.2.png)

---

## 2. In-Depth Exploration

### Trends in Orders Placed Over the Years

```sql
SELECT 
    YEAR(order_purchase_timestamp) AS purchase_year,
    COUNT(DISTINCT order_id) AS total_orders
FROM orders
GROUP BY YEAR(order_purchase_timestamp)
ORDER BY purchase_year;
```
**Output:**

![Yearly Order Trends](images/2.1.png)

**Output Summary:**

| Purchase Year | Total Orders | Share (%) | Operational Context |
| :--- | ---: | ---: | :--- |
| **2016** | 329 | 0.33% | Launch phase (Sept–Dec 2016) |
| **2017** | 45,101 | 45.35% | First full calendar year |
| **2018** | 54,011 | 54.31% | Partial year (Jan–Oct 2018); **+19.76%** vs. full-year 2017 |

---

### Monthly Seasonality in Order Volume

```sql
SELECT 
    MONTH(order_purchase_timestamp) AS purchase_month,
    COUNT(DISTINCT order_id) AS total_orders
FROM orders
GROUP BY MONTH(order_purchase_timestamp)
ORDER BY purchase_month;
```

* **Insight:** Order volume peaks between **May (10,573)** and **August (10,843)**, aligning with major Brazilian retail events (Mother's Day in May, Father's Day in August) and full two-year coverage for Jan–Aug. November (7,544) shows a clear Black Friday surge over December (5,674).

**Output:**

![Monthly Seasonality](images/2.2.png)

---

### Time-of-Day Ordering Behavior

```sql
SELECT 
    CASE 
        WHEN HOUR(order_purchase_timestamp) BETWEEN 0 AND 6 THEN 'Dawn'
        WHEN HOUR(order_purchase_timestamp) BETWEEN 7 AND 12 THEN 'Morning'
        WHEN HOUR(order_purchase_timestamp) BETWEEN 13 AND 18 THEN 'Afternoon'
        ELSE 'Night'
    END AS time_of_day,
    COUNT(DISTINCT order_id) AS total_orders
FROM orders
GROUP BY time_of_day
ORDER BY total_orders DESC;
```

**Output:**

![Time of Day](images/2.3.png)

**Output Summary:**

| Time of Day | Window | Total Orders | Share (%) |
| :--- | :--- | ---: | ---: |
| **Afternoon** | 13:00 – 18:59 | **38,135** | **38.35%** |
| **Night** | 19:00 – 23:59 | 28,331 | 28.49% |
| **Morning** | 07:00 – 12:59 | 27,733 | 27.89% |
| **Dawn** | 00:00 – 06:59 | 5,242 | 5.27% |

---

## 3. Evolution of E-Commerce Orders in Brazil (10 Points)

### Month-on-Month Orders Placed in Each State

```sql
SELECT 
    c.customer_state,
    YEAR(o.order_purchase_timestamp) AS purchase_year,
    MONTH(o.order_purchase_timestamp) AS purchase_month,
    COUNT(DISTINCT o.order_id) AS total_orders
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
GROUP BY c.customer_state, YEAR(o.order_purchase_timestamp), MONTH(o.order_purchase_timestamp)
ORDER BY c.customer_state, purchase_year, purchase_month;
```

**Output:**

![MoM State Orders](images/3.1.png)

---

### Customer Distribution Across States

```sql
SELECT 
    customer_state,
    COUNT(DISTINCT customer_unique_id) AS unique_customers,
    COUNT(customer_id) AS total_orders,
    ROUND(
        COUNT(DISTINCT customer_unique_id) * 100.0 / 
        (SELECT COUNT(DISTINCT customer_unique_id) FROM customers), 
    2) AS unique_customer_pct
FROM customers
GROUP BY customer_state
ORDER BY unique_customers DESC;
```

**Top 5 States Breakdown:**

| Rank | State | Unique Customers | Total Orders | Customer Share (%) |
| :---: | :--- | ---: | ---: | ---: |
| 1 | **SP** (São Paulo) | 40,302 | 41,746 | **41.94%** |
| 2 | **RJ** (Rio de Janeiro) | 12,384 | 12,852 | **12.89%** |
| 3 | **MG** (Minas Gerais) | 11,259 | 11,635 | **11.72%** |
| 4 | **RS** (Rio Grande do Sul) | 5,277 | 5,466 | 5.49% |
| 5 | **PR** (Paraná) | 4,882 | 5,045 | 5.08% |

* **Insight:** Just 3 southeastern states (**SP, RJ, MG**) account for **66.55%** of Target's unique Brazilian customer base.

**Output:**

![Customer Distribution](images/3.2.png)

---

## 4. Impact on Economy

### Percentage Increase in Order Cost: 2017 vs. 2018 (Jan–Aug)

```sql
WITH yearly_cost AS (
    SELECT 
        YEAR(o.order_purchase_timestamp) AS order_year,
        ROUND(SUM(p.payment_value), 2) AS total_cost
    FROM orders o
    JOIN payments p ON o.order_id = p.order_id
    WHERE YEAR(o.order_purchase_timestamp) IN (2017, 2018)
      AND MONTH(o.order_purchase_timestamp) BETWEEN 1 AND 8
    GROUP BY YEAR(o.order_purchase_timestamp)
)
SELECT 
    MAX(CASE WHEN order_year = 2017 THEN total_cost END) AS cost_2017_jan_aug,
    MAX(CASE WHEN order_year = 2018 THEN total_cost END) AS cost_2018_jan_aug,
    ROUND(
        (MAX(CASE WHEN order_year = 2018 THEN total_cost END) - MAX(CASE WHEN order_year = 2017 THEN total_cost END))
        * 100.0 / MAX(CASE WHEN order_year = 2017 THEN total_cost END),
    2) AS pct_increase
FROM yearly_cost;
```

**Output:**

![Economic Growth](images/4.1.png)

**Output Summary:**

| Jan–Aug 2017 Total Cost (BRL) | Jan–Aug 2018 Total Cost (BRL) | YoY Percentage Increase |
| ---: | ---: | ---: |
| 3,669,022.12 | 8,694,733.84 | **+136.98%** |

---

### Total & Average Order Price and Freight Value by State

```sql
SELECT 
    c.customer_state,
    ROUND(SUM(oi.price), 2) AS total_order_price,
    ROUND(AVG(oi.price), 2) AS avg_order_price,
    ROUND(SUM(oi.freight_value), 2) AS total_freight,
    ROUND(AVG(oi.freight_value), 2) AS avg_freight
FROM order_items oi
JOIN orders o ON oi.order_id = o.order_id
JOIN customers c ON c.customer_id = o.customer_id
GROUP BY c.customer_state
ORDER BY c.customer_state;
```

**Output:**

![State Price and Freight](images/4.2.png)

---

## 5. Analysis on Sales, Freight, and Delivery Time (20 Points)

### Order Delivery Time & Estimated vs. Actual Delivery Variance

```sql
SELECT 
    order_id,
    DATEDIFF(order_delivered_customer_date, order_purchase_timestamp) AS time_to_deliver,
    DATEDIFF(order_estimated_delivery_date, order_delivered_customer_date) AS diff_estimated_delivery
FROM orders
WHERE order_delivered_customer_date IS NOT NULL
  AND order_delivered_customer_date <> '';
```

**Output:**

![Delivery Time Variance](images/5.1.png)

---

### Top 5 States with Highest & Lowest Average Freight Values

```sql
-- Top 5 Highest Average Freight
SELECT 
    c.customer_state,
    ROUND(AVG(oi.freight_value), 2) AS avg_freight_value
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_items oi ON oi.order_id = o.order_id
GROUP BY c.customer_state
ORDER BY avg_freight_value DESC
LIMIT 5;

-- Top 5 Lowest Average Freight
SELECT 
    c.customer_state,
    ROUND(AVG(oi.freight_value), 2) AS avg_freight_value
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_items oi ON oi.order_id = o.order_id
GROUP BY c.customer_state
ORDER BY avg_freight_value ASC
LIMIT 5;
```

**Output:**

![Highest Freight](images/5.2.1.png)
![Lowest Freight](images/5.2.2.png)

**Comparison Table:**

| Rank | Highest Freight State | Avg Freight (BRL) | Lowest Freight State | Avg Freight (BRL) |
| :---: | :--- | ---: | :--- | ---: |
| 1 | **RR** (Roraima) | 42.98 | **SP** (São Paulo) | 15.15 |
| 2 | **PB** (Paraíba) | 42.72 | **PR** (Paraná) | 20.53 |
| 3 | **RO** (Rondônia) | 41.07 | **MG** (Minas Gerais) | 20.63 |
| 4 | **AC** (Acre) | 40.07 | **RJ** (Rio de Janeiro) | 20.96 |
| 5 | **PI** (Piauí) | 39.15 | **DF** (Distrito Federal) | 21.04 |

---

### Top 5 States with Highest & Lowest Average Delivery Times

```sql
-- Top 5 Highest Average Delivery Time (Slowest)
SELECT 
    c.customer_state,
    ROUND(AVG(DATEDIFF(o.order_delivered_customer_date, o.order_purchase_timestamp)), 2) AS avg_delivery_days
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.order_delivered_customer_date IS NOT NULL
  AND o.order_delivered_customer_date <> ''
GROUP BY c.customer_state
ORDER BY avg_delivery_days DESC
LIMIT 5;

-- Top 5 Lowest Average Delivery Time (Fastest)
SELECT 
    c.customer_state,
    ROUND(AVG(DATEDIFF(o.order_delivered_customer_date, o.order_purchase_timestamp)), 2) AS avg_delivery_days
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.order_delivered_customer_date IS NOT NULL
  AND o.order_delivered_customer_date <> ''
GROUP BY c.customer_state
ORDER BY avg_delivery_days ASC
LIMIT 5;
```

**Output:**

![Slowest Delivery](images/5.3.1.png)
![Fastest Delivery](images/5.3.2.png)

**Comparison Table:**

| Rank | Slowest Delivery State | Avg Days | Fastest Delivery State | Avg Days |
| :---: | :--- | ---: | :--- | ---: |
| 1 | **AP** (Amapá) | 28.22 | **SP** (São Paulo) | 8.66 |
| 2 | **RR** (Roraima) | 28.17 | **PR** (Paraná) | 11.89 |
| 3 | **AM** (Amazonas) | 26.34 | **MG** (Minas Gerais) | 11.92 |
| 4 | **AL** (Alagoas) | 24.45 | **DF** (Distrito Federal) | 12.89 |
| 5 | **PA** (Pará) | 23.70 | **SC** (Santa Catarina) | 14.95 |

---

### Top 5 States Where Delivery Is Faster Than Estimated Date

```sql
SELECT 
    c.customer_state,
    ROUND(AVG(DATEDIFF(o.order_estimated_delivery_date, o.order_delivered_customer_date)), 2) AS avg_delivery_days_early
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_items oi ON oi.order_id = o.order_id
WHERE o.order_delivered_customer_date IS NOT NULL
  AND o.order_delivered_customer_date <> ''
GROUP BY c.customer_state
ORDER BY avg_delivery_days_early DESC
LIMIT 5;
```

**Output:**

![Early Delivery States](images/5.4.png)

**Output Summary:**

| Rank | State | Avg Days Delivered Before Estimate |
| :---: | :--- | ---: |
| 1 | **AC** (Acre) | **20.98 days early** |
| 2 | **RO** (Rondônia) | **20.04 days early** |
| 3 | **AM** (Amazonas) | **19.93 days early** |
| 4 | **AP** (Amapá) | **18.40 days early** |
| 5 | **RR** (Roraima) | **18.33 days early** |

---

## 6. Analysis Based on Payments (10 Points)

### Month-on-Month Orders by Payment Type

```sql
SELECT 
    YEAR(o.order_purchase_timestamp) AS payment_year,
    MONTH(o.order_purchase_timestamp) AS payment_month,
    p.payment_type,
    COUNT(DISTINCT p.order_id) AS total_orders
FROM payments p
JOIN orders o ON o.order_id = p.order_id
GROUP BY YEAR(o.order_purchase_timestamp), MONTH(o.order_purchase_timestamp), p.payment_type
ORDER BY payment_year, payment_month, total_orders DESC;
```

**Output:**

![MoM Payment Types](images/6.1.png)

* **Insight:** **Credit Card** consistently dominates every month across 2016–2018, followed by **UPI** (*boleto*), **Voucher**, and **Debit Card**.

---

### Number of Orders Based on Payment Installments

```sql
SELECT 
    payment_installments,
    COUNT(DISTINCT order_id) AS total_orders
FROM payments
GROUP BY payment_installments
ORDER BY payment_installments ASC;
```

**Output:**

![Installments Distribution](images/6.2.png)

**Key Installment Tiers:**

| Installments | Total Orders | Installments | Total Orders |
| :---: | ---: | :---: | ---: |
| **1x (Full)** | **49,060** | **6x** | 3,916 |
| **2x** | 12,389 | **8x** | 4,253 |
| **3x** | 10,443 | **10x** | **5,315** |
| **4x** | 7,088 | **12x** | 133 |
| **5x** | 5,234 | **15x–24x** | 133 (combined) |

---

## 7. Actionable Insights & Recommendations 

### Executive Summary of Key Insights

1. **Explosive YoY Revenue & Volume Scaling:**
   * Order volume surged **+19.76%** in partial-year 2018 (54,011 orders through Oct) compared to full-year 2017 (45,101 orders).
   * Comparing identical 8-month windows (**Jan–Aug 2017 vs. Jan–Aug 2018**), total payment value grew by **+136.98%** (from **3.67M BRL** to **8.69M BRL**), signaling strong customer adoption and higher order throughput.
2. **Severe Regional Concentration in Southeast Brazil:**
   * **66.55%** of all unique customers reside in just three southeastern states: **SP (41.94%)**, **RJ (12.89%)**, and **MG (11.72%)**. Northern and northeastern states each represent less than 1–3.5% of the customer base.
3. **Predictable Daily & Seasonal Demand Peaks:**
   * **Afternoon (13:00–18:59)** is the #1 shopping window (**38.35%** of orders), followed by **Night** (**28.49%**) and **Morning** (**27.89%**). Together, Afternoon and Night drive **66.84%** of daily volume.
   * Seasonally, demand peaks between **May and August** (peaking in **August at 10,843 orders**), with a distinct **November Black Friday spike (7,544)**.
4. **Logistics & Freight Cost Asymmetry (South vs. North):**
   * Southeast/South hubs benefit from low freight and fast transit (**SP:** **15.15 BRL** avg freight, **8.66 days** delivery), whereas northern states pay nearly **2.8x higher freight** and wait **3x longer** (**RR:** **42.98 BRL**, **28.17 days**; **AP:** **28.22 days**).
5. **Strong Reliance on Multi-Month EMI (Installments):**
   * Roughly **50%** of orders utilize multi-installment credit plans, with strong clustering at **2–5 installments** and a notable preference spike at **10 installments (5,315 orders)**.

---

### Strategic & Actionable Recommendations

| Priority | Focus Area | Concrete Action | Expected Business Impact |
| :---: | :--- | :--- | :--- |
| **1** | **Checkout Conversion (EDD Calibration)** | Recalibrate the Estimated Delivery Date (EDD) algorithm for northern states (**AC, RO, AM, AP, RR**) by trimming the excessive 18–21 day safety buffer down to a realistic 7–10 day buffer. | Reduces checkout cart abandonment caused by intimidating 4–5 week delivery promises. |
| **2** | **Regional Logistics & Seller Onboarding** | Establish regional fulfillment/cross-docking partnerships in the North/Northeast and incentivize local seller onboarding outside **SP/RJ/MG** to shorten transit distances. | Lowers average freight costs in high-cost states (**RR, PB, RO, AC** > 40 BRL) and cuts delivery times below 15 days. |
| **3** | **Time-Targeted Marketing & Ad Spend** | Schedule push notifications, email campaigns, and flash promotions between **12:30 PM – 6:00 PM** and **7:00 PM – 10:00 PM**, while deploying targeted voucher campaigns in slower months (**Jan, Feb, Sep**). | Maximizes marketing ROI by aligning spend with peak Brazilian browsing and buying windows. |
| **4** | **EMI & Payment Optimization** | Feature **3x, 5x, and 10x No-Cost EMI** badges prominently on high-ticket product pages and introduce instant cashback/discounts for **UPI** and **Debit Card** checkouts. | Increases Average Order Value (AOV) on big-ticket items and reduces payment drop-offs. |
| **5** | **Tier-2 State Expansion Playbook** | Launch localized free-shipping thresholds and regional promotions in high-potential growth markets (**PR, RS, SC, BA, DF, GO**) to diversify revenue beyond São Paulo. | Reduces over-dependence on SP (41.94%) and accelerates national market share growth. |
