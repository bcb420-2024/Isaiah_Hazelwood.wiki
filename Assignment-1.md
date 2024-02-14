# Objective: Select a gene expression dataset and perform preprocessing as described in Assignment 1
See the Assignment 1 report for more information on the analysis performed.

## Finding a gene expression dataset
* I watched the lecture videos about selecting a dataset and took paper notes on their content. The important items are:
  * Expression data can be collected using microarrays, bulk RNASeq, and single-cell RNASeq. The first only identifies expression of genes with matching designed probes, the second measures expression of all genes in a collection of many cells, and the third measures expression of all genes in each cell individually. RNASeq data is preferred here, as it contains enough data to perform analysis but not too much data where analysis becomes computationally infeasible. 
  * GEO is a database of the results from many experimental RNASeq experiments. It contains many types of experiment records, so filter results to within the last 4 years, containing a supplementary txt file, containing data on humans, collected using expression by high throughput sequencing, and containing more than a minimum number of samples (generally 6). Read the publication associated with each dataset for more information.
* I chose prostate cancer as a topic of interest, so searched GEO for that term and applied the filters as described. After examining several dataset and reading their papers, I chose the dataset for [Structure-guided design of a selective inhibitor of the methyltransferase KMT9 with cellular activity](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE235595). This paper examines a designed inhibitor of lysine methyltransferase 9 (KMT9) as a treatment to stop tumor cell division. It has 9 samples of RNASeq data from pancreatic cancer cells across three conditions (control, KMT9 inhibitor, non-functional KMT9 inhibitor control). In addition to the good number of samples and clear dataset labelling, it relates to my other interest in structure-based drug design.
* From this dataset, I hope to replicate the analysis performed in the publication and further identify any possibly detrimental side-effects of the KMT9 inhibitor. While the paper shows the cells treated with KMT9 inhibitors had decreased expression of genes with a role in cell division, I want to determine if it also affects expression of unrelated genes which might limit its treatment usage.

## Preprocessing the dataset
* I watched the lecture videos about processing the data and mapping identifiers in R, and took paper notes on their content.
* Began writing the report by describing the dataset. Used `GEOquery` to access metadata, which was rendered within the report as part of a paragraph.
* Data is split between two files, `GSE235595_KI169Ctrl_counts_edgeR.txt.gz` and `GSE235595_KI169_counts_edgeR.txt.gz`. Performed sanity checks that both files contain the same transcripts, then merged them.
* Quick analysis of data indicated no outliers, so no outliers were removed.

## Mapping the Dataset
* Used biomaRt to map IDs from RefSeq to HGNC. Early runs found multiple matches per RefSeq ID, but this disappeared in later runs. Multiple RefSeq IDs mapped to each HGNC, and chose to keep this to analyze alternative splicing in later assignments. Output uses RefSeq as row names, rather than HGNC.

## Normalizing the Dataset
* Normalized using edgeR. Filtering caused the dataset means to become very similar, where normalization changes some values but not enough to be visualized. I was slightly worried the data was already normalized and processed, but providing counts as integers and the large number of not expressed genes indicates that is not the case. Still, the data being already normalized may be due to being lab experiments, but that extent of conformity is very odd.
* Saved normalized data to local computer. It covers 20098 transcripts corresponding to 11378 HUGO genes.

## Overview
* The dataset provides fold-changes and p-values for the transcripts, which will make replicating the paper's findings very easy.
* I should look into easy ways to identify when multiple transcripts are biologically significant or not, to assist in future analysis.
* During code development, some resources would time out. Having a local copy of data assists greatly there, so the RMarkdown can still compile.