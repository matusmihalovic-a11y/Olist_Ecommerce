# Olist Ecommerce Sales Analysis

This repository contains a portfolio-style analysis of the Olist ecommerce dataset.

## Project scope
The notebook covers:
- data profiling
- time analysis
- delivery analysis
- revenue analysis
- customer analysis
- geographic analysis
- product analysis
- customer segmentation
- a basic ML classification example

## Main insights
- Revenue growth is driven mainly by order volume, while average order value stays relatively stable.
- Customer retention is very low, with most customers placing only one order.
- Customer distribution is heavily concentrated in a few Brazilian states.
- Product demand follows a long-tail pattern: no small set of products dominates sales or revenue.
- High-value customers contribute a large share of revenue.
- After removing data leakage, a simple logistic regression model reached about 68% accuracy in identifying high-value customers using purchase frequency.

## Files
- `Olist_Ecommerce_GitHub_Clean.ipynb` — cleaned notebook version for GitHub
- `olist_powerbi_dataset.csv` — optional export for reporting/dashboard work
- `Data/` — source CSV files

## How to run
1. Create a `Data` folder in the repository root.
2. Put the required Olist CSV files into that folder.
3. Open the notebook and run cells from top to bottom.

## Dataset
Brazilian ecommerce public dataset by Olist.
