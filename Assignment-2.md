# Objective
Use the normalized expression data from A1 and rank the genes according to differential expression. Perform a thresholded over-representation analysis and highlight the dominant themes in the top set of genes.

# Duration
* Estimated Duration: 10 hours
* Actual Duration: 16 hours

# Procedure
1. Run ```docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2022```.
2. Create the R Notebook. 
3. Write a brief introduction section with a summary of the normalization and results done in A1 (include basic statistics, e.g. data downloaded from GEO with id X). Assume the audience of the report has not read your A1 report.

## Differential Gene Expression
4. Load the original and normalized count data.
* I tried to source my A1 as a child node in A2 with `knitr`, but I couldn't figure out how to get A1's environment - A1 was either only knitted or I would get an error. I decided to read in the original and normalized count data as .txt files instead since I was spending too much time trying to figure out the child node that I wasn't using my time efficiently anymore.
5. Calculate p-values for each gene in the expression set.
6. Choose a multiple hypothesis correction method and correct the p-values.
7. Show the amount of differentially expressed genes using an MA plot or a Volcano plot and highlight genes of interest.
8. Visualize your top hits using a heatmap. 

## Thresholded Over-Representation Analysis
9. Choose a method to run a thresholded gene set enrichment analysis with the significantly up-regulated and down-regulated set of genes.
10. Choose annotation data. Record the version number.
11. Run the analysis using the up-regulated set of genes.
12. Run the analysis using the down-regulated set of genes.
13. Compare the results to using the whole list (i.e. all differentially expressed genes together vs. the up-regulated and down-regulated differentially expressed genes separately).

## Interpretation: Relating the results back to the initial data and question
14. Find the conclusions or mechanism discussed in the original paper about the over-representation results.
15. Find other publications to support some of my results. 
16. Add references for publications and all the packages that I used.

## Wrapping-up
16. Make sure all the figures have proper heading, labels, and a detailed figure legend. 
17. Make sure the R Notebook compiles.
18. Make sure all the required datasets are uploaded to repo. 

# Results
The MDS plot coloured by cell type shows a clear separation between miR-155 and negative control cell types, suggesting that the two groups are dissimilar. The MDS plot coloured by donor the difference among different donors is not too clear. 

As such, I developed two models: one only with cell type as the factor and the other with both cell type and donor as the factors. The analyses were done using the `limma` package.

The results from the linear models show that there were more significant genes and more genes pass correction in the more complex model with both cell type and donor as the factors. 

The heatmaps show that the conditions don't seem to cluster together. Instead, the heatmap suggests a donor-centric pattern where the expression of both conditions in each patient are similar compared to another patient. 

The ORA shows that the up-regulated genes appear to be linked to the ribosome-mediated cytoplasmic translation of proteins. Ribosome contains rRNAs, and the top REAC result “rRNA processing” further indicates that the up-regulated genes might be involved in the processes that ensure proper ribosome formation in the cytoplasm.

The down-regulated genes are involved in pattern recognition receptor singaling pathway, which includes interferon signaling that is involved in protecting the body against viral infections.

The results for all differentially expressed genes are more general compared to the up-regulated and down-regulated gene sets. These genes are generally involved in RNA processing and ubiqutin mediated proteolysis.

# Conclusion and Outlook
Different methods that one chooses to conduct their analyses result in very different results. It's important to refer to literature and results from previous analyses for choosing the most optimal methods for the analysis of interest. I'll keep that in mind in A3.

# References
1. Olsson, A. M., Povoleri, G., Somma, D., Ridley, M. L., Rizou, T., Lalnunhlimi, S., Macdonald, L., Rajasekhar, M., Martinez-Nunez, R. T., Kurowska-Stolarska, M., & Taams, L. S. (2021). miR-155 overexpressing monocytes resemble HLA highISG15 + synovial tissue macrophages from patients with rheumatoid arthritis and induce polyfunctional CD4+ T cell activation. Clinical and experimental immunology, uxab016. Advance online publication. https://doi.org/10.1093/cei/uxab016

2. Martin Morgan (2021). BiocManager: Access the Bioconductor Project Package Repository. R package version 1.30.16.
https://CRAN.R-project.org/package=BiocManager.

3. Mapping identifiers for the integration of genomic datasets with the R/Bioconductor package biomaRt. Steffen
  Durinck, Paul T. Spellman, Ewan Birney and Wolfgang Huber, Nature Protocols 4, 1184-1191 (2009).

4. BioMart and Bioconductor: a powerful link between biological databases and microarray data analysis. Steffen
Durinck, Yves Moreau, Arek Kasprzyk, Sean Davis, Bart De Moor, Alvis Brazma and Wolfgang Huber, Bioinformatics 21,
3439-3440 (2005).

5. Davis, S. and Meltzer, P. S. GEOquery: a bridge between the Gene Expression Omnibus (GEO) and BioConductor.
Bioinformatics, 2007, 14, 1846-1847.

6. Robinson MD, McCarthy DJ and Smyth GK (2010). edgeR: a Bioconductor package for differential expression analysis
of digital gene expression data. Bioinformatics 26, 139-140.

7. McCarthy DJ, Chen Y and Smyth GK (2012). Differential expression analysis of multifactor RNA-Seq experiments with
respect to biological variation. Nucleic Acids Research 40, 4288-4297

8. Chen Y, Lun ATL, Smyth GK (2016). From reads to genes to pathways: differential expression analysis of RNA-Seq
experiments using Rsubread and the edgeR quasi-likelihood pipeline. F1000Research 5, 1438.

9. Ritchie, M.E., Phipson, B., Wu, D., Hu, Y., Law, C.W., Shi, W., and Smyth, G.K. (2015). limma powers differential
expression analyses for RNA-sequencing and microarray studies. Nucleic Acids Research 43(7), e47.

10. Orchestrating high-throughput genomic analysis with Bioconductor. W. Huber, V.J. Carey, R. Gentleman, ..., M.
Morgan Nature Methods, 2015:12, 115.

11. Hadley Wickham, Romain François, Lionel Henry and Kirill Müller (2021). dplyr: A Grammar of Data Manipulation.
https://dplyr.tidyverse.org, https://github.com/tidyverse/dplyr.

12. Gu, Z. (2014) circlize implements and enhances circular visualization in R. Bioinformatics.

13. Kolberg L, Raudvere U, Kuzmin I, Vilo J, Peterson H (2020). “gprofiler2- an R package for gene list functional
enrichment analysis and namespace conversion toolset g:Profiler.” _F1000Research_, *9 (ELIXIR)*(709). R package
version 0.2.1.

14. Alivernini, S., Gremese, E., McSharry, C., Tolusso, B., Ferraccioli, G., McInnes, I. B., & Kurowska-Stolarska, M. (2018). MicroRNA-155-at the Critical Interface of Innate and Adaptive Immunity in Arthritis. Frontiers in immunology, 8, 1932. https://doi.org/10.3389/fimmu.2017.01932.

15. Jacolien van Rij (2020). plotfunctions: Various Functions to Facilitate Visualization of Data and Analysis. R
package version 1.4. https://jacolienvanrij.com/tutorials.html