---
layout: home
author_profile: true
classes: wide smaller-font
---

{% capture custom_content %}
## About Me
<div style="text-align: justify; font-size: 20px;">
I am a Biology graduate with a concentration in Bioinformatics and a minor in Computer Science from the University of Tehran. My research interests lie in <strong>computational genomics, transcriptomics, systems biology, and machine learning</strong>. My research experience spans bulk and single-cell RNA-seq analysis, gene co-expression networks, deep learning-based protein sequence analysis, model benchmarking, and structure-based drug discovery. I am particularly interested in applying computational approaches to understanding gene regulation and molecular mechanisms in health and disease.
</div>


{: .small}

---
## Research Interests

1. **Genomics**
   - Genome assembly, read mapping, sequence analysis, functional annotation, and comparative genomics

2. **Transcriptomics & Systems Biology**
   - Bulk and single-cell RNA-seq, cellular heterogeneity, gene regulation, non-coding RNAs, and gene co-expression networks

3. **Machine Learning for Biological Data**
   - Protein language models, representation learning, model benchmarking, generalization analysis, and high-dimensional biological data analysis

4. **Structural Bioinformatics & Computational Drug Discovery**
   - Protein-ligand binding-site prediction, structural similarity analysis, molecular docking, virtual screening, and structure-based drug discovery

---
## Technical Skills

- **Bioinformatics:** Bulk RNA-seq Analysis (DESeq2), Single-cell RNA-seq Analysis (Seurat), Systems Biology (WGCNA), Sequence Analysis (BLAST+, MMseqs2, Clustal Omega, CD-HIT, HMMER), Structural Alignment (TM-align), Reference Mapping (BWA, SAMtools), Genome Assembly (SPAdes, QUAST)
- **Programming:** Python, R, Bash, SQL, C++, LaTeX
- **Machine Learning:** PyTorch, Scikit-learn, TensorFlow/Keras, Transformers, Protein Language Models (ProtT5)
- **Software Tools:** Cytoscape, IGV, UCSF Chimera, Open Babel, SnapGene, Oligo7, GenoPro, SPSS, EndNote
- **Version Control:** Git, GitHub
- **Molecular Modeling:** QSAR, Molecular Docking (AutoDock, Schrödinger Maestro), Molecular Dynamics (GROMACS)
- **Laboratory:** PCR and Primer Design, DNA Electrophoresis, Genomic DNA Extraction (Salting-out), Spectrophotometry, Nanodrop, Centrifugation, Blood Smear Preparation, ELISA, Aseptic Technique

{: .small}
{% endcapture %}

{{ custom_content | markdownify }}

 ---

## Selected Projects

### Benchmarking Protein-Ligand Binding Site Prediction with Pseq2Sites
Benchmarked a pretrained CNN-attention model using ProtT5 embeddings across 1,502 records from COACH420, HOLO4K, and CSAR NRC-HiQ. Evaluated residue-level prediction performance and investigated model generalization through sequence overlap and pilot structural similarity analyses using MMseqs2 and TM-align. [GitHub Link](https://github.com/AsalRb/Benchmarking_Protein-Ligand_Binding_Site_Prediction_with_Pseq2Sites)

### Exploring Relationships Between Ion Channels and lncRNAs in Gastric Cancer
Analyzed TCGA-STAD RNA-seq data using differential expression analysis (DESeq2) and WGCNA to identify lncRNA-ion channel co-expression modules associated with clinical traits and prioritize candidate genes for further investigation. (Manuscript in preparation.) [GitHub Link](https://github.com/AsalRb/Exploring_Relationships_Between_Ion_Channels_and_lncRNAs_in_Gastric_Cancer)

### Investigating T-cell Differentiation and Transcriptional Heterogeneity
Investigated T-cell differentiation using single-cell RNA-seq data in R (Seurat). Assessed clustering stability, differential gene expression, and gene signatures, and compared marker expression across two datasets (PBMC3K and Zhengmix8eq). [GitHub Link](https://github.com/AsalRb/T-cell-heterogeneity-scRNA-seq)

### Read Mapping and Genome Assembly
Implemented an NGS workflow on *E. coli* short-read data, including quality control (FastQC), de novo genome assembly (SPAdes, QUAST), and reference mapping (BWA, SAMtools). Evaluated mapping rates, read depth, and alignments using IGV. [GitHub Link](https://github.com/AsalRb/Read_Mapping_and_Genome_Assembly)

### Identification of Xylanase Genes
Developed a bioinformatics pipeline to identify thermostable xylanase genes from rumen metagenomes using BLAST+, CD-HIT, Clustal Omega, and HMMER for sequence screening, clustering, alignment, and profile-based identification. [GitHub Link](https://github.com/AsalRb/Identification_of_Xylanase_Genes_from_Rumen_Metagenome)
