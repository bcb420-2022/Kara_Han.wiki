# Objective
Use the normalized expression data from A1 and rank the genes according to differential expression. Perform a thresholded over-representation analysis and highlight the dominant themes in the top set of genes.

# Duration
* Estimated Duration: 10 hours
* Actual Duration:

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
9. Make sure all the figures have proper heading, labels, and a detailed figure legend. 


# Results

# Conclusion and Outlook

# References