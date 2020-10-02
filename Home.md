Welcome to the NGSViewer wiki!

NGSViewer is an R-Shiny based website for viewing RNA-Seq and microarray data that has been analysed using our [pipeline.](https://github.com/Morriseylab/scripts) 

The input for this website is in the form of a list saved as an RData/RDS object. The list includes -
* Eset with expression, feature and sample information
* Differential expression results from [limma](https://bioconductor.org/packages/release/bioc/manuals/limma/man/limma.pdf)
* GSEA results from camera
* GO results from [topGO](https://bioconductor.org/packages/release/bioc/vignettes/topGO/inst/doc/topGO.pdf) 
* Pathway analysis results from [SPIA](http://bioconductor.org/packages/release/bioc/vignettes/SPIA/inst/doc/SPIA.pdf) and [ReactomePA](http://bioconductor.org/packages/release/bioc/vignettes/ReactomePA/inst/doc/ReactomePA.html).  

NGSViewer reads in this input data object and enables users to view and interact with their data. Apart from accessing the raw data and the analysis results, users can also download several like PCA-plots, volcano plots and heatmaps

### PCA Plot
![1](https://github.com/bapoorva/NGS_test/blob/master/1.png)

### Differential Expression Analysis Results
![2](https://github.com/bapoorva/NGS_test/blob/master/2.png)

### Heatmap
![3](https://github.com/bapoorva/NGS_test/blob/master/3.png)

### Pathway Analysis using ReactomePA
![4](https://github.com/bapoorva/NGS_test/blob/master/4.png)
