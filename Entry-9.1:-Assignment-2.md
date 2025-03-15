**Objective:** Document my process in completing Assignment 2 with the main goal of taking the normalized expression data created in Assignment 1 and ranking the genes according to differential expression.

**Expected time:** 20 hours

**Actual time:** 03/09 - 4.5 hrs, 03/10 - 8.5 hrs, 03/11 - 6 hrs, 
* 03/12 - oof late again may as well use the whole day to make penalty worth it @_@
* 03/14 - Welp, had a mini mid-week breakdown so I still haven't submitted (do people actually read this?? not me treating it like a real journal). Anyways, we back on the grind, I promise I will submit it and take the mega L of -7.5% deduction. Lezzgo boys!

## Feedback from Assignment 1
I noted down what I forgot to do in A1 so that I may remeber to include them when doing A2.
1. **Figure captions could be more specific.** Should be detailed enough that you'd understand the figure on its own, without the rest of the report. 
    - Make the captions more explicit, referencing the data directly instead of just saying "data."
    - Include figure captions for all figures generated.
2. **Missing justification for normalization method used**
    - Mention this in the introduction
    - For other analysis done in A2, include justifications of why we do them in the first place, making sure to explain all the process involved
3. **Some sections felt like they were just blocks of code or output or tables.** There should be text explaining each part (what you did, what you saw, what it means, etc.). 
    - Make sure that everytime there is a header, there is some text before just showing a code block.
    - Don't just display the code output, make sure to have something introducing it beforehand explaining what it is, what I observed, or what its interpretation is in the context of the analysis.

## Introduction
* Started the assignment by creating a summary of assignment #1, going over the dataset and what normalization methods were done.
* Instructions said to assume that the person reading hasn't read Assignment 1 so I tried to make it very specific and including as much information as possible without making this section lengthy.
* Also included some stats, like the number of genes before and after normalization, and also the number after mapping.

## Saving data from A1
I wasn't sure which data, aside from the normalized dataset, was needed from A1 so as I went through A2, I saved necessary data from A1 through the save() function. To do this, I run all of my A1 code to regenerate all the objects in my Environment, then using the console, I entered `save(obj_name, file = "obj_name.RData")` to save a copy of the object in a folder inside my A2 directory. In order to load this data in my A2 Rmd file, I hust used the load() function e.g. `load("obj_name.RData")`.

## Differential Expression
### Model Design and QLFTest
I followed the code template from class, but then I got confused with which factors I should put for the model.matrix and when creating a DGEList. In Assignment 1, I created the DGEList with the group parameter as the treatment, so I thought to keep this. I also created a model.matrix in A1 with treatment as the main factor followed by cell line. When I used this as the parameters and run `glmQLFTest`, I ended up getting zeroes for both the p-value and FDR which indicated that something is wrong. So, I tried different combinations for the parameters, thinking that I may have just messed up with which factors I chose. However, this did not change the results and I still got zeroes for both p-val and FDR. 

I then looked over my data and code, realizing that it is at this part that I should have separated the samples by cell lines before performing the differential expression. I noted this down when looking at the MDS plots but wasn't sure when exactly I should treat them separately. I then subsetted both the matrix and the factors by cell lines then used treatment as the parameter in DGEList and model.matrix. With this realization, I thought that the problem would have been fixed, however, I stil got 0 for the p-value and surprisingly a 0.0e+00 for FDR. 

Since the FDR changed to scientific notation, I thought that it was being calculated, though it may have been too small to be displayed (I was using `kable` at this time). I tried to print the raw matrix (without any formatting) and saw that there was some values that are indeed extremely small e.g. e+17. From this I concluded, that I was getting values for the p-value and FDR, but it was not displayed properly due to the rounding in `kable`. Thus, after confirming that there were values present, I modified my `kable` code to include `digits=15` so that the numbers will be properly displayed.

### DE Genes Threshold
When I first tried to count all the genes that had a significant p-value, I got 16620, which is the same number of genes in the normalized matrix. This was surprising because it's highly unlikely that all genes are significant given that the threshold is 0.05. I examined the table of hits more closely, sorted by increasing p-value and saw that the p-values were 1, meaning that the issue is likely to my code. I then realized, that I forgot to include the `which` keyword in my code which prevented proper evaluation of the condition I specified. Therefore, the corrected code is: 
```
hek293_pval <- length(which(qlf_hits_hek293$table$PValue < 0.05))
hek293_fdr <- length(which(qlf_hits_hek293$table$FDR < 0.05))
```
With this correction, I got 1568 genes for the significant p-vals and 146 genes for the significant FDR, a much better result than the first time around.

