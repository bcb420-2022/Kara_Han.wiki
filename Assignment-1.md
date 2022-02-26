# Objective
* Write an R Notebook that produces a clean, normalized dataset to be used in the remaining assignments.

# Duration
* Estimated Duration: 10 hour
* Actual Duration:  hour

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

3. Map the Ensembl gene IDs to HGNC symbols.


# Conclusion and Outlook

# References

* Isserlin, R. (2022). Lecture 4 - Data Exploration and Normalization. Quercus. https://q.utoronto.ca/courses/248455/files/19273570?module_item_id=3476594

* Isserlin, R. (2022). Lecture 5 - Data Exploration and Identifier Mapping. Quercus. https://q.utoronto.ca/courses/248455/files/18120883?module_item_id=3463354

* Kikapp. (2013). Find duplicate values in R. https://stackoverflow.com/questions/16905425/find-duplicate-values-in-r.
