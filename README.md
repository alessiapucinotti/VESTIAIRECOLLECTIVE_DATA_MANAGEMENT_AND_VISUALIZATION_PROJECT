# VESTIAIRECOLLECTIVE_DATA_MANAGEMENT_AND_VISUALIZATION_PROJECT
# Second-Hand Luxury: Vestiaire Collective Data Analysis

**MSc Business Analytics | Trinity College Dublin**
*Data Management & Visualization Project*

## About The Project
I analyzed data from **Vestiaire Collective** to understand what actually drives sales in the second-hand luxury market. Instead of just looking at sales volume, I dug into the relationship between listing attributes, brand reputation, and sustainability metrics.

My main goal: **Predict resale success and optimize pricing strategies.**

## The Stack
* **Database:** MySQL (ERD Design and logical modeling)
* **Data Cleaning:** R (tidyverse, outlier handling, log transformations)
* **Visualization:** Tableau
* **Presentation:** Canva



### 1. Database Design
I didn't just dump data into a table. I designed a normalized relational database (MySQL) to model the marketplace structure correctly:
* [cite_start]**Entities:** Brands, Sellers, Products, Warehouses, and Price Snapshots [cite: 84-93].
* **Logic:** I linked products to price snapshots to allow for tracking value changes over time.

### 2. Cleaning & Engineering (R)
The raw dataset required significant processing. Here is how I handled it:
* **Imputation:** The `buyers_fees` column had ~13k missing values. [cite_start]I imputed these using the median to avoid skewing the data with outliers [cite: 150-151].
* [cite_start]**Log Transformation:** Since luxury prices vary wildly, I applied log transformations to `price_usd` and `seller_earning` to normalize distributions for better analysis[cite: 157].
* [cite_start]**Feature Creation:** I calculated metrics like `seller_margin` (profit) and `commission_rate` to understand the platform's cut [cite: 159-163].

### 3. Analysis & Dashboarding
I moved the clean data to **Tableau** to visualize three key areas:
* **Brand Power:** Comparing listings vs. actual revenue.
* **Marketplace Dynamics:** Analyzing the "Attention-Action Gap" (likes vs. buys).
* **Eco-Impact:** Measuring CO2 reduction and cost-per-wear.

## Key Findings
* [cite_start]**The "Gucci Effect":** My analysis showed Gucci consistently outperforms other brands in both listings and revenue[cite: 176, 188]. Brand equity is the #1 driver of trust.
* [cite_start]**The Price Sweet Spot:** Items priced **$300–$700** sell the fastest[cite: 178, 191]. Anything higher requires significantly more "likes" to convert.
* [cite_start]**Sustainability ROI:** I found that while luxury has a high upfront cost, the "cost per wear" is drastically lower (e.g., coats worn avg. 114 times) compared to fast fashion, justifying the environmental footprint[cite: 181].

## Repository Structure
* `/sql` - `schema_creation.sql` (Table definitions and ERD)
* `/r_scripts` - `cleaning_pipeline.R` (Data transformation logic)
* `/docs` - Project report

---
*Created by Alessia Pucinotti*
