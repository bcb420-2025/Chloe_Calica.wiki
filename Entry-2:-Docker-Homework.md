## Creating Own Docker Image

1. Create your own Docker image built from the course base docker image [bcb420-base-image](https//hub.docker.com/repository/docker/risserlin/bcb420-base-image)
    * was a bit confused at first because on the docker page 
2. Add additional libraries to the image: DESeq2, pheatmap, enrichplot
3. Create a container with your Docker image

## Basic RNotebook

1. Use your image to create a basic RNotebook that does the following:
    * create a 5 by 10 matrix of random integers
    * define column names as cond1, cond2, cond3, cond4, cond5, ctrl1, ctrl2, ctrl3, ctrl4, ctrl5
    * define row names as gene1, gene2, gene3 ...
    * Compute the fold change for each gene.

2. Push your Docker file and your basic RNotebook to your github repo