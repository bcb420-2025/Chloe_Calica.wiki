**Objective:** Document my process in completing Assignment 2 with the main goal of taking the normalized expression data created in Assignment 1 and ranking the genes according to differential expression.

**Expected time:** 20 hours

**Actual time:** (03/09 - 2.5 hr, 7-fwd)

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