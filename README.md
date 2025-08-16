# ecommerce-petstore-powerbi

---

## Project summary
This repository contains a Power BI project that analyzes ecommerce sales for a fictional pet-supply retailer, **Whiskique**. The goal is to turn transactional data into actionable business intelligence: increase sales, reduce operating costs (especially shipping), and identify cross-sell / bundling opportunities. Deliverables include three interactive dashboards, a clean data model, and a set of DAX measures & Power Query transformations that support scenario (what-if) analysis.

---

## Table of contents
- [Project summary](#project-summary)  
- [Key business goals](#key-business-goals)  
- [Dashboards included](#dashboards-included)   
- [Data preparation & model](#data-preparation--model)  
- [Key measures (DAX)](#key-measures-dax)  
- [What-If analysis (shipping)](#what-if-analysis-shipping)  
- [Main insights & recommendations](#main-insights--recommendations)    
- [Folder structure](#folder-structure)    
- [License & contact](#license--contact)

---

## Key business goals
- **Increase customer reach and sales** via upsell, cross-sell, bundles and subscriptions.  
- **Reduce operating costs** — with emphasis on shipping optimization and order consolidation.  
- **Provide decision-support** through interactive dashboards that let stakeholders simulate shipping and pricing scenarios.

---

## Dashboards included
1. **Executive Summary** — high-level KPIs (Sales, Profit, Margin), trend visuals, and drill-throughs by product and geography for leadership. 
![Executive Summary Dashboard](docs/executive_summary.jpg) 
2. **Shipping Metrics (What-If)** — interactive what-if parameter to simulate different incremental shipping multipliers by order quantity; shows baseline vs simulated shipping and difference (savings/cost).
![Shipping Metrics Dashboard](docs/shipping_metrics.jpg)   
3. **Market Basket Analysis** — visuals and tables showing frequently purchased product pairs and candidate bundles for cross-sell and promotions.
![Market Basket Analysis Dashboard](docs/market_basket.jpg) 

---

## Data preparation & model
**Power Query (ETL) highlights**
- Merge `Products` shipping cost into `Sales` by `Stock Code` — create `Shipping Cost` column in `Sales`.  
- Replace inconsistent product descriptions (e.g., `"Indoor Pet Camera (Wi-Fi)" → "Indoor Pet Camera"`) for consistent grouping.  
- Duplicate `Sales` → `Invoice Totals` and group by `Invoice No` to get `Total Quantity` and `Total Sales` for invoice-level analysis.

**Modeling**
- Use `Sales` as the central fact table; relate `Products`, `Customer`, and `State Mapping` dimension tables on appropriate keys.  
- Adopt a star schema for performance and clarity.

---

## Key measures (DAX)
```dax
-- Shipping (Baseline)
Shipping (Baseline) = 
    SUMX(Sales,
        IF( Sales[Quantity] = 1, Sales[Shipping Cost],
            Sales[Shipping Cost] + ((Sales[Quantity] - 1) * (Sales[Shipping Cost] * 0.7)) 
        )
    )
```

```dax
-- Blended Shipping Cost Factor
Blended Shipping Cost Factor = 
    IF('what-if quantity'[what-if quantity Value] <= 1, 1,
        IF('what-if quantity'[what-if quantity Value] <= 2, 0.8,
            IF('what-if quantity'[what-if quantity Value] <= 4, 0.6,
                IF('what-if quantity'[what-if quantity Value] <= 7, 0.5,
                    IF('what-if quantity'[what-if quantity Value] <= 9, 0.4,
                        0.3
                    )
                )
            )
        )
    )
```

```dax
-- Shipping (What-If)
Shipping (what-if) = 
    SUMX(Sales,
        IF( Sales[Quantity] = 1, Sales[Shipping Cost],
            Sales[Shipping Cost] + ((Sales[Quantity] - 1) * (Sales[Shipping Cost] * [Blended Shipping Cost Factor])) 
        )
    )
```

```dax
-- Shipping (Difference)
Shipping (Difference) = [Shipping (Baseline)] - [Shipping (what-if)]
```

---

## What-If analysis (shipping)
- A What-If parameter (integer slider: 1 → 20) maps to a **Blended Shipping Cost Factor** using nested IF logic.  
- Baseline uses `0.7` as the multiplier for extra units. Changing the parameter simulates different incremental rates, showing `Shipping (What-If)` and `Shipping (Difference)` across orders or products.  
- Use the slicer to test scenarios and quantify potential shipping savings before negotiating carrier contracts or changing fulfillment strategies.

---

## Main insights & recommendations
- **High-volume, low-ship-cost SKUs** are good candidates for **subscription** and **bulk-buy promotions** to increase LTV.  
- **Heavy or large items** with high shipping cost should be evaluated for consolidation, regional warehousing, or special shipping fees.  
- **Bundles** identified from market-basket analysis can increase attach-rate and average order value.  
- Use the what-if model to prioritize carrier negotiations and consolidation pilots where savings are largest.

---

## Folder structure
```
ecommerce-petstore-powerbi/
├─ dashboard/                   # Power BI .pbix files
│  └─ e-commerce analysis.pbix
├─ datasets/                    # Original datasets
│  ├─ Sales.csv
│  ├─ Products.csv
│  ├─ Customers.csv
│  └─ StateMapping.csv
├─ docs/                        # Visuals for README or dashboards
├─ README.md
└─ LICENSE
```

---

## License
Released under the **MIT License** — see `LICENSE` for details.

---

## Author / Contact
**Ahmed Mohammed** — Data Analyst  
Connect on LinkedIn or open an issue in this repo for a PBIX walkthrough or help adapting this for your business.
🔗 [LinkedIn Profile](https://www.linkedin.com/in/ahmed-mohammed-112637344)