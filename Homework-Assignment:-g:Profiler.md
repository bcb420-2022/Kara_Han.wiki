# Objective
* Use the provided gene list as the query set and run a g:Profiler enrichment analysis with the following parameters:
  * Data sources: Reactome, GO biological process, and Wiki pathways
  * Multiple hypothesis testing: Benjamini hochberg


# Duration
* Estimated Duration: 1 hour
* Actual Duration: 1 hour

# Procedure
1. Set the required settings (see below):
<img width="851" alt="image" src="https://user-images.githubusercontent.com/92458614/157363130-9167078e-afe5-4f5a-8e50-c1d00d6a60d2.png">

2. Run the query. 
3. Change g:Profiler settings to limit the size of the returned genesets for Q4. Make sure the returned genesets are between 5 and 200 genes in size.
4. Download the csv files for both ranges (2 ~ 10000 and 5 ~ 200), filter for the TFEC gene, and check its occurrences.

# Results
1. What is the top term returned in each data source?

* GO biological process: immune system process
* Reactome: immune system
* Wiki pathways: TYROBP causal network in microglia

2. How many genes are in each of the above genesets returned?

* GO biological process: immune system process (2748 genes)
* Reactome: immune system (2041 genes)
* Wiki pathways: TYROBP causal network in microglia (63 genes)

3. How many genes from our query are found in the above genesets?

* GO biological process: immune system process (287 genes)
* Reactome: immune system (218 genes)
* Wiki pathways: TYROBP causal network in microglia (27 genes)

4. Change g:Profiler settings so that you limit the size of the returned genesets. Make sure the returnd genesets are between 5 and 200 genes in size. Did that change the results?

Limiting the size of the returned genesets changed the results for GO:BP and Reactome, but not for Wiki pathways since the previous geneset size was already in the 5~200 genes range:
* GO biological process: antigen processing and presentation (geneset size = 127, 43 genes intersected with our query)
* Reactome: immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell (geneset size = 181, 46 genes intersected with our query)
* Wiki pathways: TYROBP causal network in microglia (geneset size = 63, 27 genes intersected with our query)

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

As mentioned in Lecture 6, the 4 ovarian cancer expression subtypes are: differentiated, immunoreactive, mesenchymal, and proliferative. Verhaak et al. (Verhaak et al., 2013) found that a high number of infiltrating T lymphocytes were identified in the immunoreactive subtype. Since our gene list is enriched in the immune system pathways, I think this list represents the immunoreactive subtype. 

6. Bonus: The top gene returned for this comparison is TFEC (Ensembl gene ID: ENSG00000105967). Is it found annotated in any of the pathways returned by g:Profiler for our query? What terms is it associated with?
* For the original geneset range 2 ~ 10000, TFEC is found annotated in 19 of the pathways returned for our query, including response to stimulus, response to stress, cellular response to stimulus, positive regulation of biological process, and so on. 
* For the 5 ~ 200 geneset range, TFEC is found in none of the pathways returned for our query.

# References
* Verhaak, R. G., Tamayo, P., Yang, J. Y., Hubbard, D., Zhang, H., Creighton, C. J., Fereday, S., Lawrence, M., Carter, S. L., Mermel, C. H., Kostic, A. D., Etemadmoghadam, D., Saksena, G., Cibulskis, K., Duraisamy, S., Levanon, K., Sougnez, C., Tsherniak, A., Gomez, S., Onofrio, R., … Cancer Genome Atlas Research Network (2013). Prognostically relevant gene signatures of high-grade serous ovarian carcinoma. *The Journal of clinical investigation*, 123(1), 517–525. https://doi.org/10.1172/JCI65833