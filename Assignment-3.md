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
* I performed GSEA locally using that gene list and the PathwayCommons version 12 `.gmt` archive file. I used 2000 iterations, included all gene sets with size from 15 to 500, and all other options unchanged.
* TODO: Discussion

TODO: Next parts