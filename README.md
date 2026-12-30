# Amazon India Sales Dashboard

**Student:** Nandyala John Acquila | **Tool used:** Excel (Excel for the web)

## 1. Project overview
This project delivers an executive management dashboard for Manoj to present to Ravi (a non-technical manager), summarizing Amazon India revenue, profitability, product and category performance, order outcomes, and payment, fulfillment, and state-level contributions in one place

## 2. Dataset
- **Source file:** `data/Amazon_Sales_Data_India.xlsx` (kept unedited; 10,000 records across 13 columns: `Order_ID`, `Order_Date`, `Category`, `Product`, `Quantity`, `Unit_Price_INR`, `Discount_Pct`, `Total_Sales_INR`, `Profit_INR`, `Payment_Method`, `Fulfillment`, `Order_Status`, `Ship_State`).
- **Scope:** Covers all four brief sections—overall sales/profit & monthly trend, category & top-10 product performance, order status & return/cancellation impact, and payment, fulfillment, and geographic performance.

## 3. Data preparation
- **Checks done:** Verified 10,000 unique `Order_ID` records with no missing values in the source table, preserved original `Order_Date` values, and analyzed aggregations across `Objective_1` through `Objective_4.4`.
- **Fields & aggregations:** Used PivotTable summaries for `SUM(Total_Sales_INR)`, `SUM(Profit_INR)`, `SUM(Quantity)`, and `COUNT(Order_ID)`[cite: 12, 13].
- **Cancelled & returned orders:** Kept all 10,000 rows in `Sales_Data` so totals reconcile cleanly (Delivered: 8,147; Shipped: 868; Cancelled: 500; Returned: 485) and exposed `Order_Status` for filtering fulfilled vs. lost orders.

## 4. KPI definitions
- **Total Sales** = `SUM(Total_Sales_INR)` (₹15,57,89,893.89 / ~₹15.58 Cr)
- **Total Profit** = `SUM(Profit_INR)` (₹3,31,67,008.49 / ~₹3.32 Cr)
- **Average Order Value (AOV)** = `Total Sales / COUNT(Order_ID)` (₹15,578.99)
- **Profit Margin %** = `Total Profit / Total Sales` (21.29%)
- **Return Rate %** = `Returned Orders / Total Orders` (485 / 10,000 = 4.85%)
- **Cancellation Rate %** = `Cancelled Orders / Total Orders` (500 / 10,000 = 5.00%)

## 5. Dashboard preview
![Dashboard Preview](Screenshots/dashboard.png)

## 6. Key findings
1. **Electronics dominates revenue and profit:** Electronics & Mobiles generates ₹12.36 Cr (~79.3% of total sales) and ₹2.63 Cr in profit, while unit volume is spread more evenly (7,579 units vs. 6,452 in Apparel & Fashion and 4,684 in Home & Kitchen).
2. **Checkout & fulfillment concentration:** UPI leads payment methods with ₹7.85 Cr in sales (~50.4%) and ₹1.67 Cr in profit, while Amazon (FBA) handles ₹10.75 Cr (~69.0%) of sales and ₹2.29 Cr in profit.
3. **Geographic concentration:** Maharashtra (1,840 orders; ₹2.96 Cr sales; ₹63.0L profit), Karnataka (1,515 orders; ₹2.44 Cr; ₹52.7L), and Delhi (1,444 orders; ₹2.24 Cr; ₹47.0L) lead demand across India.

## 7. Recommendations
1. **Protect FBA & UPI reliability:** Maintain safety stock on top Electronics SKUs and monitor UPI/checkout success rates because disruptions in these two channels carry the highest revenue risk.
2. **Reduce cancellations & returns:** Audit high-value listings and COD orders (5.00% cancellation rate; 4.85% return rate) to recover margin without relying on blanket discounts.
3. **Expand secondary categories & states:** Run targeted bundles in Home & Kitchen and Beauty & Personal Care, and test regional promotions in mid-tier states.

## 8. How to use the dashboard
- Use the `Order_Status` slicer and PivotTable filters to inspect fulfilled versus cancelled/returned orders, and check `screenshots/dashboard.pdf` for a single-page static view.

## 9. Limitations
- Figures reflect the provided dataset without ad spend, refund-fee adjustments, or live inventory costs.
- Verify `Final_Dashboard` in `dashboard/Amazon_India_Dashboard.xlsx` before grading so all visuals and linked KPI cards render cleanly alongside the exports.
  
