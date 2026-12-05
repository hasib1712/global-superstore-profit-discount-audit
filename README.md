## What We Discovered in the Data

Between 2011 and 2014, Global Superstore nearly doubled its annual revenue from **~$2.26M** to **~$4.30M**, yet overall net profit margins stayed stagnant at **11%–12%**. Auditing all **51,290 order records** revealed that **at least 25% of all transactions generate $0 or negative profit**, draining nearly **$920,357** in cumulative losses across **$2.49M** in unprofitable gross sales. Rather than weak customer demand, this margin erosion stems from aggressive deal-level discounting—specifically once promotional discounts cross past **20%–25%**, turning high-ticket Furniture and Technology orders into severe cash losses without increasing order quantities.

---

## Dataset Overview

* **Dataset Name:** Global Superstore Retail Dataset
* **Time Period:** 2011 – 2014 (4 full fiscal years)


* **Scale & Type:** **51,290** retail transaction rows across global markets, segmented into Consumer, Corporate, and Home Office buyers


* **Core Columns Analyzed:**
* *Dimensions:* order_date, segment, state, category, sub_category


* *Metrics:* sales `($)`, quantity `(units)`, discount `(0.00–0.85)`, profit `($)`, shipping_cost `($)`




* **Data Source Link:** https://www.kaggle.com/datasets/aditisaxena20/superstore-sales-dataset

---

## Project Workflow
`Raw Data (51,290 Rows) ──▶ Data Cleaning & Formatting ──▶ Macro & Product EDA ──▶ Loss-Order Isolation (loss_df) ──▶ Discount Cliff Discovery ──▶ Actionable Strategy`

## Business Questions Solved

1. **Data Cleaning & Integrity Check:** Standardized column names, verified zero missing values across **51,290** records, extracted order years, and rounded regional discount tiers (`0.202`, `0.402`) to two decimal places for clean threshold grouping.


2. **Macro Growth vs. Margin Health:** *Is profit scaling at the same pace as top-line revenue growth?*


3. **Product & Category Leakage:** *Which categories and sub-categories generate high revenue while quietly losing money?*


4. **Geographic Performance:** *Which states drive net profit, and where are regional losses concentrated?*


5. **Discount & Pricing Elasticity:** *Do higher discounts actually increase unit order volume, and what is the exact discount rate where profit turns negative?*



---

## Key Analytical Tables Extracted

### 1. Descriptive Statistical Summary:

<img width="800" alt="image" src="https://github.com/user-attachments/assets/3c0f0e12-e0b5-4770-9669-8c9daccdda19" />


* **Takeaway:** Sales and profit are heavily right-skewed—while the average order is **$246.50**, the median order is only **$85.00**. Crucially, the **25th percentile for profit is $0.00**, confirming that one in every four orders either breaks even or loses money.



### 2. Loss-Making Orders by Customer Segment:
<img width="411" height="192" alt="image" src="https://github.com/user-attachments/assets/1dae19cd-54cc-457d-a4bf-434b84b568f4" />


* **Takeaway:** Unprofitable transactions follow the exact business revenue split (~52% Consumer, ~30% Corporate, ~18% Home Office), proving that profit leakage is a systemic pricing issue across all customer segments rather than a problem with one buyer group.



### 3. Average Loss Severity by Product Category:

<img width="392" height="220" alt="image" src="https://github.com/user-attachments/assets/6e869e36-db8f-4026-9048-94c6c4abcd20" />


* **Takeaway:** High-ticket items in **Furniture** and **Technology** lose over **3x more cash per bad order** (~**-$118.50**) than Office Supplies (**-$37.70**), even though average unit quantities remain virtually identical (**3.36–3.57 units**) across all three categories.



---

## Visual Analysis & Chart Breakdown

### 1. Yearly Sales vs. Net Profit Trend

<img width="1220" height="660" alt="Screenshot 2026-12-05 161843" src="https://github.com/user-attachments/assets/c2bd7d47-fd7f-4bed-a72b-3cb20b2a3290" />

* **Insight:** Total revenue climbs steadily from **~$2.26M** in 2011 to **~$4.30M** in 2014 (+90% growth), while net profit rises from **~$249K** to **~$504K**. Top-line expansion is strong, but rising costs and heavy discounting prevent profit margins from expanding alongside revenue.



### 2. Sub-Category Performance: Sales vs. Net Profit

