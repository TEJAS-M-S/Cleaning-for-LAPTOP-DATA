# DATA Cleaning-for-LAPTOP-DATA
## Table Of Contents
---
- [Tools Used](#Tools-Used)
- [Project Overview](#project-overview)
- [DataSource](#Data-Source)
- [Data Cleaning & Processing Steps](#DataCleaning-ProcessingSteps)
- [Recomendation](#recomendations)

🧰
 ### Tools Used
---

Power BI – Data visualization and dashboard creation

Excel / CSV – Data import, basic structuring, and initial exploration

DAX (Power BI) – Custom measures and calculated columns

Data Cleaning Functions – Power Query for transformation and filtering

ℹ️
 ### DataSource
---

Kaggle Dataset: “Laptop Price Dataset” (commonly available on Kaggle)

Contains details like brand, CPU, GPU, RAM, screen size, storage type, and price.

Publicly accessible for analytics and learning projects.

 ### Project Overview
 ---
The goal was to analyze the laptop market to identify trends in specifications, pricing, and design preferences. The analysis focused on:

CPU & GPU Combinations – Distribution and pairing trends.

Screen Size Popularity – Most common form factors.

Pricing Patterns – How specs impact cost.

Memory Types – Market share of SSDs, HDDs, hybrids.

### DataCleaning&ProcessingSteps
---

Data Import – Loaded CSV file from Kaggle into Power BI.

Column Standardization – Renamed headers for clarity.

Missing Values – Checked for nulls in price, GPU, and memory columns; removed or imputed as needed.

Data Type Conversion – Changed price, RAM, and storage to numerical; ensured screen size was numeric for analysis.

Text Normalization – Unified brand names and memory type labels (e.g., “SSD” vs. “Solid State Drive”).

Outlier Removal – Filtered unrealistic prices/specs (e.g., extremely high or low prices outside reasonable market range).

Feature Extraction – Split combined columns (e.g., CPU model & speed) into separate fields for better analysis.
🔗
Data Modeling – Established relationships between CPU, GPU, memory type, and price for Power BI visuals.
---
<img width="1971" height="1125" alt="image" src="https://github.com/user-attachments/assets/080416d1-4a0c-40a1-8083-56a294a5621d" />
<img width="1971" height="1125" alt="image" src="https://github.com/user-attachments/assets/a68218fe-9542-41c1-a834-7356be5ba6ce" />
<img width="1262" height="720" alt="image" src="https://github.com/user-attachments/assets/51dd59a0-09ca-485e-85ad-cbb51536cc34" />
<img width="1971" height="1125" alt="image" src="https://github.com/user-attachments/assets/44242a0f-6e3e-460b-88d6-47118a95f8eb" />

### Recomendations
---
1.Analytical Recommendations

Highlight Key Insights with Numbers

Example: "SSD adoption stands at ~78%, showing a clear shift from HDDs."

This gives your audience concrete takeaways instead of general statements.

Add Benchmark Comparisons

Compare findings with previous years or other datasets to show market trends over time.

Segment the Market

Break down trends by brand, price segment, or user category (gaming, business, budget).

2.Business Recommendations (from the analysis)

Manufacturers should focus on 14–15.6” screen sizes, as they dominate the market share.

Retailers can create bundles with SSD upgrades since demand is shifting toward faster storage.

Marketing teams should highlight GPU benefits, as they strongly influence pricing and customer decisions.

Budget laptop makers could target entry-level customers with balanced CPU/GPU setups without overpricing.

3.Project Improvement Recommendations

Use Advanced Power BI Features – Implement drill-throughs, filters, and bookmarks for better user interaction.

Incorporate Predictive Analysis – Use machine learning models to forecast laptop prices based on specs.

Add Real-Time Data – Connect to APIs or web scrapers for updated laptop listings.

Include Competitor Analysis – Compare two or more brands’ pricing and features directly.

📁
 ### Dataset References (Kaggle & Open Data)
---
1.Kaggle – Laptop Price Dataset
https://www.kaggle.com/datasets/muhammadshahidazeem/laptop-prices
(Contains brand, CPU, GPU, RAM, screen size, storage type, and price details.)

2.Kaggle – Laptop Price Comparison Data
https://www.kaggle.com/datasets/ionaskel/laptop-prices

3.Kaggle – Laptop Specifications & Prices Dataset
https://www.kaggle.com/datasets/abdulbasit96/laptop-prices-and-specs

##bold##


#italic#
