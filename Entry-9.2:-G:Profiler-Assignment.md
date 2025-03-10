**Objective:** Run a [g:profiler](https://biit.cs.ut.ee/gprofiler/gost) enrichment analysis with provided parameters then answer a set of questions about the analysis.

**Estimated Time:** 2 hrs

**Actual Time:** 1 hr (Was easier to do than I expected) 

## Parameters Provided
* **Query Set:** [genelist.txt](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt)
* **Data Sources:** Reactome, Go biological process, and Wiki pathways
* **Multiple hypothesis testing:** Benjamini hochberg

## Assignment Questions

### 1. What is the top term returned in each data source?

|Data Source |Term Name|Term ID |Adjusted P-val|
|------------|---------|------------|---------|
|**GO: BP** | Immune Response | GO:0006955 | 6.737 x 10<sup>-149</sup> |
|**Reactome** | Immune System | REAC:R-HSA-168256 | 5.296 x 10<sup>-79</sup> |
|**Wiki Pathways** | Allograft Rejection| WP:WP2328 | 2.815 x 10<sup>-22</sup> |

### 2. How many genes are in each of the above genesets returned? 
(hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

|Data Source |Term Name|No. of Genes in Geneset|
|------------|---------|------------|
|**GO: BP** | Immune Response | 2008|
|**Reactome** | Immune System | 2079|
|**Wiki Pathways** | Allograft Rejection| 88|

### 3. How many genes from our query are found in the above genesets?
|Data Source |Term Name|No. of Genes from our Query|
|------------|---------|------------|
|**GO: BP** | Immune Response | 258|
|**Reactome** | Immune System | 222|
|**Wiki Pathways** | Allograft Rejection| 32|

### 4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

Yes, adjusting the terms size to be between 5 and 200 changed the results of the top terms for GO:BP and Reactome. The top term for Wiki Pathways remains unchanged because its geneset size was already inside the range we specified (5 < **88** < 200). By adjusting the term size, we got rid of top GO:BP and REactome terms that are located high in the hierarchy (parent term so bigger geneset size).

|Data Source |Term Name|Term ID |Adjusted P-val|
|------------|---------|------------|---------|
|**GO: BP** | Antigen Processing and Presentation | GO:0019882 | 2.594 x 10<sup>-42</sup> |
|**Reactome** | Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell | REAC:R-HSA-198933 | 1.166 x 10<sup>-28</sup> |
|**Wiki Pathways** | Allograft Rejection| WP:WP2328 | 2.815 x 10<sup>-22</sup> |

### 5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

According to the [Cancer Genomic Atlas (TGCA)](https://pmc.ncbi.nlm.nih.gov/articles/PMC3163504/), the four ovarian cancer expression subtypes are _Immunoreactive, Differentiated, Proliferative and Mesenchymal_. Even without further research on what the subtypes mean, I deduce that the gene list given to us represents the **Immunoreactive** subtype since all the the top terms (with and without filtering) are related to the immune system.

### 6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?

I donwloaded the CSV files of the dataset to answer this question. Surprisingly, I did not find TFEC to be annotated in any pathway on the query where we limited the geneset size. However, when I returned the query to the default geneset sizes, I found that TFEC is annotated in GO:BP. A total of 18 terms were found though some are related to each other:
* (cellular [1]) **response to stimulus** [2], 
* **response to stress** [3]
* **positive regulation** of biological [4], cellular [5], biosynthetic [6], macromolecule biosynthetic [7], metabolic [8], and macromolecule metabolic [9] processes
* **negative regulation** of biological [10], cellular [11], metabolic [12], and biosynthetic [13] processes
* **regulation** of gene expression [14], biosynthetic [15], macromolecule biosynthetic [16], metabolic [17] and macromolecule metabolic [18] processes