<img width="1151" height="677" alt="Screenshot 2026-12-05 012935" src="https://github.com/user-attachments/assets/cfc1c2d2-1b17-44ed-b50d-70c0f54db18a" />

* **Insight:** **Phones** (**~$1.71M**) leads total revenue and **Copiers** (**~$259K**) leads net profit. In contrast, **Tables** generates **~$757K** in revenue (ranking 8th overall) but is the *only* sub-category with a net loss (**~-$64K**), making it a major revenue trap.



### 3. Sales Revenue from Total Loss-Making Orders by Sub-Category

<img width="1180" height="590" alt="Screenshot 2026-12-05 003854" src="https://github.com/user-attachments/assets/2cc9cf3a-5777-4a8c-89e9-137714551353" />

* **Insight:** Even profitable sub-categories suffer severe deal-level leakage. **Chairs** (**~$367K**), **Tables** (**~$343K**), **Bookcases** (**~$298K**), **Phones** (**~$261K**), and **Storage** (**~$240K**) account for over **$1.5M** in revenue tied up in unprofitable orders—confirming that good products are being sold at bad margins.



### 4. Top 10 States: Sales vs. Net Profit

<img width="1180" height="629" alt="Screenshot 2026-12-05 003826" src="https://github.com/user-attachments/assets/9f2cc504-1b93-40a8-b10a-7808bcfc54ce" />

* **Insight:** **England** (**~$485K** sales, **~$100K** profit), **California** (**~$458K** sales, **~$76K** profit), and **New York** (**~$311K** sales, **~$74K** profit) anchor healthy profitability. Meanwhile, **Texas** (#8 in sales at **~$170K**) and **National Capital** (#10 in sales at **~$152K**) post negative net profit.



### 5. Top 10 Loss-Making States by Net Profit

<img width="1141" height="555" alt="Screenshot 2026-12-05 004126" src="https://github.com/user-attachments/assets/9540a541-a0b0-48d1-ba1c-60fbcb63d960" />

* **Insight:** Geographic losses concentrate heavily in **Istanbul** (**~-$29.0K**), **Lagos** (**~-$25.9K**), and **Texas** (**~-$25.7K**), followed by **Ohio**, **Izmir**, and **Pennsylvania** (**~-$15.6K to -$17.0K**).



### 6. Correlation Matrix: Discount vs. Volume, Sales, and Profit

<img width="892" height="608" alt="Screenshot 2026-12-05 003949" src="https://github.com/user-attachments/assets/a97a610d-812e-4564-ae3f-ba96219c91a1" />

* **Insight:** `discount` has a strong negative correlation with `profit` (**`-0.32`**) and virtually zero correlation with `quantity` (**`-0.02`**). This proves that discounting erodes profit margins directly without motivating customers to buy larger quantities.



### 7. Average Profit Drops from Discount

<img width="1283" height="659" alt="Screenshot 2026-12-05 013643" src="https://github.com/user-attachments/assets/7c375b81-39d1-441a-90c6-d275f51c752d" />

* **Insight:** Average profit per item stays positive between **0%** and **20%** (`0.20`), crosses the **$0** break-even line right around **25%** (`0.25–0.27`), and remains permanently negative at every tier above it—plunging past **-$500** at a **57%** discount and bottoming out at **-$1,537** per item at **85%** off.

### 8. Discount Impact on Profit & Profit Margin

<img width="851" height="686" alt="image" src="https://github.com/user-attachments/assets/4340d6b2-4f68-4c23-98fb-7f99963d7950" />

* **Insight:** While annual sales and net profit nearly doubled from 2011 to 2014 (reaching ~$4.3M and ~$504K), capping discounts at 20% is critical—any discount above that threshold flips average order profitability from a $43+ gain into a $45–$90 loss.

---
## Conclusion & Actionable Recommendations

1. **Enforce a 20% Promotional Discount Cap:** Because discounts above **20%–25%** push average order profit permanently below zero without increasing unit volume, standard sales promotions should be capped at **15%–20%**. Require manager approval for any discount above **20%**.


2. **Restructure Pricing & Bundling on Tables and High-Ticket Furniture:** Audit shipping costs and supplier margins on **Tables** (**-$64K** net loss) and high-ticket **Chairs/Bookcases**, or bundle them with high-margin Office Supplies rather than discounting standalone units.


3. **Audit High-Loss Regions:** Review regional pricing and fulfillment fees in **Istanbul**, **Lagos**, **Texas**, and **National Capital**, where high sales volume is currently subsidizing unprofitable discounting policies.
