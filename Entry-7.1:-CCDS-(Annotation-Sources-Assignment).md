**Objective:** Find an annotation dataset that is not already in the [Student Wiki list](https://github.com/bcb420-2025/Student-wiki/wiki/BCB420--2025-Student-Wiki#user-content-Homework_Assignment__Due_Feb_25_2025) and find out some information about it as outlined in the assignment.

**Estimated Time:** 1 hr
**Actual Time:**

## Selecting an Annotation Source

At the time I did this homework, the following resources were already in the [Student Wiki list](https://github.com/bcb420-2025/Student-wiki/wiki/BCB420--2025-Student-Wiki#user-content-Homework_Assignment__Due_Feb_25_2025):

* Gene Ontology (GO) and Reactome provided by Prof Isserlin
* From classmates: Human Protein Atlas, InterPro, gnomAD, ClinVar, GENCODE, TCGA's Pan-Cancer Atlas, and Refseq

I'm somewhat familiar with the resource [KEGG](https://www.kegg.jp/) and I initially wanted to do this resource, but then I realized the dataset wasn't available for download without subscription, so I decided to look for other reseources. I stumbled upon the CCDS, confirmed it was downloadable, and so I selected this resource.

## CCDS Resource Information

### 1. What sort of data is it? What sort of information does it offer us?

**CCDS** or the Consensus Coding Sequence Project is collaborative effort by EBI, HGNC, MGI, and NCBI to identify a core set of protein coding regions that are consistently annotated and are of high quality.

### 2. When and where was it published? Was it published?
CCDS was created in 2005 to address the issue of discrepancies beteen ENSEMBL and NCBI genome annotation. It is a collaborative effort by EBI (European Bioinformatics Institute)

### 3. Is this annotation set updated regularly or is it a static source?
CCDS datasets are updated whenever there are major updates to the human reference genome. The last update was on October 26, 2022 with the most recent release of GRCh38.p14 (Genome Reference Consortium Human Build 38 patch release 14). Previous release notes and associated reference genomes can be accessed [here](https://www.ncbi.nlm.nih.gov/projects/CCDS/CcdsBrowse.cgi?REQUEST=SHOW_STATISTICS).

### 4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)
* The [main FTP download page](https://ftp.ncbi.nlm.nih.gov/pub/CCDS/) contains links to both the human and mouse datasets, as well as links to previously available versions and a README file explaining the dataset formatting.
* This [link](https://ftp.ncbi.nlm.nih.gov/pub/CCDS/current_human/) to the human datasets contains multiple annotation files which are outlined in the next section.

### 5. How is the data formatted and released? Does it exist in some sort of standard file format?
Following information has been extracted from the README file and links to the current version of the datasets are also included.
* 

### 6. What identifiers are associated with these annotations?
Annotated genes in CCDS have a unique identifier number and version number e.g. CCDS1.1. or CCDS234.1.
