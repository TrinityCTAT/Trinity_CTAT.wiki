<img src="images/TrinityCTAT_overview.png" />

&nbsp;

The Trinity Cancer Transcriptome Analysis Toolkit (CTAT) aims to provide tools for leveraging RNA-Seq to gain insights into the biology of cancer transcriptomes. Bioinformatics tool support is provided for mutation detection, fusion transcript identification, de novo transcript assembly of cancer-specific transcripts, lncRNA classification, and foreign transcript detection (viruses, microbes).  CTAT is funded by the [National Cancer Institute Informatics Technology for Cancer Research (NCI ITCR)](http://itcr.nci.nih.gov/) program.  Software tools and pipelines developed as components of Trinity CTAT are described below with links to the corresponding open source software, documentation, and tutorials.

## Mutation Detection via CTAT-Mutations Pipeline

<img src="https://github.com/NCIP/ctat-mutations/wiki/imgs/ctat-mutations-logo.png" width=200 />

**[CTAT-Mutations Pipeline](https://github.com/NCIP/ctat-mutations/wiki)** is a variant calling pipeline focussed on detecting mutations from RNA sequencing (RNA-seq) data. It integrates GATK Best Practices along with downstream steps to annotate, filter, and prioritize cancer mutations. This includes leveraging the [RADAR](https://www.ncbi.nlm.nih.gov/pubmed/24163250) and [RediPortal](https://www.ncbi.nlm.nih.gov/pubmed/27587585) databases for identifying likely RNA-editing events, [dbSNP](https://www.ncbi.nlm.nih.gov/pubmed/10447503) for excluding common variants, and [COSMIC](https://www.ncbi.nlm.nih.gov/pubmed/27899578) to highlight known cancer mutations.  Finally, [CRAVAT](https://www.ncbi.nlm.nih.gov/pubmed/29092935) is leveraged to annotate and prioritize variants according to likely biological impact and relevance to cancer.

The Trinity CTAT Mutations Pipeline is available at <https://github.com/NCIP/ctat-mutations/wiki>

## Fusion Transcript Detection

### Fusion Transcript Detection with Illumina RNA-seq
<img src="https://github.com/STAR-Fusion/STAR-Fusion/wiki/imgs/STAR-Fusion-logo.png"  width=200 />

Detection of cancer fusion transcripts in CTAT is a multi-pronged process involving the use of several alternative individual methods for predicting fusions followed by in silico validation and annotation.  Software tools developed as part of CTAT include [STAR-Fusion](https://github.com/STAR-Fusion/STAR-Fusion/wiki) as a highly efficient reference genome read-mapping approach, and [TrinityFusion](https://github.com/trinityrnaseq/TrinityFusion/wiki) to leverage de novo transcriptome assembly for fusion detection.  

<img src="https://github.com/FusionInspector/FusionInspector/wiki/images/FusionInspectorsvg.png" width=150 />

All predicted fusions can be subject to in silico validation using our CTAT [FusionInspector](https://github.com/FusionInspector/FusionInspector/wiki), which re-evaluates the evidence for fusions predicted by any of the above methods, re-scores the predictions, and uses [Trinity](http://trinityrnaseq.github.io) to de novo reconstruct likely fusion transcript sequences. 

FusionInspector ships with STAR-Fusion above as a companion module, but can also be downloaded and installed separately if needed. FusionInspector can be found at <https://github.com/FusionInspector/FusionInspector/wiki>

STAR-Fusion and TrinityFusion are published in [Genome Biology volume 20, Article number: 213 (2019)](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1842-9).

An example [Terra](https://app.terra.bio/) workspace is available [here](https://app.terra.bio/#workspaces/ctat-firecloud/STAR-Fusion).

### Fusion Detection Using Long Reads (PacBio Iso-seq, MAS-seq, or ONT transcriptomes)

We provide [ctat-LR-fusion](https://github.com/TrinityCTAT/CTAT-LR-fusion/wiki) for detecting fusion transcripts using long read transcriptome sequencing data.  This includes PacBio Iso-seq, MAS-seq, or ONT transcriptome sequencing data.  Like FusionInspector, igv-reports is used to provide interactive visualizations for navigating the supporting evidence for detected fusion transcripts.

If you additionally have matched Illumina data, you can include those to assist with fusion transcript expression quantification and fusion splicing isoform resolution.


## CTAT-Splicing Detection and Annotation of Aberrant Splicing Isoforms in Cancer

<img src="images/ctat_splicing.png" />

Certain introns are more likely to be relevant to cancer biology, representing cancer-specific isoforms that may result from alternative splicing or stem from intra-gene genomic deletions. For example, EGFR-vIII, EGFR-IVa, and EGFR-IVb are known oncogenic isoforms of the EGFR gene that are often found in glioblastomas and result from intra-gene deletion of exons that are observed as skipped in expressed isoforms. Another well-known example is a deletion of exon 19 in the MET gene, frequently found in lung cancers. Other splicing patterns that are relevant to cancer biology are evident from comparing large transcriptome data sets of tumor and normal tissues.

Our [CTAT-Splicing Module](https://github.com/NCIP/CTAT-SPLICING/wiki) interfaces nicely with other components of Trinity CTAT and you can run it as a post-process to mutation and/or fusion detection to generate cancer splicing reports.



## Single cell cancer transcriptome analysis

<img src="https://github.com/broadinstitute/inferCNV/wiki/images/infercnv.logo.png" width=200 />

Analysis of single cell transcriptome data to better understand cancer heterogeneity is a growing focus of Trinity CTAT.  We are working to update our existing computational components to better leverage single cell transcriptome data, including identifying mutations and fusion transcripts that contribute to tumor heterogeneity.  

Among these efforts, we developed an application [inferCNV](https://github.com/broadinstitute/inferCNV) to identify largescale copy number variations (CNV) evident from single cell expression data.  Many more contributions are expected to follow shortly.

## De novo transcriptome Assembly of Cancer-specific Transcripts

We developed [DISCASM](https://github.com/DISCASM/DISCASM/wiki) to assist in the de novo assembly of cancer-specific transcripts.  DISCASM restricts de novo transcriptome assembly to those reads that map discordantly or fail to map to the reference genome sequence. Such transcripts are enriched for those that target regions that are restructured or altogether missing from the human reference genome, such as fusion transcripts or those derived from foreign sources (viruses, microbes). Installation of this tool can be through [conda or Galaxy toolshed](https://github.com/DISCASM/DISCASM/wiki) as well.

The Trinity CTAT DISCASM Pipeline is available at <https://github.com/DISCASM/DISCASM/wiki>

DISCASM is a module used by our [TrinityFusion](https://github.com/trinityrnaseq/TrinityFusion/wiki) software, and has been demonstrated of [reconstructing tumor viruses present within cancer RNA-seq data sets](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1842-9).


## LncRNA Classification

For identification and classification of long noncoding RNAs, we employ [Slncky](https://slncky.github.io/).  From a set of reconstructed transcripts, slncky identifies a high-quality set of lncRNA candidates and searches for conserved lncRNAs using a sensitive noncoding aligning method. Trinity genome-free de novo reconstructed transcripts or genome-based transcript reconstructions can be leveraged as input. 


## Foreign Transcript Detection

For foreign transcript detection, we leverage [KrakenUniq](https://github.com/fbreitwieser/krakenuniq), leveraging RNA-Seq reads and Trinity-reconstructed transcripts.  Our efforts here are being carried out in collaboration with the group of [Steven Salzberg at JHU](https://www.bme.jhu.edu/faculty_staff/steven-l-salzberg-phd/).

## Virus Integration Site Identification

We developed [VirusIntegrationFinder](https://github.com/broadinstitute/CTAT-VirusIntegrationFinder) to identify sites of viral integration in the human genome.  This is particularly relevant to human papillomavirus (HPV) but can be used to explore other types of viruses too.

## Human and SARS-CoV-2 RNA-Seq

For analysing human and SARS-CoV-2 RNA-Seq bulk or single cell data, we developed the [rna_seq_sars_cov_2 workflow](https://github.com/broadinstitute/rna_seq_sars_cov_2).

Features:

* Aligns to human and SARS-CoV-2 genomes
* Quantifies gene expression using RSEM (bulk and Smart-Seq2) or cellranger count (10x single cell)
* Jointly recalibrates base quality scores using reads from human and SARS-CoV-2 genomes
* Calls variants from SARS-CoV-2 and human reads
* Assembles SARS-CoV-2 genome using Trinity
* Aligns assembled genome to reference using minimap2
* Computes UMAP embedding, clusters, find differentially expressed genes, and provides visualization
  using [cumulus]((https://cumulus.readthedocs.io/)) (10x or Smart-Seq2 single cell data)



## Installation

For Trinity CTAT applications, we aim to enable installation from a variety of sources:

- Software releases from GitHub (**minimum for all projects**)
- git cloning the 'master' branch from GitHub, which should reflect the most current release.
- Docker, Singularity
- the [Terra cloud computing framework](https://terra.bio/)

>See each of the separate project repos for tool-specific installation options. 


## Questions, comments, etc?

Contact us via our google group: <https://groups.google.com/forum/#!forum/trinity_ctat_users>

## Funding

Trinity CTAT is funded by the [National Cancer Institute Informatics Technology for Cancer Research](https://itcr.cancer.gov/)

Our efforts related to building a Trinity Cancer Transcriptome Analysis Toolkit are described in this Youtube screencast:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=9ky5NwV45qY" target="_blank">
<img src="http://img.youtube.com/vi/9ky5NwV45qY/0.jpg" 
alt="Trinity CTAT on Youtube" width="240" height="180" border="10" /></a>


