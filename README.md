# Inventory Analytics & Optimization – Slooze Take-Home Task

## Overview
This project analyzes sales and inventory data to optimize demand forecasting, inventory classification, and replenishment strategies.

## Data
- Sales transactions
- Purchase orders & invoices
- Inventory snapshots
- Product pricing

## Methodology
1. Demand Forecasting
2. ABC Classification
3. Economic Order Quantity (EOQ)
4. Reorder Point Analysis
5. Lead Time & Supplier Risk Analysis

## Assumptions
- Ordering cost assumed as 50 units per order
- Holding cost assumed as 20% of unit purchase price
- Safety stock estimated as 20% of EOQ

## Key Insights
1. Demand Patterns: Sales data shows strong temporal variation with short-term forecasting constrained by limited historical coverage. A rolling average baseline provides an interpretable demand estimate for operational planning.

2. Inventory Concentration: ABC analysis reveals that a relatively small subset of SKUs (Class A) contributes the majority of revenue, justifying tighter inventory control and more frequent replenishment.

3. Order Optimization: EOQ calculations vary widely across SKUs, emphasizing the need for differentiated ordering strategies rather than uniform replenishment policies.

4. Reorder Risk: SKUs with high demand velocity and longer supplier lead times exhibit significantly higher reorder points and should be prioritized in inventory planning.

5. Supplier Performance: While most suppliers deliver within 6–9 days, several exhibit extended lead times (10–14 days), increasing stock-out risk for dependent products.

6. Inactive Inventory: Missing lead-time data for certain SKUs suggests inactive or dead stock, presenting opportunities for rationalization or liquidation.

## Limitations
- Sales data available only for Jan–Feb 2016
- Certain SKUs lacked purchase history, preventing lead-time calculation

## Conclusion
The analysis highlights opportunities for inventory optimization, risk mitigation, and supplier performance improvement through data-driven decision making.