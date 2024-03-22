# Objective: Demo using GSEA for gene enrichment analysis

## Preparing to use GSEA
* I viewed and took paper notes on the week 10 video on GSEA.
* I viewed the tutorial on how to run GSEA and how to run GSEA in R. 
* As I do not wish to install GSEA locally, I attempted to use the [provided Docker container with GSEA](https://hub.docker.com/r/risserlin/workshop_base_image). Unfortunately, it does not match my host platform (`linux/amd64` v `linux/arm64/v8`) so failed to run.
* I attempted to repeat this using the [other provided Docker container with GSEA](https://hub.docker.com/r/risserlin/em_base_image) but encountered the same problem.
* Ultimately, I decided to [install GSEA locally](https://www.gsea-msigdb.org/gsea/downloads.jsp). However, immediately after the application opened and displayed the startup screen, it would immediately crash. A search reveals this is a known bug on M1 macs, but can solved by installing Rosetta to build x64 executables on M1.
* After restarting my computer and installing the latest Apple OS update, GSEA was able to launch successfully.

## Using GSEA
* I loaded the `.rnk` gene list and `.gmt` gene set into GSEA.
* I clicked "Run GSEAPreranked" and set the ranked list to the gene list file, gene sets database to the gene set file, "No_Collapse" (as no chip was specified), max size 200, and min size 15. All other options were left as default (including permutations, which was unspecified in the tutorial).

## GSEA Results
**Explain the reasons for using each of the above parameters.**
The maximum and minimum size specifies the gene sets to consider in enrichment analysis. Large gene sets are generally very unspecific biologically, so should not be considered for simpler interpretation. Small gene sets may appear significantly expressed due to their small number of genes being differentially expressed, which creates false signals. 

To identify differentially expressed gene sets, GSEA randomly permutes the gene list to develop an idea of random expression patterns. The permutation number specifies how many times the gene set should be randomly permuted for this control. A larger number causes more computation but decreases the p-values for gene sets which deviate from the control values.

**What is the top gene set returned for the Mesenchymal sub type? What is its pvalue, ES, NES and FDR associated with it? How many genes in its leading edge? What is the top gene associated with this geneset?**

The top gene set for the mesenchymal subtype (positive) is "HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION." It has p-value below 0.000, enrichment score 0.864, normalized enrichment score 2.536, and FDR value below 0.000. Its leading edge contains 82 genes, and the top associated gene is FBN1.

**What is the top gene set returned for the Immunoreactive subtype?**

The top gene set for the immunoreactive subtype (negative) is "HALLMARK_INTERFERON_ALPHA_RESPONSE." It has p-value below 0.000, enrichment score -0.857, normalized enrichment score -2.931, and FDR value below 0.000. Its leading edge contains 58 genes, and the top associated gene is GBP4.

