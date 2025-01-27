**Objective:** Outline my process of obtaining a dataset to be used for Assignment #1

**Estimated Time:** 1 hour

**Actual Time:** 1 hr 45 mins (Took longer because I had to read the papers and look at the dataset carefully)

<br>
<u> Background</u>: I have worked with some single-cell RNAseq datasets before though not exclusively human. The analysis I did either is of a completely different matter so it would be exciting to learn how to manually process RNAseq datasets. In terms of the types of datasets that I want to look at, I will likely choose something that is not cancer-specific because I feel like cancer is something very big in the RNAseq world and so, I want to look at other datasets that may involve investigating uncommon conditions. I decided to search for Lyme Disease as I have previously worked with it. Surprisingly, there are some datasets available and so I chose this as a starting pount.

## Selection Process

1. Navigated to the [GEO](https://www.ncbi.nlm.nih.gov/geo/) website. 
2. Broad search for the term `Lyme Disease`.
3. Added the following filters to narrow down search:
    * Organism: `Homo Sapiens`
    * Publication Year: `From 2020/01/01` so at least 5 years ago
    * Study Type: `Expression profiling by high througput sequencing`
    * **At this point, only ten entries were left and so, I looked at the available ones further eliminating them if they are single-cell as opposed to bulk RNAseq and whether or not they have a publication listed.**
4. Only two dataset were left after the previous filtering step:
    * [Genome-wide transcriptome analysis of human cell models exposed to Borrelia burgdorferi](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE194294)
      * **Accession**: [GSE194294](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE194294)
      * **Samples**: human primary cell line (HUVEC) and an immortalized cell line (HEK-293) exposed to Borrelia burgdorferi strain B31
      * **Number of Samples**: 12
      * **Type of Data**: Raw counts
    * [Changes in gene expression of human monocyte derived dendritic cells exposed to live Borrelia burdgorferi or LTA](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE211551)
      * **Accession**: [GSE211551](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE211551)
      * **Samples**: monocyte-derived dendritic cells from healthy donors cultured with live Borrelia burdgorferi (2 strains) or stimulated with LTA
      * **Number of Samples**: 91
      * **Type of Data**: Normalized

## Final Dataset
* I decided to go with the first dataset mentioned above ([GSE194294](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE194294)) pending approval from Profeswor Isserlin.
* I chose this one because its size is more manageable (12 vs. 91) and the data is in the form of raw counts as opposed to the other one which was normalized.
* I do prefer the other dataset's sample because it was from human samples rather than cell lines. It was also more specific to dendritic cells. However, there are way too many samples and I'm afraid that I may not be able to process all of them at once since the data is all stored in one file and not separated per condition.