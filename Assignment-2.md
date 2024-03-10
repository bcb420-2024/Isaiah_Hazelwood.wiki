# Objective: Perform differential expression analysis as described in Assignment 2

See the Assignment 2 report for more information on the analysis performed.

## Preparatory Work
* I watched the lecture videos about differential expression and over-representation analysis, taking paper notes about relevant details. The most important ideas are:
  * Limma, edgeR, and DeSeq2 are R packages for differential expression. Among them, edgeR is generally preferred, so I will use it for this analysis.
  * Annotation sources can be exported as GMT files describing all pathways and gene sets, which is often the best input for gene set enrichment analysis tools. 
  * Gene set enrichment analysis can either use a list of up and/or down regulated genes or an ordered list of genes ranked by expression. In our analysis, we will use a list of upregulated genes and a list of downregulated genes.
  * G:profiler is the recommended tool for performing gene set enrichment analysis. It offers uploading datasets to a simple web interface or analysis in R using the R library.
  * Because lots of genes and gene sets are being considered, multiple test correction is required at both steps of the analysis.
* I chose Pathway Commons as my gene annotation dataset. For more relevant information on this choice, see [the associated journal entry](https://github.com/bcb420-2024/Isaiah_Hazelwood/wiki/Annotation-Sources).
* I performed a demo gene set enrichment analysis on G:profiler. For more relevant information on this process, see [the associated journal entry](https://github.com/bcb420-2024/Isaiah_Hazelwood/wiki/Using-G:Profiler).
* I wrote an introduction section which explains the preprocessing performed in Assignment 1.
