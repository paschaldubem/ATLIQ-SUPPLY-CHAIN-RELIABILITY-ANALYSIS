# ATLIQ SUPPLY CHAIN RELIABILITY ANALYSIS



# TABLE OF CONTENTS
- [BACKGROUND](#background)
- [DATA STRUCTURE](#data-structure)
  -  [DATA MODEL](#data-model)
  -  [DATA PIPELINE](#data-pipeline)
- [EXECUTIVE SUMMARY](#executive-summary)
- [INSIGHTS DEEP DIVE](#insights-deep-dive)
- [RECOMMENDATIONS](#recommendations)
- [ASSUMPTIONS AND CAVEATS](#assumptions-and-caveats)
- [NEXT STEPS](#next-steps)



## BACKGROUND

AtliQ Mart is an emerging organic Fast-Moving Consumer Goods (FMCG) retailer and manufacturer with operations in Gujarat state (Ahmedabad and Vadodara), Western India, with a chain of over 50 supermarkets. They specialize only in a few products and recently expanded operations to a third city located in New Jersey, USA, aiming to disrupt the market in the cities they operate in.

In recent months, the leadership team noticed a worrying trend: despite rising demand, customer satisfaction had begun to slip, as loyal buyers began voicing frustration over poor order management and delivery performance.

As the supply chain analyst, my objective for this engagement is to identify root causes of the **poor supply chain reliability** and uncover the **operational bottlenecks** behind these service gaps, quantify the financial and business impact on customers and products, and recommend prioritized operational improvements before further company-wide scale-up.

This report documents the end-to-end analytical approach using four months of transactional data (March–June).


#

#### My insights and recommendations span the following to address leadership’s key question: 

*“Where exactly are we losing reliability in our supply chain, and how much revenue is that costing us?”*


To address this, this project is focused on these key areas:

1.	**Supply Chain Reliability**: The evaluation of current **on-time %, in-full %, and on-time/in-full % delivery rate** trends over time and quantification of the revenue loss attributed to undelivered orders.
   
3.	**Customer Performance**: An analysis of the top revenue-driving customers and products with their corresponding OTIF% and OTIF discrepancies to pinpoint *high-impact problem zones* caused by poor supply chain reliability.
   
4.	**Geographic Performance**: An understanding of the home and foreign customer regions to evaluate which cities are the critical revenue drivers and most affected by the current supply chain challenges.

   


## DATA STRUCTURE
### DATA MODEL

The dataset comprised transactional order and delivery records, structured into four relational tables in Supabase (PostgreSQL): *dim_customers, dim_products, fact_aggregate, and fact_order_line*, with over **24,000 records** spanning 4 months (Mar-June).

Each table’s descriptions and corresponding entity relationship diagrams are as follows:



**Dim_customers**

<img width="358" height="241" alt="Screenshot 2025-11-11 020543" src="https://github.com/user-attachments/assets/15261412-569a-474d-b953-462cdcace18b" />

1.	**customer_id**: A unique identifier for each customer record; used as the primary key in the dimension.
2.	**customer_name**: The full name of the customer (e.g., retailers/supermarkets) as recorded in the system.
3.	**city**: The city or region where the customer is located.
4.	**currency**: The currency code (e.g., INR, USD) that the customer uses for transaction/accounting.


**Dim_products**

<img width="455" height="311" alt="Screenshot 2025-11-11 020549" src="https://github.com/user-attachments/assets/03d1d0aa-bb8a-4062-ac1a-148d8740aa4d" />

1.	**product_name**: The descriptive name of the product (e.g., “AM Milk 500”).
2.	**product_id**: A unique identifier for each product, the primary key in this product dimension table.
3.	**category**: The product classification (e.g., dairy, beverages) used for grouping.
4.	**price_INR**: The price of the product in Indian Rupees, if applicable.
5.	**price_USD**: The price of the product in US dollars, useful for global reporting or currency conversion.


**Fact_aggregate**

<img width="406" height="356" alt="Screenshot 2025-11-11 020554" src="https://github.com/user-attachments/assets/2c707322-e7c1-4e30-9635-056740d65499" />

1.	**order_id**: The unique identifier of the order (order header level), one row per order.
2.	**customer_id**: The foreign key referencing the dim_customers table for the order header.
3.	**order_placement_date**: The date the order was placed (order header level).
4.	**on_time**: A coded indicator (e.g., 1/0 or “Yes”/“No”) showing whether the entire order was delivered on time according to criteria.
5.	**in_full**: A coded indicator showing whether the entire order quantity was delivered in full.
6.	**OTIF**: A coded indicator showing whether the order was both delivered on time and in full.


**Fact_order_line**

<img width="438" height="529" alt="Screenshot 2025-11-11 020601" src="https://github.com/user-attachments/assets/78b65984-0476-425f-82e8-eea2dba91e7a" />

1.	**order_id**: The unique identifier of the customer order (at the order header level) to which this line belongs.
2.	**order_placement_date**: The date on which the order was placed by the customer.
3.	**customer_id**: The foreign key referencing the dim_customers table, linking this order line to a customer.
4.	**product_id**: The foreign key referencing the dim_products table, linking this line to a product.
5.	**order_qty**: The quantity of the product ordered in this particular line.
6.	**agreed_delivery_date**: The committed delivery date agreed with the customer (promised/must-deliver by this date).
7.	**actual_delivery_date**: The date on which the last item/product of the line was actually delivered.
8.	**delivery_qty**: The quantity of the product that was delivered for this line.
9.	**In Full**: A coded indicator (e.g., 1/0 or “Yes”/“No”) indicating whether the line was fulfilled in full (delivery_qty ≥ order_qty).
10.	**On Time**: A coded indicator (e.g., 1/0 or “Yes”/“No”) indicating whether the delivery was met by the agreed_delivery_date.
11.	**On Time In Full**: A coded indicator combining both conditions (line delivered on time and in full).


### DATA PIPELINE

The automated n8n workflow architecture below, which is responsible for ingesting raw transactional data and its migration from Gmail to the PostgreSQL database hosted on the cloud using Supabase, can be downloaded [HERE](https://github.com/paschaldubem/ATLIQ-SUPPLY-CHAIN-RELIABILITY-ANALYSIS/blob/main/ATLIQ%20SUPPLYCHAIN%20DATA%20MIGRATION%20n8n%20WORKFLOW.json) in JSON 

<img width="1654" height="907" alt="Screenshot 2025-11-11 012626" src="https://github.com/user-attachments/assets/f8c5478c-9488-4ca0-b02e-274aedc03079" />

Quadratic (AI spreadsheet tool) was used to import the data, which was cleaned, enriched, and then aggregated. It can be accessed [HERE](https://app.quadratichq.com/file/d12a79d0-640e-4ccd-9bb2-e1e621301416)

The *interactive Power BI reports* displaying key insights and KPIs can be viewed [HERE](https://app.powerbi.com/view?r=eyJrIjoiZTU3NThlYTUtZWEzNC00YzVmLWI5YTAtM2ViYjA0ZmUyZTk5IiwidCI6IjI5ZTg2YjVlLTVkMDctNGExNC1hZDQ0LWFiOTQ3NmUwZGE4NyJ9&pageName=737e876ca3056c04f6c7)


## EXECUTIVE SUMMARY 

### OVERVIEW

Over the *four-month period (March-June)*, AtliQ’s supply chain reliability has critically underperformed. The On-Time-In-Full (OTIF) Percentage averaged **28.8%** across the company (**fewer than 3 in 10 orders** on time and in full), with city-level OTIF% ranging between **29.4% and 27.9%* (*Vadodara* at the low end). The poor reliability coincided with an estimated **₹32.5m in lost revenue**, approximately **3.4% of generated revenue (₹946m)**, which also declined MoM **(₹345m - ₹232m)** within that same period, suggesting customers are scaling back orders in response to service issues.

*Price Rite*, a key customer located in the US, has suffered abysmally **low OTIF%, IF%, and OTIF discrepancy at 8.7%, 17%, and 54%**, respectively, suggesting *severe supply availability and inventory forecasting problems*, though they rank in the top 5 spenders globally for AtliQ, generating over **₹48m** in order value. Immediate action is required here to preserve the customer relationship.

*Dairy products* were the single largest contributor to losses of **over ₹22M** in revenue leakages due to **153k** of incomplete deliveries, resulting primarily from really *low IF% and OT% rates* at **56.6% and 62.5%**, respectively, which still points to poor inventory forecasting.

Below is a preview of the Power BI report pages. deeper insights are explored throughout this report, but you can access the interactive report [HERE](https://app.powerbi.com/view?r=eyJrIjoiZTU3NThlYTUtZWEzNC00YzVmLWI5YTAtM2ViYjA0ZmUyZTk5IiwidCI6IjI5ZTg2YjVlLTVkMDctNGExNC1hZDQ0LWFiOTQ3NmUwZGE4NyJ9&pageName=737e876ca3056c04f6c7)

<img width="1571" height="881" alt="Screenshot 2025-11-12 122149" src="https://github.com/user-attachments/assets/9c7f9a65-721b-4614-9fe7-d95678ac1603" />



## INSIGHTS DEEP DIVE 

### SUPPLY CHAIN HEALTH/RELIABILITY 

<img width="1570" height="878" alt="Screenshot 2025-11-12 122203" src="https://github.com/user-attachments/assets/ef2e6b61-8592-4a06-92c2-52bbbbafb21d" />

●	Between March and May, OTIF trended downwards by **6.4 percentage points**, from **29.7% to 27.9%**, which already falls considerably below the *FMCG industry benchmark of at least **85-90%**.

●	Atliq has lost about **3.4% (₹32.5m)** of revenue in the last *4 months (₹946m)*, largely due to large numbers of incomplete deliveries **(153k)**, with *dairy products* leaking the most of the three categories **(₹22.2m)**.

●	Average **OT% (59.3%)** and **IF% (52.6%)** were also considerably low, with *dairy products* being the hardest hit category at **56.6% (IF%) and 62.5% (OT%)**, falling below the *benchmark of at least **90%**, indicating quantity shortfalls, which points to not only poor inventory replenishment and stockouts but logistics failure as well. This underperformance directly undermines customer trust and shelf availability in downstream retail partners.

●	Revenue declined from **₹345m to ₹232m** between March and May and is still on a downward trend, most likely because customers are scaling back order placements due to the poor reliability of AntiQ’s supply chain.

●	There is a *positive correlation* between low OT% and IF% and increasing revenue losses, where dairy products are again the worst hit.


### CUSTOMER PERFORMANCE

<img width="1061" height="830" alt="Screenshot 2025-11-11 174538" src="https://github.com/user-attachments/assets/035e052d-6d23-460e-b066-867be4c9f79b" />

Customer analysis revealed a worrying imbalance: High-value customers were receiving poor service quality.

●	*Price Rite* is a key US customer generating over **₹48m** in revenue in orders but suffers from a **critically low OTIF% of 8.7%** (*barely one in ten of its orders meet OTIF standards*); this is primarily as a result of a very low in-full delivery%, which also contributes to its OTIF discrepancy% being as high as *54%*; this soars above the *industry benchmark of 5%*, severely threatening long-term retention.

●	Rel Fresh is a multinational with branches in both India and the US; they are by far our best customer, generating over ₹81m in order value, but their IF delivery % (56.7%) requires improvement.

●	*4 out of the top 5 customers* based on order value are primarily US-based, and they collectively have underperforming IF%, which points to issues with *stockouts and inventory inefficiencies abroad*.

●	Fairway Market had the **lowest OTIF% at 5.8%** while generating over **₹45m** in revenue; we also lost over **₹3m** from them in this same 4-month period due to incomplete orders. These metrics need to be improved on to prevent churn


<img width="428" height="321" alt="Screenshot 2025-11-11 180958" src="https://github.com/user-attachments/assets/cbc7fecf-267f-45ee-95d3-5f4146da1a9f" />

●	There is a *negative correlation between OTIF% and revenue loss*, indicating that low OTIF% causes customers to churn, evident by increased revenue losses.


### GEOGRAPHIC PERFORMANCE

<img width="1335" height="475" alt="Screenshot 2025-11-11 183756" src="https://github.com/user-attachments/assets/513b8442-c994-4f9d-9f05-9bfd5cebf1e5" />

●	*New Jersey, USA*, generated us revenue of about **₹526m**. But we lost an estimated **₹18m** due to undelivered order quantities, highlighting significant customer dissatisfaction and possible churn.

●	Globally, *US-based customers generate a lot more income*, occupying all the spots in the *top 5 highest revenue drivers by order value* with a total combined value of over **₹326m of the ₹946m** generated during that 4-month period, making the city a significant player in AtliQ’s bottom line.

<img width="872" height="230" alt="Screenshot 2025-11-11 205058" src="https://github.com/user-attachments/assets/f673627c-c7c8-4fc6-bb86-3d2363fe9476" />

●	*Ahmedabad* is home to India's *top 5 highest revenue-driving customers* for AtliQ, but even here reliability slipped below *20%* for accounts like Acclaimed stores **(₹34m revenue)**. In particular, they need their **low OTIF% (19.5%)** to be addressed so as to preserve customer relationships and prevent churn.

<img width="464" height="300" alt="Screenshot 2025-11-11 181737" src="https://github.com/user-attachments/assets/5e57e3a8-739f-4a6c-bb81-a0fbf8aab802" />

●	The OTIF delivery percentage has remained very low across all cities, ranging from **27.9% to 29.4%**, with Vadodara at the end of this spectrum, which is far below the industry benchmark of **90-95%** for FCMG companies. This only further underscores how extensive the geographic spread is and shows that AtliQ’s operational bottlenecks cross borders; *upstream constraints in India cascade into downstream shortages in U.S. distribution*.


##
   
## RECOMMENDATIONS 

*The data tells a clear story*: 

**AtliQ’s growth has outpaced its supply chain maturity.**

High demand, especially from export markets, is straining inventory systems designed for smaller, domestic volumes. The company’s challenge is not in generating orders but in keeping promises at scale.

Based on the insights above, I would recommend the following actions be taken by *supply chain management and inventory planning.*

1.	**Immediate Actions (0–30 days)**
  - **Customer Relationship Recovery (Price Rite & Fairway Market)**
    -  Form a cross-functional task force team (Account Manager + Operations + Planning).
    -  Prioritize these accounts for immediate inventory allocation for forthcoming orders and clarify short-term delivery commitments.
    -  Communicate a concrete service restoration plan with visible targets (e.g., **+20 pp OTIF within 60 days**) to reduce churn risk.
   
  - **Stabilize Dairy Fulfilment**
    -  Conduct an SKU-level inventory audit to identify top loss-causing SKUs and allocate buffer stock.
    -  Temporarily restrict new bulk orders until supply stabilizes.
    -  If demand remains very strong, look to form short-term partnerships with third-party manufacturers to boost delivery until you ramp up capacity for internal product availability.

2. 	**Short-Term (1–3 months)**
   -  **Recalibrate Forecasting & Safety Stock**
      -  Use recent order trends to update forecasts; implement safety stock for high-velocity SKU like dairy products (butter)
      -  Target In-Full % ≥ 90% for top 5 SKUs.
      -  Introduce priority allocations for high-value customers and high-margin SKUs
    
   -  **Segment Customers by Criticality**
      -  Introduce differentiated SLA (service level agreements) commitments and monitoring as well as OTIF targets per segment (Tier 1 = key accounts ≥ 95% OTIF, Tier 2 = regional).
    
3.  **Medium Term (3–6 months)**
   -  **Process Modernization**
      -  Improve warehouse operations (slotting, picking accuracy) to reduce line shortfalls and expedite shipments
    
   -  **Analytics & Monitoring**
      -  Finalize the n8n-Supabase-Power BI automated pipeline for live KPIs and alerts. Create OTIF dashboards with customer-level alerts when OTIF falls below thresholds.
    
4.	**Long Term (6–12 months)**
   -  **Strategic Capacity Expansion**
      -  Establish a local fulfilment hub in the U.S. to service top customers faster, reduce international replenishment latency, and shorten delivery lead times.
      -  Qualify secondary suppliers for dairy SKUs to mitigate the risk of single-source dependency.


  

## ASSUMPTIONS AND CAVEATS 

TThroughout this project, several challenges and assumptions were made to maintain data accuracy and scalability and ensure smooth system adoption.
1.	**Data quality**: Source data required date standardization (Excel’s mm-dd-yyyy→ ISO yyyy-mm-dd) before loading into Supabase; transformation steps were added to the n8n workflow to account for further date format changes.
2.	**AI assistance**: I had to validate all the AI-generated python code in Quadratic after spotting and manually correcting key formular errors made when calculating for key KPI metrics like % on-time and in-full orders
3.	AI is still not 100% reliable, so understandably so, a number of the insights figures generated were slightly wrong, so I built out an elaborate Power BI report to calculate and visualize all the insights dynamically.
4.	**Benchmarks**: Industry reference = FMCG OTIF target ≥ 90%; On-Time ≥ 95%; In-Full ≥ 95%.



## NEXT STEPS
1.	**Immediate execution**: Assemble the “customer rescue” and “dairy stabilization” working groups; implement emergency allocations and communicate to key customers within 48–72 hours.
2.	*Launch the Reliability Dashboard* in Power BI with real-time OTIF and revenue-loss monitoring and reports with alerting.
3.	*Run monthly performance reviews* to track improvements in OTIF %, On-Time %, and In-Full % 
4.	*Prepare an investor-ready reliability report* once OTIF exceeds 85% to communicate operational recovery progress.
5.	**Strategic planning (6–12 months)**: Evaluate the fulfilment network for U.S. operations (local buffers/hubs) and supplier contract renegotiations for perishable/dairy SKUs.




