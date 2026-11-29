# A Data-Driven Market Strategy for a New Private Label Coffee Product

ITAO7106 Marketing Analytics, MSc Business Analytics, Queen's Business School (2026)

**Mark: 80%**

## Overview

A UK grocery retailer plans to launch a new private label coffee product. Its commercial success depends on knowing which customers to target, what product they want, how much they will pay and where the product should sit against established brands.

This project combines customer segmentation, conjoint analysis, market share simulation and perceptual mapping to answer those questions, and turns the results into a complete marketing mix (4P) recommendation.

## Business Questions

1. Which customer segment should the new product target?
2. Which product features and price do customers value most?
3. How much market share could the product capture against existing competitors?
4. Where should the product be positioned relative to established coffee brands?

## Data

| Dataset | Contents |
|---|---|
| Retail transactions | 5,000 transaction records, January to August 2025, with customer demographics |
| Prospect customers | Demographic information for 5,000 prospective customers |
| Conjoint survey | Customer ratings of 16 coffee product profiles |
| Product profiles | Attribute levels for each conjoint profile |
| Product attributes | Customer perception scores for 24 coffee brands |

The data was provided by the university for the assignment and is not included in this repository.

## Methodology

### 1. Data preparation and exploratory analysis
- Removed records with missing product IDs and exact duplicates, and capped quantity outliers at the 99th percentile
- Final dataset: 920 customers across 3,059 invoices
- Analysed revenue concentration, spend distribution, monthly trends and category demand

### 2. Customer segmentation
- **RFM analysis:** scored customers on recency, frequency and monetary value using both independent and sequential scoring
- **Hierarchical clustering** (Ward's method) and an elbow plot to choose the number of clusters
- **K-means clustering** (k = 4, 50 random starts) on standardised RFM variables
- **Linear discriminant analysis (LDA):** classified 5,000 prospective customers into segments using demographic data

### 3. Conjoint analysis
- Fractional factorial design of 16 profiles out of 288 possible combinations, confirmed as fully orthogonal
- Individual and aggregate OLS regression to estimate part-worths for price, format, strength, origin and sustainability
- Attribute importance and willingness to pay (WTP) for each attribute level

### 4. Market share simulation
- Simulated choices between three existing competitors and the new product using the maximum utility and logit rules

### 5. Positioning analysis
- Principal component analysis (PCA) of customer perceptions across 24 coffee brands to build a perceptual map

## Key Findings

### Customers
- **39.8% of customers generate 80% of revenue**, so retaining high-value customers matters more than broad acquisition
- K-means identified four segments:

  - **Premium (52 customers):** average revenue £431, 11.3 orders, last purchase 23 days ago
  - **Core (216):** average revenue £146, 5.8 orders, last purchase 30 days ago
  - **Light (416):** the largest group, with only 2.1 orders on average and a last purchase 49 days ago
  - **At-risk (236):** average revenue £36, with no purchase for 144 days on average

- Age, income and household size barely differed between segments, so **behaviour, not demographics, identifies valuable customers**. The lowest income band actually spent the most on average
- Only 120 of 920 customers received the same RFM score under independent and sequential scoring, showing the scoring method materially changes who is classed as valuable

### Product
- **Format is the most important attribute (44%)**. Capsules had the highest part-worth (+0.826) and a WTP premium of £2.26
- **Price is second (30.8%)**, with sensitivity rising sharply at higher prices: the utility penalty at £6 is more than four times that at £4
- A sustainability claim adds a **WTP premium of £0.88**, despite only 9% importance

### Market
- In the simulation, the recommended product captured **38.6% logit share**, making it the market leader, with share taken evenly from all three competitors
- PCA identified two perceptual dimensions explaining 61.2% of variance: **authenticity versus convenience** (PC1, 38.6%) and **quality and premium perception** (PC2, 22.7%)
- Customers will pay more for sustainability but do not use it to tell brands apart, so it should support the product rather than lead its positioning

## Recommendations

**Target segment:** Core Customers (216 customers, 23.5% of the base). They shop roughly every 30 days, which matches a coffee repurchase cycle, and they spend meaningfully while remaining price-conscious.

| | Recommendation |
|---|---|
| **Product** | Dark roast, 100% Arabica blend capsules with a Fairtrade claim, in understated premium packaging |
| **Price** | £4 entry price to reduce adoption risk, with a smaller trial pack rather than launch discounts |
| **Place** | Shelved next to the highest-priced competitor to benefit from price anchoring, with temporary in-store tasting points at launch |
| **Promotion** | Targeted launch offers to Core Customers through the loyalty programme, identified from their transaction behaviour |

## Limitations

- LDA classified prospects with 45.5% training accuracy because demographics barely differ between segments, so prospect classifications should be treated as indicative only
- The transaction data covers less than eight months, which limits analysis of long-term or seasonal patterns
- Conjoint ratings capture stated preferences, which may differ from actual purchasing behaviour

## Repository Structure

```
├── R/
│   └── coffee_market_strategy.R    Full analysis: EDA, RFM, clustering, LDA, conjoint, simulation and PCA
├── report/
│   └── Coffee_Market_Strategy_Report.pdf
└── README.md
```

## Tools

**R:** tidyverse, data.table, MASS, ggfortify, ggrepel, patchwork, flextable

## Author

**Kalyani Kolthay**
MSc Business Analytics (Distinction), Queen's University Belfast
[LinkedIn](https://www.linkedin.com/in/kalyani-sanjay-kolthay)
