# Objective: Select an annotation dataset and record relevant information.

## Finding an Annotation Dataset
* I initially searched PubMed for `"Molecular Sequence Annotation"[MESH] AND "Sequence Analysis, RNA"[MESH] AND "database"`. This produced some very large annotation databases, but these were already claimed by other users. Further results primarily concerned non-coding RNAs, so would not be applicable here.
* I repeated the search with `"Sequence Analysis, DNA"[MESH]` in place of `"Sequence Analysis, RNA"[MESH]`. This produced the same already-claimed large databases, but further results focused on methods of DNA sequence analysis rather than annotation datasets.
* I decided that rather than searching for all databases and choosing one with an interesting type of annotation, I should pick one type of annotation and search for a database with that information. I chose molecular pathway information, and a search found KEGG, BioGrid, the NCI Pathway Interaction Database, and Pathway Commons. I chose Pathway Commons as it compiles the pathways from many other databases and offers a web API for simpler access.

## Information on the Dataset
**What sort of data is it? What sort of information does it offer us?**

Pathway Commons provides pathway and interaction data. The pathway data describes what proteins, DNA, and RNA are involved in a regulatory networks, biological signalling, and biochemical reactions. It further includes cellular localization information for these pathways and their components. The interaction data for a protein provides other proteins which interact with it, which indicates they may share function or be involved in a pathway together.

The data within Pathway Commons is aggregated from 22 other public datasets, which are listed on the [Pathway Commons website](https://www.pathwaycommons.org/pc2/datasources). 

**When and where was it published? Was it published?**

Pathway Commons was originally published [in November 2010 in Nucleic Acids Research](https://doi.org/10.1093/nar/gkq1039), but an update publication was released in [October 2019 in Nucleic Acids Research](https://doi.org/10.1093/nar/gkz946).

**Is this annotation set updated regularly or is it a static source?**

The Pathway Commons dataset is updated by aggregating new data from other sources, but the updates do not appear regularly timed. The most recent update was in 2019.

**Where can I find this data? (link to the download web address or ftp site or publication where it can be found)**

The data can be [queried in a web browser on the Pathway Common Website](https://www.pathwaycommons.org/), [queried through their API](https://www.pathwaycommons.org/pc2/), or [downloaded from their archives](https://www.pathwaycommons.org/archives/).

**How is the data formatted and released? Does it exist in some sort of standard file format?**

The data is available from the web API in [several standard formats](https://www.pathwaycommons.org/pc2/formats): BioPAX (XML designed for storing biological pathways), JSON-LD (JSON containing linked data), GMT (Gene Matrix Transposed format, intended for gene set enrichment analysis), SIF (Simple Interaction Format, which represents only binary interactions), and SBGN (Systems Biology Graphical Notation, designed to represent pathways graphically). The archive offers download in BioPAX, SIF, and GMT formats.

**What identifiers are associated with these annotations?**

The GMT data archive can be downloaded with Uniprot or HGNC identifiers. The browser visualization and most file formats use Hugo Gene symbols, but querying the API supports providing genes with HUGO gene symbols, SwissProt ID, RefSeq ID, Ensembl ID, and NCBI Gene ID. 