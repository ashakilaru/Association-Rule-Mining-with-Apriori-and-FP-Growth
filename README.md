# MSCS_634_Lab_6

This repository contains a Jupyter Notebook for Lab 6: Association Rule Mining with Apriori and FP-Growth.

## Purpose

The notebook analyzes the UCI Online Retail transactional dataset to identify frequent itemsets, generate association rules, and visualize meaningful product relationships.

## Key insights

- The data was cleaned to remove negative quantities, zero prices, and non-product postage records before mining.
- Apriori and FP-Growth both discovered frequent itemsets at the same support threshold, but FP-Growth was faster in this experiment because it uses an FP-tree structure.
- The strongest rules reveal clear product bundles and complementary purchases, which are useful for recommendations and market basket analysis.

## Challenges and decisions

- The original retail file contained rows that were not suitable for transaction mining, so the notebook filters out invalid records.
- A support threshold of 0.015 was chosen to balance interpretability and computational efficiency.
- The notebook uses Seaborn and Matplotlib to make the analysis easier to interpret.

## How to run

1. Create and activate a Python virtual environment.
2. Install the required packages from requirements.txt.
3. Open the notebook in Jupyter Notebook or JupyterLab and run all cells.