### Plots
Since I'm essentially analyzing two datasets by separating cell lines, I thought that it would be wise to create functions for all the plots that I would be needing. The W8 lectures went over the creation of heatmaps, but it did not go over how to create MA plots or volcano plots so I searched online how to do them. I found this [edgeR workflow](https://research.stowers.org/cws/CompGenomics/Projects/edgeR.html#org2532613) which basically goes over how to create an MA and volcano plot using the table we get from QLFtest. They use exactTest in the resource, but the results table of the two methods have the same column variables so we can follow how they generate the plots.

* MA Plot - actually discovered that edgeR has a builtin MA plot function called `plotMD()` so I just used that instead. Though the plot from [edgeR workflow](https://research.stowers.org/cws/CompGenomics/Projects/edgeR.html#org2532613) is similar just not highlighted with which genes are significant or not. They do provide some code to do it but since edgeR already has it convenient, there is no need to look at it further.

* Volcano plot - upon further searching on the web, I saw this other [resource](https://morphoscape.wordpress.com/2022/08/09/downstream-bioinformatics-analysis-of-omics-data-with-edger/) that also used edgeR for their analysis. I found their code easier to understand than the previous resource so I adapted their code to make my volcano plots.

Since I'm creating two separate plots for my cell lines, I also used a variety of packages to help me format my plots into one figure. I found it redundant to be having the same figure caption for each figure with the only difference being the cell line lable, so I thought this would be a better way to present them in the report. Here are the packages I used:
* MA plot - from **baseR**: `par(mfrow = c(1, 2))` before creating the plots and `par(mfrow = c(1, 1))` to reset the plot formatting
* Volcano plot - from **gridExtra**: `grid.arrange(hek293_volcPlot, huvec_volcPlot, ncol = 2)`. Cannot use `par` here since I used `ggplot` to generate the plot instead of the base R plotting package.
* Heatmap - `grid.grabExpr` and `grid.arrange` from **gridExtra**. Compared to the MA plots, the ComplexHeatmap plot consists of multiple parts so I first needed to grab the objects (grob) through `grid.grabExpr` before plotting them in the grid.

## Thresholded ORA
I watched the lecture on ORA and then followed along the code at the end of the lecture.

### Lecture Notes
* Gene List Enrichment Analysis (Also ORA)
  * We start with a gene list and a gene set or pathway (from annotation databases).
  * Are any of the genelists statistically overrepresented in our genes?* Two-class design for gene lists
  * Expression Matrix -> Genes Ranked by Differential Statistic -> Selection by Threshold
* Why define a threshold and limit list to this set?
  * Strongest signal may be the most important.
  * Strongest signal is the easiest way or best place to start
* **Thresholded List** - genes with p-value < threshold
  * Are there genese sets that are enriched/over-represented or depleted/under-represented in my list?
  * Stats: fisher exact test, hypergeometric test
  * Ex: DAVID (outdated annotations), g:profiler (updated regularly, can upload own annotations), ErichR (have their own sets), GREAT (methylation data)
* **Non-thresholded List** - ranked gene list
  * Are there any gene sets that are ranked surprisingly high or low in ranked list? Kind of the same question as thresholded but uses a different statistics
  * No requirement for a threshold, but an enrichment score.
  * Stats: KS test, linear models
  * Ex: GSEA, GSVA (Gene Set Variation Analysis), fGSEA
* **Fisher's Exact Test** (also hypergeometric)
  * evaluates the significance of the association between two categorical variables. In this case, whether genes in a specific functional category appear more frequently in the differentially expressed gene (DEG) list than expected by chance.
  * Null Hypothesis: The genes in the category are not enriched in the DEG list (i.e., their presence is due to random chance).
  * Alternative Hypothesis: The genes in the category are significantly enriched in the DEG list.

## Creating Gene Lists
I did the code at the end of the ORA lecture, but I realized that I didn't really need it at the report since I can just pass the gene names as vectors so I don't need to open the text files. I moved my code into this notebook, but I did not realize that I haven't saved the notebook so I lost my code now. I would recreate it but I don't have time now so I will do so once I've completed A2. I have saved the text files though and they are stored in my A2 git repo.

## Selecting Annotation Sources
Initially, I wanted to do 5 of the annotation resources. I ended up only keeping GO:BP and Reactome for my report, but the other three I considered are the following:

* **GO Molecular Function** (BioMart release, 2024-10-27) - captures specific molecular activities such as receptor binding and host defense mechanisms
* **KEGG** (KEGG FTP, 2024-01-22) - strong in pathway mapping, including metabolic and disease-specific pathways
* **WikiPathways** (2025-01-10) - useful for capturing emerging insights related to immune response

When I did the first set of my analysis with all the sources mentioned above, I found that it was always GO:BP and Reactome that had the most statistically significant as well as "seemingly" relevant annotations. For example, when I performed ORA for the HUVEC combined gene data set, I got the following results which made me reconsider whether I should omit these annotation sources.

* **GO Molecular Function**: the top molecular functions mentioned are a bit general like __ . Since I wanted to focus more on the pathways affected rather than by what mechanisms the bacteria infects the cell, I decided it is better not to include this resource. However, if I did decide to look at the specific molecular interactions between the bacterial and HUVEC cells, GO:MF would be an important source to include.
* **KEGG**: the top annotations for this gene set from KEGG included many infectious diseases such as ___ that are likely included because they all invoke the immune response against pathogens but do not really connect much to _B. burgdorferi_ or lyme disease. Due to this reason, I also decided to omit it from the ORA.
* **WikiPathways**: one of the top hits from WP is actually in the top 10 significantly enriched pathway; however, this is a repeated term from Reactome where it scored as the most enriched pathway overall. Looking at the other annotations from WP, we see similar results with Reactome and we also see specific disease pathways like those seen in KEGG which again do not relate much to _B. burgdorferi_ or lyme disease other than the fact that they are pathogen-related diseases. Thus, I also decide to omit it from the list.

## Discussion: HEK293
When I was comparing my FDR-corrected gene set to that of the original publication's DE genes, I saw that there was a typo (or maybe an alternative naming convention?) on one of the genes. In my list, I had it as "TGFB*I*"  while they had it as "TGFB*1*". Upon further search online, I found out that they are actually distinct genes so to confirm which one is correct, I looked back at the ENSEMBL ids. Indeed, I found that they were two different genes as they came from differnt transcripts. Although their names are almost the same, they have different functional impacts. [TGFB1](https://medlineplus.gov/genetics/gene/tgfb1/) is involved in proliferation, differentiation, apoptosis and most relevantly inflammatory processes in the immune system. On the other hand, [TGFBI](https://medlineplus.gov/genetics/gene/tgfbi/) is secreted from the cells and becomes part of the extracellular matrix where it helps in cell adhesion and movement. As such, possible discrepancies on why we got different results are discussed further on my report.

The authors also used a different method for finding their annotations. Although we both used Reactome, they used the [Reactome database](https://reactome.org/PathwayBrowser/#/) directly and not through gprofiler2. I tried to replicate their results (since I only had to plug in a list of genes in the website), and I was able to get the results they mentioned in their study. This means that the eventhough the reactome verision i n gprofiler2 is up to date, their may be differences in how they handle inputs? leading to different annotations returned.

Result using our gene list:
![image](https://github.com/user-attachments/assets/f0b9b944-e202-404e-9ed1-b4d2f8132a10)

Result using author gene list:
Page 1/4
![image](https://github.com/user-attachments/assets/1a0b9fd1-19e6-4c79-b7e0-a32493722f6c)
Page2/4
![image](https://github.com/user-attachments/assets/c5334143-217e-4093-9e1a-8b188307074c)

* Pre-Notch Processing in Glogi was found in second page (sorted by p-val). WAsa no surprise I didnt get it in my list because this term was only associated with one gene and this gene was not on my list. What is surprising was that it was significant since it only belonged to one gene.


## Discussion: HUVEC
Below shows figure summary from original publication of similar/different genes found among the datasets as well as publications they looked at:
https://www.ncbi.nlm.nih.gov/corecgi/tileshop/tileshop.fcgi?p=PMC3&id=40546&s=194&r=1&c=1

They mentioned 69 DE genes in their list, but they don't really show this list explicitly so I guess I have to look at this figure to get all of them, but its kind of hard since I also have like 74 genes to look and compare.
