# Trinity Cancer Transcriptome Analysis Toolkit (CTAT)

The Trinity Cancer Transcriptome Analysis Toolkit (CTAT) aims to provide tools for leveraging RNA-Seq to gain insights into the biology of cancer transcriptomes. Bioinformatics tool support is provided for mutation detection, fusion transcript identification, de novo transcript assembly of cancer-specific transcripts, lincRNA classification, and foreign transcript detection (viruses, microbes).  CTAT is funded by the [National Cancer Institute Informatics Technology for Cancer Research (NCI ITCR)](http://itcr.nci.nih.gov/) program.  CTAT software tools and pipelines are made available here and are most easily accessible for point-and-click execution via our [Trinity CTAT Galaxy Portal](https://galaxy.ncgas-trinity.indiana.edu/root): <https://galaxy.ncgas-trinity.indiana.edu/root>.

## Mutation Detection

    Information is forthcoming.

## De novo transcriptome Assembly of Cancer-specific Transcripts

We developed [DISCASM](https://github.com/DISCASM/DISCASM/wiki) to assist in the de novo assembly of cancer-specific transcripts.  DISCASM restricts de novo transcriptome assembly to those reads that map discordantly or fail to map to the reference genome sequence. Such transcripts are enriched for those that target regions that are restructured or altogether missing from the human reference genome, such as fusion transcripts or those derived from foreign sources (viruses, microbes).

## Fusion Transcript Detection

Detection of cancer fusion transcripts in CTAT is a multi-pronged process involving the use of several alternative individual methods for predicting fusions followed by in silico validation and annotation.  Software tools developed as part of CTAT include [STAR-Fusion](https://github.com/STAR-Fusion/STAR-Fusion/wiki) as a highly efficient reference genome read-mapping approach, and [DISCASM/GMAP-fusion](https://github.com/DISCASM/DISCASM/wiki) to leverage de novo transcriptome assembly for fusion detection.  In addition, we leverage [PRADA](http://bioinformatics.mdanderson.org/main/PRADA:Overview) and [SOAPfuse](http://soap.genomics.org.cn/soapfuse.html) as additional accurate sources of fusion predictions.

All predicted fusions are subject to in silico validation using our CTAT [FusionInspector](https://github.com/FusionInspector/FusionInspector/wiki), which re-evaluates the evidence for fusions predicted by any of the above methods, re-scores the predictions, and uses [Trinity](http://trinityrnaseq.github.io) to de novo reconstruct likely fusion transcript sequences. 

## LincRNA Classification

   Information is forthcoming

## Foreign Transcript Detection

   Information is forthcoming

## Single cell cancer transcriptome analysis

   Information is forthcoming


## Questions, comments, etc?

Contact us via our google group: <https://groups.google.com/forum/#!forum/trinity_ctat_users>
