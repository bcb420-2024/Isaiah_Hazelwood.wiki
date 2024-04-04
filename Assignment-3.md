# Objective: Perform non-thresholded differential expression analysis as described in Assignment 3

See the Assignment 3 report for more information on the analysis performed.

## Preparatory Work
* I watched all lecture videos about GSEA, non-thresholded differential expression analysis, networks, Cytoscape, and post-analysis. I took paper notes about relevant details. The most important information is:
    * GSEA is a Java-based program for non-thresholded differential expression analysis. It can either be downloaded locally or run in a different R docker environment. 
    * Non-thresholded differential expression analysis involves calculating the frequency of genes in random gene sets and determining significance by comparing this to the actual frequency of genes in gene sets. Increasing the number of random samples increases certainty but increases computation time.
    * Cytoscape is a tool for network visualization and analysis. It is primarily graphics-based, but can be automated in R.
    * The most common way to represent differential expression data using a network is by placing significant gene sets as nodes and edges between them corresponding to shared genes. Node size generally relates to the set's significance and edge thickness generally relates to number of genes.
    * Post analysis examines the overlap of an additional gene set with already-identified significant gene sets to connect a disease, drug, or other function to significant gene sets. It involves adding that set as an additional node shown differently in the network.
    * We can analyze individual pathways in greater depth by connecting the component genes in pathway diagrams. These can either be specially-designed diagrams or customizable networks.
    * We can analyze the genes omitted from the list of significant genes, termed "dark matter." These genes may lack approved annotations but have automated annotations revealing an additional possible affected function, or may not be included in any significant gene set.
* I performed a demo of non-differential expression analysis using GSEA. For more relevant information, see [the associated journal entry](https://github.com/bcb420-2024/Isaiah_Hazelwood/wiki/Using-GSEA).
* I copied the code from Assignments 1 and 2 to create a brief summary as the introduction to Assignment 3. I cut figures from Assignment 1 and 2 to focus on the dataset overview (from the Assignment 2 introduction), the code to preprocess and normalize data (from Assignment 1), the code to perform thresholded differential expression (from Assignment 2), and the conclusions from the thresholded differential expression analysis (from Assignment 2). 

## Non-thresholded Differential Expression Analysis
* As discussed in the GSEA demo, I am unable to run the Docker computing environment containing GSEA. Thus, I chose to run GSEA locally and include its results in the report as screenshots.
* I sorted the transcripts by rank (log of p-value multiplied by sign of fold change), converted to gene name (keeping the best rank), and saved the ranked list to an `.rnk` file. 
* I performed GSEA locally using that gene list and the PathwayCommons version 12 `.gmt` archive file. I used 2000 iterations, included all gene sets with size from 15 to 500, and all other options unchanged. However, this later created problems because PathwayCommons gives the source URL in the name entry, which made interpretation difficult. Despite attempts to rename the gene sets, errors persisted later when using EnrichmentMap. As a result, I switched to using the Bader lab gene sets, using 1000 iterations (2000 caused too large memory and time use) and left all other options as before.
* Using significance as below 0.01, the biological functions represented in the most significant gene sets are generally similar to the most significant gene sets in thresholded analysis of overexpressed and underexpressed genes. While some gene sets are absent and some new ones are present, the same major motifs are conserved

## Enrichment Map Analysis
* I generated the Enrichment Map network in Cytoscape using the EnrichmentMap app, using the same 0.01 threshold for significance.
* Applying AutoAnnotate to detect clusters found many overlapping clusters in the gene network. The overexpressed gene sets form several distinct components while the underexpressed gene sets are connected in one larger component.
* I created the "publication figure" by changing text size, cluster shading, and node location to make the labels most readable.
* I created a summary map using the AutoAnnotate app, which treats clusters as nodes to show the largest biological groups.
* The underexpressed gene clusters largely follow the biological patterns present in the most significant gene sets. The overexpressed gene clusters contain new terms related to organ development and non-prostate tissues. Wrote discussion and interpretation of these terms in Assignment 3.

## Post Analysis with Prostate Cancer Gene Sets
* I chose to perform post analysis as my additional interpretation, because KMI169 is intended to affect genes involved in prostate cancer.
* I downloaded gene sets from the Molecular Signatures database. I also downloaded gene sets for cilia cancer and colon cancer, to determine if affected genes are common in all cancers or specific to prostate cancer.
* I added the post analysis nodes using EnrichmentMap, using a Mann-Whitney two-sided test with 0.05 significance threshold. There were no common genes with cilia cancer, but both colon cancer and prostate cancer had common genes with the overexpressed organ development clusters. Interpretation in Assignment 3.

## Final Thoughts
* The final conclusions highlight the importance of biological experiments: interpreting this data found many hypotheses and potential mechanisms, but we cannot verify them without further experimentation
* While I thought using different gene sets in Assignment 3 compared to Assignment 2 would greatly inhibit comparing results, I found there was minimal difficulty. This should be expected from good gene sets, as they should cover all biological areas and contain similar sets to represent the same biological trend.
* I expected performing analysis outside of the report would simplify the process by reducing the documentation required, but it became a significant hassle because changing details could no longer be performed by re-running the report. While I am satisfied with the final figures and conclusions, I had to spend extra work to re-generate figures when realizing additional analyses I could have taken or minor details I should have changed (eg the legend on the publication figure).