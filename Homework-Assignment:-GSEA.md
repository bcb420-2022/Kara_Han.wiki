# Objective

# Duration
* Estimated Duration: 3 hours
* Actual Duration: 

# Procedure
## Background
* Gene Set Enrichment Analysis (GSEA) is a non-thresholded enrichment analysis that analyzes genes that are neither up-regulated or down-regulated in the data. 
* Originally designed for microarray data. The original GSEA package assumes that the data is normally distributed and by default uses a moderated T test to calculate the rank of the genes in this list.
* Since we are using RNA-seq data, we need to calculate the rank ourselves instead of using the default. 
* GSEA walks the list from top down then from the bottom up. This is why sign(logFC) needs to be multiplied to -log10(p-value), which represents the strength of the gene, to get the rank.

# Results

# Conclusion and Outlook

# References