**Objective:** To go through Assignment 1
* (W4) Datset Exploration: To further learn about the dataset I've chosen by going through its associated publication.
* (W5) Normalization:

**Estimated Time:** 8 hrs
**Actual Time:** Feb 9 (10:20 pm - )

# Dataset Exploration
I initially just made this journal for dataset exploration then I remembered I needed a journal for the entire assignment 1, so I decided that they will all just be combined in this entry.

## Dataset Overview
|Parameter| Information |
|-----------|--------------|
| **GEO ID** | [GSE194294](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE194294) |
| **Dataset Name** | Genome-wide transcriptome analysis of human cell models exposed to Borrelia burgdorferi |
| **Publication** | Berthold A, Lloyd VK. Changes in the Transcriptome and Long Non-Coding RNAs but Not the Methylome Occur in Human Cells Exposed to Borrelia burgdorferi. Genes (Basel) 2024 Aug 1;15(8). PMID: [39202370](https://www.ncbi.nlm.nih.gov/pubmed/39202370) | 

### **Summary**
- This study examines how exposure to _Borrelia burgdorferi_, the bacterium responsible for Lyme disease, afffects gene expression and DNA methylation in human cells. 
- Samples from two cell lines: HUVEC (human umbilical vein endothelial cells) and HEK-931 (human embryonic kidney cells), are exposed to _Borrelia burgdorferi_ strain B31.  
- Total of 12 samples: one control and one condition for each cell line with three replicates each. 
- Authors investigate difference between the cell lines before and after exposure then a 72-hour period which allows for epigenetic responses to occur in the human cells.

### General Experiment Design
![image](https://github.com/user-attachments/assets/d631878f-8744-408a-b0a4-81a32a026054)

**Experimental workflow for human cell models exposed to B. burgdorferi B31.** HUVECs and HEK-293 cells were exposed to B. burgdorferi B31 for 72 h. RNA and DNA were extracted and subjected to library preparation for next-generation sequencing (RNA-seq and enzymatic methyl-seq). Genome-wide epigenomic and transcriptomic data were used for functional enrichment analysis.

_Obtained from Figure 1 of the original publication ([Berthold & Lloyd, 2024](https://www.ncbi.nlm.nih.gov/pubmed/39202370))_

## Dataset Exploration Code
* Followed along `Get our Dataset` lecture and coded [DataExploration.Rmd](https://github.com/bcb420-2025/Chloe_Calica/blob/main/A1/DataExploration.Rmd)
 * Decided not to put code snippets here because it's going to be in my repository anyway and it will just clutter the entries.
 * I didn't encounter any major issues while running through the code and any observations about the data are included as RMarkdown text in the report.
* Learned functions from the package `GEOQuery` on how to  access more information about my dataset.
* Obtained the raw counts of my data and created a table for the samples and their annotations.
* Also learned to use inline R expressions in RMarkdown as well as the use of `kable()` from `knitr` to properly display dataframes as tables in the html file.



