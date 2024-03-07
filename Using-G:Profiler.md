# Objective: Demo using G:Profiler for Gene Enrichment Analysis

## Preparing to use G:Profiler
* I viewed and took paper notes on the week 9 video to record the background for gene enrichment analysis and specific characteristics of G:Profiler.
* I viewed the Bader lab tutorial on using G:Profiler. The UI appears relatively easy to navigate.

## Using G:Profiler
* I accessed [G:Profiler](https://biit.cs.ut.ee/gprofiler/gost) on March 7 2024.
* I copied the list of genes from GitHub and copied it into the G:Profiler query field (without downloading the file).
* Under Advanced options, I set significance threshold to "Benjamini-Hochberg FDR." Under Data sources, I ticked only the boxes for "GO biological process," "Reactome," and "WikiPathways." I left all other options as their defaults.
* I used the default Ensembl ID for genes with ambiguous mappings.

## G:Profiler Results
**What is the top term returned in each data source?**

The top GO: biological process term is immune system process (GO:0002376). The top Reactome term is Immune System (REAC:R-HSA-168256). The top WikiPathways term is TYROBP causal network in microglia (WP:WP3945).

**How many genes are in each of the above genesets returned?**

The GO term contains 2776 genes. The Reactome ter contains 2052 genes. The WikiPathways term contains 60 genes.

**How many genes from our query are found in the above genesets?**

Our genelist contains 287 genes in the GO term, 218 genes in the Reactome term, and 27 genes in the WikiPathways term.

**Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?**

Restricting the genesets to between 5 and 200 genes significantly changes the list of top terms in all three datasets. It causes the top GO term to be antigen processing and presentation (GO:0019882, contains 115 total genes and 42 genes from our genelist) and the top Reactome term to be Immunoregulatory interactions between a lymphoid and non-lymphoid cell (REAC:R-HSA-198933, contains 181 total genes and 46 enes from our genelist). The top WikiPathways term already meets the size limit so is unchanged, but the following WikiPathways top gene sets change.

**Which of the 4 ovarian cancer expression subtypes do you think this list represents?**

I think this gene list represents an immunoreactive ovarian cancer, because the top GO and Reactome terms generally relate to immune factors such as antigens, T-cells, interferons, and leukocytes.

**The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?**

Querying TFEC alone and returning all results finds it is annotated with GO terms for heat response and transcription (including RNA metabolism) but not annotated in other datasets. In the top 100 terms in the geneset query, it is included in response to stimulus (GO:0050896), response to stress (GO:0006950), cellular response to stimulus (GO:0051716), and positive regulation of biological process (GO:0048518).