# Objective: Demo using GSEA for gene enrichment analysis

## Preparing to use GSEA
* I viewed and took paper notes on the week 10 video on GSEA.
* I viewed the tutorial on how to run GSEA and how to run GSEA in R. 
* As I do not wish to install GSEA locally, I attempted to use the [provided Docker container with GSEA](https://hub.docker.com/r/risserlin/workshop_base_image). Unfortunately, it does not match my host platform (`linux/amd64` v `linux/arm64/v8`) so failed to run.
* I attempted to repeat this using the [other provided Docker container with GSEA](https://hub.docker.com/r/risserlin/em_base_image) but encountered the same problem.
* Ultimately, I decided to [install GSEA locally](https://www.gsea-msigdb.org/gsea/downloads.jsp). However, immediately after the application opened and displayed the startup screen, it would immediately crash. A search reveals this is a known bug on M1 macs, but can solved by installing Rosetta to build x64 executables on M1.

## Using GSEA
* TODO