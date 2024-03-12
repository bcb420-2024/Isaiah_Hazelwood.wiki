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
* I performed a demo gene set enrichment analysis on G:Profiler. For more relevant information on this process, see [the associated journal entry](https://github.com/bcb420-2024/Isaiah_Hazelwood/wiki/Using-G:Profiler).
* I copied the code from Assignment 1 to generate the preprocessed and normalized count data. In doing so, I discovered Assignment 1 had an error where some mappings to HUGO gene IDs mapped to the empty string. I modified the code to remove those mappings from the gene list. 

## Differential Expression
* I generated an MDS plot of expression by sample. The experimental conditions grouped together, so I used those as groups during differential expression. The DMSO control and inactive KMI169 groups clustered close to each other, which suggests there is minimal changes in gene expression between them. 
* I performed differential expression using edgeR. I compared the KMI169 group against the DMSO control and the inactive KMI169 group against the DMSO control. Using the default significance level 0.05 (also used in the paper), there are 7601 DEGs (differentially expressed genes) in the KMI169 group but only 1 DEG in the inactive KMI169 group. This reflects the MDS plot. Further analysis will include only the KMI169 group.
* I visualized differential expression for both groups using a Volcano plot. I created heatmaps showing the top 500 differentially expressed transcripts in the KMI169 group, as showing all 7601 significant transcripts is impractical.

## Thresholded Over-Representation Analysis
* I downloaded the latest version (v12) of the Pathway Commons archive in GMT form with HUGO gene IDs.
* I used the gprofiler2 R package to query my significant genes against the Pathway Commons gene sets. I repeated with the overexpressed significant genes and underexpressed significant genes. 
* I chose a 0.01 significance level, as many gene sets are being returned as significant.
* The gene sets derived from the whole gene list is much smaller than the gene sets from the overexpressed and underexpressed gene lists. Future analysis will use the former.

## Interpretation
* The significant gene sets largely overlap with past publication claims that KMI169 affects cell cycle processes and is linked to processes involved in cancer.
* The significant gene sets additionally identify RNA processing genes absent in past literature. These likely relate to KTM9's role in histone methylation.
* The overexpressed gene sets are not related to cell cycle processes and are absent in past literature. Possible point for future examination.
* Compiling the notebook was hindered by Ensembl requests timing out. There does not appear to be a method to increase the timeout delay, so waiting and trying again is the best option.