**Objective:** Document my process in completing Assignment 3 with the main goal of taking the ranked genes in Assignment 2 and performing pathway and network analysis.

**Expected Time:** 20 hours

**Actual Time:** (04/02 - 1hr)

**Aside:** To whoever is reading this, I know I did it late again please forgive me 🥹. Senioritis has kicked in yet again. I promised not to be late this time because I did submit A2 late as well, but I should have known better not to keep my hopes up. I think I can push through this assignment though and not to worry, all my assignments in all other courses are late as well so no selectivity there 😅. If one is late, everthing is late, at least I still submitted it. I still don't know if anyone is reading this but if this is inappropriate, I apologize loool. I keep ending up treating it as an actual journal albeit not scientific or professional but still related to the project regardless. Welp, thanks for listening, lez get to work.

## Feedback From Assignment 2
I surprisingly did well in the previous assignment despite submitting late. Shoutout to Professor Isserlin who was nice enough to give me an extension. (Thanks a ton!). Will not beg for an extension on this assignment. I deserve the deduction after all, but I will try to get the bonus points at least: "If GSEA and Cytoscape and EM performed on the fly then you can get up to 4 bonus marks on the assignment."

No outstanding comments to be addressed form Assignment 2. Will do the same as I did by adding specific figure captions, justifications for methods used, and adding text explanations before each code output.

## Introduction
* Started the assignment by creating a summary of assignment 1 and 2 though with more detail on the second one.
* I wasn't sure if I should follow the knitr_child example or just add a link to the assignments. Will test how it looks first and if it looks fine i.e. not long enough then I'll maybe use it. If it's too bulky though might just opt to use the link so it doesnt clutter the report.
  * Yeah it ended up adding the whole assignment which isn't really that nice since the document would be too long.
  * would just include a link to the html file in github


* Keep forgetting to add the docker command here for easy reference
```
docker run -e PASSWORD=changeit --rm -v ${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2025
```

## Non-thresholded GSEA

### Obtaining Ranked Gene List
* Obtained the QLF Hits dataframe from A2 then performed all processing in A3 to create the rank file.
* Referred to GSEA Lecture on how to create the rankings. 
* Searched about how the `.rnk` file is formatted and its basically just two columns with the gene and the ranking so created that file using `write.table`

### Running GSEA
* When I was getting the GMT file using the code from the Bader lab, I kept running into an error saying that "No such file or directory" exists. Turns out, I just wrote the output dir wrong. Instead of `gseaOutput`, I wrote `/gseaOutput`. After I fixed this, I was able to download the gmt file with no problems and i also changed all other variables using directory file names.
* 