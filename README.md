# E-Commerce SQL Data Analysis Pipeline

## Executive Summary
This repository documents the data extraction and analytical querying phase of an e-commerce intelligence pipeline. Developed as part of the DecodeLabs Data Analytics track, this project focuses on transitioning from raw relational data to actionable business intelligence. The queries engineered herein utilize advanced PostgreSQL functionality to filter, aggregate, and synthesize transactional records into strategic performance metrics.

## Technical Stack
* **Database Engine:** PostgreSQL (via Supabase)
* **Query Language:** SQL
* **Core Competencies:** Advanced Aggregations, Nested Subqueries, Conditional Filtering, Data Type Casting, CASE WHEN Logic

## Dataset Schema
The analysis leverages `SalesData`, a comprehensive e-commerce dataset containing 1,200 transactional records. 

| Dimension | Key Attributes |
| :--- | :--- |
| **Identifiers** | `OrderID`, `CustomerID` |
| **Product Data** | `Product`, `Quantity`, `UnitPrice`, `TotalPrice` |
| **Logistics & Ops** | `Date`, `PaymentMethod`, `OrderStatus` |

## Analytical Methodology & Implementation

### 1. Granular Row-Level Filtering (`WHERE`)
Architected queries to isolate specific transaction states prior to processing. This allowed for targeted analysis of precise data subsets, such as extracting strictly 'Cancelled' orders to evaluate fulfillment inefficiencies.

### 2. Dimensional Aggregation (`GROUP BY`)
Transformed raw row-level data into executive-level summaries. Grouped transactions by categorical dimensions (e.g., `Product`, `PaymentMethod`) and applied mathematical aggregations (`SUM`, `COUNT`) to quantify financial health and operational scale.

### 3. Post-Aggregation Thresholding (`HAVING`)
Implemented conditional logic *after* the initial data bucketing to isolate top-performing segments. This technique successfully identified high-value product categories that generated over $180,000 in gross revenue, separating outliers from standard performance.

### 4. Advanced Subqueries & Revenue Attribution
Engineered complex nested queries to calculate "Part vs. Whole" proportional metrics. 
* *Technical Highlight:* Accurately calculated the percentage of total revenue attributed to each distinct payment method. Utilized relational subqueries alongside `ROUND()` and strict `::numeric` casting to ensure exact decimal precision without floating-point errors.

### 5. Advanced Conditional Logic (`CASE WHEN`)
Calculated operational bottleneck metrics by isolating product-specific cancellation rates to identify supply chain and fulfillment inefficiencies.
* *Technical Highlight:* Utilized `CASE WHEN` statements nested within `SUM()` functions to evaluate conditional outcomes across total order volumes. 

```sql
SELECT 
    Product,
    COUNT(*) AS TotalOrders,
    SUM(CASE WHEN OrderStatus = 'Cancelled' THEN 1 ELSE 0 END) AS CancelledOrders,
    ROUND(
        ( SUM(CASE WHEN OrderStatus = 'Cancelled' THEN 1 ELSE 0 END) / COUNT(*)::numeric ) * 100.0, 
        2
    ) AS CancellationRate
FROM SalesData
GROUP BY Product
ORDER BY CancellationRate DESC;