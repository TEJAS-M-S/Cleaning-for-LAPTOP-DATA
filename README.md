# DATA Cleaning-for-LAPTOP-DATA
 ### Tools Used

Power BI – Data visualization and dashboard creation

Excel / CSV – Data import, basic structuring, and initial exploration

DAX (Power BI) – Custom measures and calculated columns

Data Cleaning Functions – Power Query for transformation and filtering

 ### Data Source

Kaggle Dataset: “Laptop Price Dataset” (commonly available on Kaggle)

Contains details like brand, CPU, GPU, RAM, screen size, storage type, and price.

Publicly accessible for analytics and learning projects.

 ### Project Overview
The goal was to analyze the laptop market to identify trends in specifications, pricing, and design preferences. The analysis focused on:

CPU & GPU Combinations – Distribution and pairing trends.

Screen Size Popularity – Most common form factors.

Pricing Patterns – How specs impact cost.

Memory Types – Market share of SSDs, HDDs, hybrids.

### Data Cleaning & Processing Steps

Data Import – Loaded CSV file from Kaggle into Power BI.

Column Standardization – Renamed headers for clarity.

Missing Values – Checked for nulls in price, GPU, and memory columns; removed or imputed as needed.

Data Type Conversion – Changed price, RAM, and storage to numerical; ensured screen size was numeric for analysis.

Text Normalization – Unified brand names and memory type labels (e.g., “SSD” vs. “Solid State Drive”).

Outlier Removal – Filtered unrealistic prices/specs (e.g., extremely high or low prices outside reasonable market range).

Feature Extraction – Split combined columns (e.g., CPU model & speed) into separate fields for better analysis.

Data Modeling – Established relationships between CPU, GPU, memory type, and price for Power BI visuals.
