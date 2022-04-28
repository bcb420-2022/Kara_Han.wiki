# Objective
Conduct a GSEA pre-ranked analysis using the ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes, where mesenchymal genes have positive scores and immunoreactive have negative scores.

# Duration
* Estimated Duration: 3 hours
* Actual Duration: 2.5 hours

# Procedure
## Background
* Gene Set Enrichment Analysis (GSEA) is a non-thresholded enrichment analysis that analyzes genes that are neither up-regulated nor down-regulated in the data. 
* Originally designed for microarray data. The original GSEA package assumes that the data is normally distributed and by default uses a moderated T-test to calculate the rank of the genes in this list.
* Since we are using RNA-seq data, we need to calculate the rank ourselves instead of using the default. 
* GSEA walks the list from the top down and then from the bottom up. This is why sign(logFC) needs to be multiplied to -log10(p-value), which represents the strength of the gene, to get the rank.

## Steps
1. Parameters:
* mesenchymal vs. immunoreactive rank file
* genesets from the baderlab geneset collection from March 1, 2021 containing GO biological process, no IEA and pathways.
* maximum gene set size of 200
* minimum gene set size of 15
* gene set permutation
2. Download the pathways from baderlab.
3. Conduct GSEA using the `fgsea` R package with specified parameters above and 1000 permutations.

# Results
1. Explain the reasons for using each of the above parameters.
The ranked list is a list of genes sorted by a metric of differential expression, which provides the gene list to be used in GSEA. The pathways data provides a list of gene sets and their descriptions. The maximum and minimum sizes of gene sets, the permutation method, and the number of permutations affect the Normalized Enrichment Score (NES). NES becomes unstable when the genesets are either too large or too small, so controlling the size of the genesets provides stability (Subramanian, 2005). 

2. What is the top gene set returned for the Mesenchymal subtype? What is the top gene set returned for the Immunoreactive subtype? 

Mesenchymal subtype:
* Hallmark Epithelial-Mesenchymal Transition
* p-value: 0.001161440
* ES: 0.8635293
* NES: 2.567319
* FDR: 0.01793995
* Number of genes in leading edge: 145
* Top gene: FBN1

Immunoreactive subtype:
* Hallmark Interferon Alpha Response
* p-value: 0.004566210
* ES: -0.8569460
* NES: -2.979904
* FDR: 0.02467201
* Number of genes in leading edge: 79
* Top gene: GBP4

# Conclusion and Outlook
As a non-thresholded gene set analysis, GSEA does not use arbitrary cutoffs for differential expression significance as seen in the thresholded gene set analysis. The use of GSEA is to effectively collapse long gene lists into a small number of interpretable biological pathways, but we need to notice the problem that the number of biological pathways could be too large sometimes, defeating the purpose of obtaining more interpretable results. Therefore, it's important to pay attention to the parameters used in GSEA to increase its sensitivity and specificity. 

# References
Subramanian, A., Tamayo, P., Mootha, V. K., Mukherjee, S., Ebert, B. L., Gillette, M. A., Paulovich, A., Pomeroy, S. L., Golub, T. R., Lander, E. S., & Mesirov, J. P. (2005). Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. Proceedings of the National Academy of Sciences of the United States of America, 102(43), 15545–15550. https://doi.org/10.1073/pnas.0506580102

Mootha, V., Lindgren, C., Eriksson, KF. et al. PGC-1α-responsive genes involved in oxidative phosphorylation are coordinately downregulated in human diabetes. Nat Genet 34, 267–273 (2003). https://doi.org/10.1038/ng1180