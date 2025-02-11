**Objective:** To go through Assignment 1
* Datset Exploration: To further learn about the dataset I've chosen by going through its associated publication and exploring how the dataset was generated and from what samples
* Normalization:To clean and normalize the dataset before further analysis

**Estimated Time:** 8 hrs
**Actual Time:** Feb 9 (10:20 pm - 1:20 am), Feb 10 (10:30 am - 12:30 pm; 10:40 pm - 1:40 am), I know I'm a chronic procastinator T_T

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

# Data Cleanup
## Data Type
* From the publication, I determined that the dataset contains raw counts by each gene. The datasets were also conventionally named with `...rawcounts.csv.gz` which further confirms that this is indeed raw count data.
* I confirmed that we were supplied gene level information by looking at the prefix on the row names which started with `ENSG`.

## Initial Data Distributions
* Created boxplots and density plots for the data.
* Converted the plotting code into functions so they can be easily reused in later parts of the report.

## Filtering the Dataset
* The publication also included how they filtered the dataset so I tried to implement it. They said that they filtered out the genes by only keeping those that have "at least more than 1 read in at least 2 samples in one of the groups." 
* At first, I wasn't sure what they meant by "group" but then I realized it must be the conditions each sample was in i.e. the cell line they were from and the treatment they received. So using the following code from lecture, I modified it so that groups are taken into account when filtering.
```
min_num_samples <- 2
data_matrix <- as.matrix(both_cells_data)

keep = rowSums(cpm(data_matrix) >1) > min_num_samples
filtered_data_matrix = data_matrix[keep,]
```
* Before modification, I still ran the code snippet above (omitted from the report) and ended up with 16541 genes from the initial 29531.
* When the groups were taken into account, the number of filtered genes was 16620, so not a lot of difference but I still decided to keep this method of filtering.

# Normalization
## Applying TMM to the dataset
* When creating the DGEList, I wasn't sure what group to put down so I tried both `cell_line` and `treatment` which are the two variables from my sample types.
* After runnning the code twice with a different group parameter, I loked at the normalized counts and saw that they had the exact value so I figured it doesnt matter which one I choose here so I just removed the other one since it is redundant to have two of the same code if the result is the same anyway.
* I decided to keep the one that used `treatment` though.
* I also converted sample_types to a dataframe here because I kept getting errors when I try to access the columns via $. It was initially a matrix so I converted it to a dataframe and then I didn't get any more errors after that.

## Rest of Normalization Section
* I followed the plotting examples given in lecture and didn't really run into any more errors.
* As opposed to the dataset in the lecture though, my dataset seems pretty clean plots - this is why I opted for a more simpler dataset to begin with. Since this workflow is new for me, working with a smaller and manageable dataset allowed me to focus more on learning about the methods rather than overwhelmed in trying to decode the information present in my dataset.

# Identifier Mapping

## Ensembl Biomart Code From Lecture
* Follwed along the codes in lecture as to how I can retrieve HGNC symbols from the Ensembl biomart
* I did not get any errors with my dataset when running through the code.
* Dataset Summary after obtaining HGNC symbols:
  * Number of mapped genes: 16497
  * Initial gene total: 16620
  * Absolute Difference: 123
  * Percent Mapped: 99.25933 %
* About 0.75% of genes was not mapped to a symbol. Since this is very little, I just simply omitted these rows from the data.

## Dataset Processing after Mapping
* After mapping to gene symbols, the dataset was processed to look at those situations where one gene mapped to multiple HGNC symbols or where   different gene ids have been mapped to one hgnc.

### One gene and multiple HGNC
 * Surprinsingly, only one of the genes were mapped to two HGNCs.
 * This gene had ensembl id **ENSG00000280739**.
 * To resolve this issue, this gene was searched on the [HGNC](https://www.genenames.org/]) website to gather more information. 
 * Upon research, one of the given HGNC symbol has been withdrawn while the other one was the aproved version.
 * Therefore, the approved HGNC symbol was retained and the other one was removed from the dataset.
 
### Different genes but one HGNC
 * This section had much more results than the previous one.
   * the empty string ""
   * PINX1
   * GUSBP11
   * POLR2J3
 * The empty string was a bit of a surprise because there were 1092 genes that were mapped to it.
   * Upon further investigation, I realized that this was different from those that were not mapped to anything i.e. returned an NA value. These genes were actually mapped to an existing ensembl id but they did not have an HGNC symbol associated with them or as ensembl called them, they were "novel genes."
   * Since there was a lot of them, I don't think it was wise to omit them, so one solution that I though of was to name them something like "Novel_Gene_1" where the number is sequential to each ensembl id that I had that were mapped to an empty string.
   * I asked on the Piazza Discussion Board just to be safe.
 * As for the other gene ids that has the same HGNC, there were two of them for each HGNC mapped.
   * I searched the Ensembl ids in the [Ensembl](https://useast.ensembl.org/Homo_sapiens/Info/Index?db=core;g=ENSG00000258724;r=8:10725399-10839847;t=ENST00000554914) website and saw that most of them mapped to different transcripts so I just annotated the genes with their transcript numbers.
   * For example PINX1 had two ensembl ids: ENSG00000254093 and ENSG00000258724
     * ENSG00000254093 - 8 transcripts were associated with this gene for PIN1X1
     * ENSG00000258724 - only one transcript, PINX1-209, is associated with this gene so this one was relabelled to the transcript name while the other one was kept unchanged.
   * GUSBP11
     * ENSG00000228315: retained GUSBP11
     * ENSG00000272578: changed to GUSBP11-490
   * POLR2J3
     * ENSG00000168255: changed to POLR2J3-UPK3BL2 which is its NCBI gene
     * ENSG00000285437: retained POLR2J3

