# MSCS-634: Advanced Big Data and Data Mining
### Lab 6: Association Rule Mining with Apriori and FP-Growth

**Name:** Oishani Ganguly
---

## Dataset

**Online Retail Dataset** — UCI Machine Learning Repository  
Source: https://archive.ics.uci.edu/dataset/352/online+retail  
541,909 transaction records from a UK-based online gift retailer (December 2010 – December 2011), containing 8 fields: InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, and Country.

---

## Purpose

The goal of this lab is to apply and compare two association rule mining algorithms — **Apriori** and **FP-Growth** — on real transactional retail data to discover meaningful product co-purchase patterns. Specifically, the lab covers:

- **Data Preparation:** Loading the Online Retail Excel file, removing cancelled orders (InvoiceNo starting with 'C'), dropping rows with missing Description or CustomerID, filtering for positive Quantity and UnitPrice, restricting to United Kingdom transactions (~89% of all records), and encoding the cleaned data as a boolean transaction matrix using `TransactionEncoder`
- **Exploratory Visualization:** Seaborn barplot of the top 20 most frequent items by invoice count, basket size distribution histogram, monthly transaction volume bar chart, and a Seaborn heatmap of item co-occurrence among the top 15 products
- **Apriori Mining:** Running the Apriori algorithm at `min_support=0.03` with a `max_len=4` itemset cap; reporting frequent itemset counts by length; visualizing top 20 itemsets by support and the itemset length distribution
- **FP-Growth Mining:** Running FP-Growth with identical parameters; verifying result correctness against Apriori; comparing execution time; visualizing top 20 itemsets and side-by-side runtime bar chart
- **Association Rule Generation:** Deriving rules from both algorithms at `min_confidence=0.50` and `lift>1.5`; reporting support, confidence, and lift for the top rules; producing confidence vs. lift scatter plot, top-15-rules-by-lift barplot, confidence and lift distribution histograms, and a Seaborn confidence heatmap across top antecedent–consequent pairs
- **Comparative Analysis:** Summary comparison table covering runtime, itemset counts, and result equivalence; discussion of algorithmic efficiency differences; identification of challenges and how they were resolved; business interpretation of the strongest rules

---

## Key Insights

### Data Preparation

- After removing cancellations, null values, and invalid records, the UK-only dataset contains 354,321 transaction lines across 16,646 invoices and 3,833 unique products.
- Analysis was restricted to the **top 150 most frequently purchased items** to keep the basket matrix computationally tractable while covering the most commercially relevant products.
- Transaction volume peaks sharply in November 2011, consistent with pre-Christmas gifting behavior. This seasonal concentration means many strong associations reflect deliberate gift set purchases.

### Frequent Itemset Mining

- Both algorithms produce **identical frequent itemsets** at the same support threshold — the verification step confirmed zero discrepancies between Apriori and FP-Growth outputs.
- At `min_support=0.03`, the dataset yields hundreds of frequent itemsets, with most being 1- and 2-item combinations. The count drops exponentially at lengths 3 and 4, consistent with the downward closure property and the natural sparsity of retail transaction data.

### Association Rules

- Rules with the highest lift values connect **thematically coordinated gift items** — matching product lines (e.g., heart-shaped decorations, retrospot-patterned products, storage jar sets) that customers purchase together as part of a deliberate set.
- Rules with very high confidence but moderate lift typically involve one highly popular item as the consequent; the most actionable rules for targeted recommendations combine both high confidence and high lift.
- The confidence heatmap reveals directional purchase signals: certain antecedents strongly predict specific consequents, while others show symmetric co-purchase patterns.

### Algorithm Comparison

- **FP-Growth was faster than Apriori** on this dataset. Apriori's candidate generation becomes expensive as itemset length grows; FP-Growth avoids this by compressing all transactions into an FP-tree in two passes and mining patterns directly without enumerating candidates.
- On larger, denser datasets the FP-Growth speedup would be even more pronounced. Apriori's candidate explosion is worst when many frequent items exist and the dataset is dense — exactly the conditions that scale naturally with FP-Growth's tree-based approach.
- For a dataset of this scale, **FP-Growth is the recommended algorithm** for production use.

---

## Challenges and Decisions

**Dataset scoping:** The full 3,833-item product catalog would produce an intractable number of candidate itemsets. Analysis was restricted to the top 150 items by invoice frequency — a principled cutoff that covers the most commercially relevant products and produces interpretable rules without sacrificing algorithmic correctness.

**Support threshold calibration:** Retail transaction data is inherently sparse. The threshold of 3% was selected iteratively: thresholds above ~8% produced too few multi-item frequent itemsets, while thresholds below ~1% generated thousands of rules with marginal lift that were difficult to interpret meaningfully.

**Cancellation filtering:** Including cancelled orders (InvoiceNo starting with 'C') would introduce negative associations — items that appear together in cancellations might incorrectly appear as co-purchase pairs. Removing them is essential for valid market basket analysis.

**Seaborn usage:** Unlike prior labs (which used matplotlib only), this lab explicitly requires Seaborn for barplots and heatmaps. Seaborn was used for item frequency charts, rule barplots, and heatmaps. Matplotlib was retained for histograms and scatter plots where tighter control over colorbar integration was needed.

**Visualization Design:** All charts use a consistent color scheme (Blues for Apriori, Greens for FP-Growth, OrangeRed for rules), clear axis labels, and readable label truncation for long product description strings.
