<img src="images/TrinityCTAT_overview.png" />

The Trinity Cancer Transcriptome Analysis Toolkit (CTAT) aims to provide tools for leveraging RNA-Seq to gain insights into the biology of cancer transcriptomes. Bioinformatics tool support is provided for mutation detection, fusion transcript identification, de novo transcript assembly of cancer-specific transcripts, lincRNA classification, and foreign transcript detection (viruses, microbes).  CTAT is funded by the [National Cancer Institute Informatics Technology for Cancer Research (NCI ITCR)](http://itcr.nci.nih.gov/) program.  Software tools and pipelines developed as components of Trinity CTAT are described below with links to the corresponding open source software, documentation, and tutorials.

## Mutation Detection via CTAT-Mutations Pipeline

<img src="https://github.com/NCIP/ctat-mutations/wiki/imgs/ctat-mutations-logo.png" width=200 />

**[CTAT-Mutations Pipeline](https://github.com/NCIP/ctat-mutations/wiki)** is a variant calling pipeline focussed on detecting mutations from RNA sequencing (RNA-seq) data. It integrates GATK Best Practices along with downstream steps to annotate, filter, and prioritize cancer mutations. This includes leveraging the [RADAR](https://www.ncbi.nlm.nih.gov/pubmed/24163250) and [RediPortal](https://www.ncbi.nlm.nih.gov/pubmed/27587585) databases for identifying likely RNA-editing events, [dbSNP](https://www.ncbi.nlm.nih.gov/pubmed/10447503) for excluding common variants, and [COSMIC](https://www.ncbi.nlm.nih.gov/pubmed/27899578) to highlight known cancer mutations.  Finally, [CRAVAT](https://www.ncbi.nlm.nih.gov/pubmed/29092935) is leveraged to annotate and prioritize variants according to likely biological impact and relevance to cancer.

The Trinity CTAT Mutations Pipeline is available at <https://github.com/NCIP/ctat-mutations/wiki>

## De novo transcriptome Assembly of Cancer-specific Transcripts

We developed [DISCASM](https://github.com/DISCASM/DISCASM/wiki) to assist in the de novo assembly of cancer-specific transcripts.  DISCASM restricts de novo transcriptome assembly to those reads that map discordantly or fail to map to the reference genome sequence. Such transcripts are enriched for those that target regions that are restructured or altogether missing from the human reference genome, such as fusion transcripts or those derived from foreign sources (viruses, microbes). Installation of this tool can be through [conda or Galaxy toolshed](https://github.com/DISCASM/DISCASM/wiki) as well.

## Fusion Transcript Detection

<img src="https://github.com/STAR-Fusion/STAR-Fusion/wiki/imgs/STAR-Fusion-logo.png"  width=200 />

Detection of cancer fusion transcripts in CTAT is a multi-pronged process involving the use of several alternative individual methods for predicting fusions followed by in silico validation and annotation.  Software tools developed as part of CTAT include [STAR-Fusion](https://github.com/STAR-Fusion/STAR-Fusion/wiki) as a highly efficient reference genome read-mapping approach, and [DISCASM/GMAP-fusion](https://github.com/DISCASM/DISCASM/wiki) to leverage de novo transcriptome assembly for fusion detection.  In addition, we leverage [PRADA](http://bioinformatics.mdanderson.org/main/PRADA:Overview) and [SOAPfuse](http://soap.genomics.org.cn/soapfuse.html) as additional accurate sources of fusion predictions.

<img src="https://github.com/FusionInspector/FusionInspector/wiki/images/FusionInspectorsvg.png" width=100 />

All predicted fusions are subject to in silico validation using our CTAT [FusionInspector](https://github.com/FusionInspector/FusionInspector/wiki), which re-evaluates the evidence for fusions predicted by any of the above methods, re-scores the predictions, and uses [Trinity](http://trinityrnaseq.github.io) to de novo reconstruct likely fusion transcript sequences. 

[FusionInspector wiki](https://github.com/FusionInspector/FusionInspector/wiki) explains conda and Galaxy toolshed installation.
[GMAP-fusion wiki](https://github.com/GMAP-fusion/GMAP-fusion/wiki) explains conda and Galaxy toolshed installation.
[STAR-Fusion wiki](https://github.com/STAR-Fusion/STAR-Fusion/wiki) explains conda and Galaxy toolshed installation.
[DISCASM wiki](https://github.com/DISCASM/DISCASM/wiki) explains conda and Galaxy toolshed installation.

## LncRNA Classification

For identification and classification of long noncoding RNAs, we developed [Slncky](https://slncky.github.io/).  From a set of reconstructed transcripts, slncky identifies a high-quality set of lncRNA candidates and searches for conserved lncRNAs using a sensitive noncoding aligning method. Trinity genome-free de novo reconstructed transcripts or genome-based transcript reconstructions can be leveraged as input. 

[lncrna wiki](https://github.com/NCIP/ctat-lncrna/wiki) explains conda and Galaxy toolshed installation.

## Foreign Transcript Detection

For foreign transcript detection, we leverage [Centrifuge](https://ccb.jhu.edu/software/centrifuge/manual.shtml) and [Kraken](https://ccb.jhu.edu/software/kraken/), leveraging RNA-Seq reads and Trinity-reconstructed transcripts.  Our efforts here are being carried out in collaboration with the group of [Steven Salzberg at JHU](https://www.bme.jhu.edu/faculty_staff/steven-l-salzberg-phd/).

[ctat-metagenomics wiki](https://github.com/NCIP/ctat-metagenomics/wiki) explains conda and Galaxy toolshed installation. 

## Single cell cancer transcriptome analysis

<img src="https://github.com/broadinstitute/inferCNV/wiki/images/infercnv.logo.png" width=200 />

Analysis of single cell transcriptome data to better understand cancer heterogeneity is a growing focus of Trinity CTAT.  We are working to update our existing computational components to better leverage single cell transcriptome data, including identifying mutations and fusion transcripts that contribute to tumor heterogeneity.  

Among these efforts, we developed an application [inferCNV](https://github.com/broadinstitute/inferCNV) to identify largescale copy number variations (CNV) evident from single cell expression data.  Many more contributions are expected to follow shortly.

## Installation

For Trinity CTAT applications, we aim to enable installation from a variety of sources:

- Software releases from GitHub (**minimum for all projects**)
- git cloning the 'master' branch from GitHub, which should reflect the most current release.
- Bioconda
- Docker, Singularity
- the [FireCloud cloud computing framework](https://software.broadinstitute.org/firecloud/)
- Galaxy: [Galaxy Main](https://usegalaxy.org/) or [Trinity CTAT Galaxy](https://galaxy.ncgas-trinity.indiana.edu)

>See each of the separate project repos for tool-specific installation options. 


## Questions, comments, etc?

Contact us via our google group: <https://groups.google.com/forum/#!forum/trinity_ctat_users>

## Funding

Trinity CTAT is funded by the [National Cancer Institute Informatics Technology for Cancer Research](https://itcr.cancer.gov/)

Our efforts related to building a Trinity Cancer Transcriptome Analysis Toolkit are described in this Youtube screencast:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=9ky5NwV45qY" target="_blank">
<img src="http://img.youtube.com/vi/9ky5NwV45qY/0.jpg" 
alt="Trinity CTAT on Youtube" width="240" height="180" border="10" /></a>
