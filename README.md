# Lab 6

## Purpose

This lab applies the Apriori and FP-Growth algorithms to the publicly available Online Retail dataset from the UCI Machine Learning Repository. The objective is to clean item-level transaction data, identify frequent product combinations, generate association rules, compare algorithm efficiency, and visualize meaningful purchasing patterns.

## Dataset

The notebook downloads the Online Retail dataset directly from UCI. The dataset contains 541,909 item-level records from a UK-based online retailer and covers transactions from December 1, 2010, through December 9, 2011. https://doi.org/10.24432/C5BW33

## Files

- `lab6.ipynb`: Complete analysis, code, visualizations, interpretations, and comparison.
- `README.md`: Overview of the purpose, methods, decisions, expected insights, and challenges.

## How to Run

1. Open the notebook in Jupyter Notebook, JupyterLab, VS Code, or Google Colab.
2. Run the cells from top to bottom.
3. The notebook installs the required Python packages and downloads the dataset automatically.
4. Internet access is required for the initial dataset download.

## Main Analysis Decisions

The cleaning process removes cancelled invoices, missing product descriptions, nonpositive quantities, nonpositive prices, and duplicate rows. Product descriptions are standardized to uppercase.

To keep Apriori computationally practical, the mining analysis uses completed United Kingdom transactions and retains the 50 products that appear in the most invoices. Transactions containing fewer than two retained products are excluded. Both Apriori and FP-Growth use the same Boolean market basket and a minimum support threshold of 2%.

Association rules use a minimum confidence threshold of 50%. The analysis reports support, confidence, lift, leverage, and conviction.

## Key Insights

The notebook identifies the most frequently purchased products, common item co-occurrences, high-support itemsets, and rules with strong confidence and lift. Rules with lift above 1 indicate that the consequent is purchased more often with the antecedent than would be expected if the two purchases were independent.

The most useful business rules are those that combine reasonable support with high confidence and lift. These patterns can support product recommendations, cross-selling, bundles, inventory placement, and promotional planning.

Apriori and FP-Growth should produce the same frequent itemsets when the same basket and support threshold are used. FP-Growth is normally faster because it compresses transaction data into an FP-tree and avoids Apriori's repeated candidate generation.

## Challenges and Resolutions

The original dataset is large and contains thousands of products, making unrestricted Apriori mining computationally expensive. The notebook resolves this by retaining the most frequently purchased products while preserving a large set of real transactions.

Cancelled purchases, returns, duplicate rows, missing descriptions, and inconsistent text values can distort the results. These records are removed or standardized before basket construction.
