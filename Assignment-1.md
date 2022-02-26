# Objective
* Write an R Notebook that produces a clean, normalized dataset to be used in the remaining assignments.


# Duration
* Estimated Duration: 10 hours
* Actual Duration: 10 hours


# Procedure
1. Select an expression dataset from GEO and claim it on the dataset signup page. The requirements are:
* A dataset of native, healthy human cells or tissue.
* Choose an interesting experiment where expression response to the environmental conditions must reflect some biological property (ideally a physiological response of some sort).
* The coverage of the dataset is as complete as possible.
* Choose high-quality experiments where biological replicates are present, mature experimental platforms are used, and the dataset is recent.

2. Clean and normalize the data. The sub-steps are:
* Use the GEOquery Bioconductor package to download the data.
  + Figure out a way to download the dataset only when necessary instead of re-downloading it every time the Notebook is run.
  + The sample code can be found in the RPR-GEO2R learning unit.
* Compute the overview statistics to assess the quality of your data for both control and test conditions.
* Choose a normalization method to normalize your data:
  + Which normalization method did you use? Why?
  + Include plots to demonstrate your pre- and post-normalization data.
* Remove the outliers: if one has well-founded reasons to believe a measurement error has occurred, the measurement should be discarded. 

3. Map the Ensembl gene IDs to HGNC symbols.
* Map rows in the dataset to HGNC gene symbols. 
  + Need to figure out how to handle unmapped rows (e.g. outdated aliases of current symbols or deprecated ORFs).
  + Need to figure out what to do with rows that map to more than one symbol (e.g. the sequenced fragment was not unique, or the microarray spot hybridizes to more than one gene).
  + Need to figure out what to do with multiple rows that map to the same symbol (e.g. splice variants or probes that are designed as internal controls). 
* The final result of your Notebook should be a data frame where all rows have a unique HGNC symbol and the HGNC symbols are used as row names of the data frame.
* Do not upload this data to GitHub.
* If your Notebook does not produce a dataset according to the above specifications, document this in your Notebook and journal.
* Make sure your Notebook contains the complete workflow, is fully commented and contains all essential elements.

4. Interpret and document. Answer the following questions:
* What are the control and test conditions of the dataset?
* Why is the dataset of interest to you?
* Were there expression values that were not unique for specific genes? How did you handle these?
* Were there expression values that could not be mapped to current HUGO symbols?
* How many outliers were removed?
* How did you handle replicates?
* What is the final coverage of your dataset?

5. Hand in the assignment.
* R Notebook
  + Explanations of each step and the code chunks should both be present.
  + Address the questions in the Interpretation section. 
  + Make sure that all additional packages NOT in the base docker image are checked for and installed if needed. 
* Knit your R Notebook to HTML.
  + Submit the HTML Notebook to Quercus.
  + Create a link to the HTML Notebook on the ReadMe of your repository. 
  + Add the link to the Student Wiki. 


# Results
1. Select an expression dataset from GEO.
* GEO Accession Number: GSE166605
* Title: RNA-sequencing analysis of effect of miR-155 overexpression in human CD14+ monocytes
* Link: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE166605)
* Summary: This study investigates two groups, miR-155 and negative control, to understand the effect of miR-155 overexpression in human CD14+ monocytes.

2. Clean and normalize the data.
* A way to download the dataset only when necessary instead of re-downloading it every time the Notebook is run is to check whether the directory containing the GEO data is present: if not, extract it from GEO.
* Removed genes with low counts: filtered out genes that have less than one read per million (CPM) in n of the samples, where n is the size of the smallest group of replicates. For my dataset, there are 5 samples in each group (miR-155 and negative control), so we set n=5. This also largely solved the duplicated gene issues. 
* Next, I examined the data pre- and post-normalization. The box plots reflected the effect of normalization: the medians of each sample are adjusted and now fit the median line better. The density plots look almost exactly the same, but for both box and density plots, the post-normalization plot distributes in the same intervals with the same density center as the pre-normalization plot, suggesting correct use of normalization in this case.

3. Map the Ensembl gene IDs to HGNC symbols.
* The mapping resulted in a total of 13004 rows with only 13003 unique Ensembl gene IDs, suggesting that two rows have the same Ensembl ID. After examination, I found that the ID ENSG0000027608 got mapped to two different HGNC symbols: CCL3L3 and CCL3L1. To verify whether this is correct, I looked up the two gene symbols and found that CCL3L3 has ID ENSG00000276085.1, while CCL3L1 has ID ENSG00000277336.2. It seems like there might be a slight problem with mapping the gene symbols, possibly
an Ensembl version update issue. Therefore, I removed the row containing CCL3L1 and verified that the Ensembl IDs are unique to the HGNC symbols.
* There are 25 out of 13003 genes that are missing HGNC symbols. This makes up only ~0.1% of the dataset, so I've decided to leave them as NAs for now and will refer back to the original data for genes if needed in the future.

4. Interpret and document: The answers are documented in the R Notebook.

5. Hand in the assignment.

* Submitted my HTML notebook to Quercus.
* Created a link to my HTML notebook on the readme of my repository.
* Added the link to the student wiki.


# Conclusion and Outlook

The process of data cleaning took a lot longer than I anticipated. It involves many other sub-processes such as figuring out which normalization method to use and verification of the methods we use and the results we get. We can't simply make a decision 'just because' - it further impacts the rest of the analysis and even the entire project. So it's important to make strategic decisions along the way with a lot of thinking, researching and analysis. I also realized the importance of documenting your work as you do the analysis. I would be very confused if I didn't make any comments or document why I made one decision rather than the other. 

I am looking forward to conducting differential expression analysis for Assignment 2 to learn more about the dataset and compare it to the original author's results. For Assignment 2, I want to learn about the steps involved in differential expression analysis and how to interpret the results and use them in Assignment 3 and future work. 


# References

* Isserlin, R. (2022). Lecture 4 - Data Exploration and Normalization. Quercus. https://q.utoronto.ca/courses/248455/files/19273570?module_item_id=3476594

* Isserlin, R. (2022). Lecture 5 - Data Exploration and Identifier Mapping. Quercus. https://q.utoronto.ca/courses/248455/files/18120883?module_item_id=3463354

* Kikapp. (2013). Find duplicate values in R. https://stackoverflow.com/questions/16905425/find-duplicate-values-in-r.
