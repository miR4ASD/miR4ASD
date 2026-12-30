# *miR4ASD* Data Dictionary & Column Reference

This document provides detailed definitions of the data fields, table columns, analysis parameters, visualization metrics, and their corresponding allowed values and formats available in the *miR4ASD* database and web application.

---

## Sources for the Data Dictionary

The *miR4ASD* data dictionary is based on manually curated research data, external reference databases, and supporting documentation used to develop and maintain the database.

### 1. Curated Research Data

- **miRNA Expression Studies**:
  Curated findings from human ASD case–control miRNA expression studies, including standardized miRNA identifiers, biological sample types, direction of  differential expression, and supporting study counts.

- **Genetic & Other Studies**:
  Curated findings from genetic and bioinformatics studies investigating miRNAs in ASD, including reported genetic variants (CNVs, SNVs, and SNPs) and supporting evidence from expression studies.

- **Study Details**:
  Study-level information, including cohort sizes (ASD and control groups), diagnostic tools, experimental methodologies, biological sample types and subtypes,
  and publication DOI links.

- **Supporting Documentation**:
  Standardized definitions and descriptions of experimental methodologies and diagnostic tools.

### 2. External Reference Databases and Resources

- **miRTarBase v10.0**:
  Source of experimentally supported miRNA–target gene
  interactions, including experimental evidence,
  validation assays, and associated publications.

- **SFARI Gene**:
  Reference database used to identify ASD susceptibility
  genes and their corresponding evidence categories
  (Category Syndromic, Category 1 – High Confidence, Category 2 – Strong Candidate, and
  Category 3 – Suggestive Evidence).

- **miRBase v22.1**:
  Reference database used to standardize human precursor
  and mature miRNA nomenclature and accession identifiers
  (MI and MIMAT).

- **g:Profiler REST API**:
  Resource used to perform functional enrichment analysis,
  including statistical significance assessment and multiple
  testing correction across the following functional
  annotation resources:

  - Gene Ontology – Biological Process (GO:BP)
  - Gene Ontology – Molecular Function (GO:MF)
  - Gene Ontology – Cellular Component (GO:CC)
  - KEGG Pathways (KEGG)
  - Reactome Pathways (REAC)
  - WikiPathways (WP)
  - Human Phenotype Ontology (HP)

### 3. Supporting Database Documentation

- **Data Dictionary**:
  Detailed definitions of data fields, table columns,
  analysis parameters, visualization metrics, and their
  corresponding allowed values and formats.

- **Help Section**:
  User-facing documentation available within the
  *miR4ASD* web application, providing guidance on
  database content, functionality, data interpretation,
  and available filtering options.


---

## 1. Expression Studies Table

This section provides information on human miRNAs identified in case-control expression studies of Autism Spectrum Disorder (ASD), including their expression patterns, sample types, and supporting evidence.

| Column name | Definition & Purpose | Allowed Values & Formats |
| :--- | :--- | :--- |
| **Precursor miRNA (hairpin)** | Name of the stem-loop precursor miRNA (hairpin), according to miRBase nomenclature (v22.1). It includes a hyperlink to the corresponding miRBase entry. | e.g. `hsa-let-7a-1`, `hsa-mir-146a`, `hsa-mir-155`. |
| **Mature miRNA** | Name of the functional, single-stranded mature miRNA derived from a precursor miRNA, according to miRBase nomenclature (v22.1). It includes a hyperlink to the corresponding miRBase entry. | e.g. `hsa-let-7a-5p`, `hsa-miR-146a-5p`, `hsa-miR-155-5p`. |
| **Expression change (ASD vs. controls)** | Direction of differential expression statistically reported in the ASD cohort versus neurotypical controls. | `Upregulated` Increased expression in ASD<br> `Downregulated` Decreased expression in ASD |
| **Sample Type** | Biological tissue, fluid, or cell type used for miRNA analysis (e.g., saliva, blood, post-mortem brain tissue [brain], neural stem cells [NSCs], olfactory mucosal stem cells [OMSCs], lymphoblastoid cell lines [LCLs], and umbilical cord). | e.g. `Blood`, `Brain`, `Saliva`, `LCLs`, `NSCs`, `OMSCs`, `Umbilical cord`. |
| **Overall evidence** | Classification of expression evidence based on the direction and consistency of miRNA dysregulation across independent ASD studies included in *miR4ASD*. | <li>`Consistent upregulation` Reported in &ge;2 independent studies, with all studies showing increased expression of the miRNA.</li><li> `Consistent downregulation` Reported in &ge;2 independent studies, with all studies showing decreased expression of the miRNA.</li><li> `Conflicting evidence` Reported in &ge;2 independent studies, with opposing directions of differential expression (both increased and decreased expression of the miRNA).</li><li> `Single-study evidence` Only one study reported altered miRNA expression in individuals with ASD, with no independent replication among the studies included in the database.</li> |
| **Evidence from other studies** | Additional evidence linking the miRNA to ASD from bioinformatics or genetic studies. | <li>`Bioinformatics` Evidence from bioinformatics studies.</li><li> `Genetics: SNP` Evidence from genetic association studies evaluating SNPs associated with ASD.</li><li> `Genetics: SNV` Evidence from sequencing studies (WES or WGS) reporting SNVs involving miRNA genes.</li><li> `Genetics: CNV` Evidence from genetic studies reporting CNVs involving miRNA genes.</li>|
| **# up** | Number of independent peer-reviewed studies reporting upregulation of the miRNA in individuals with ASD compared with controls. | Positive integer (&ge;1) |
| **# down** | Number of independent peer-reviewed studies reporting downregulation of the miRNA in individuals with ASD compared with controls. | Positive integer (&ge;1) |
| **Total studies** | Sum of all independent expression studies evaluating this miRNA in ASD. | Positive integer (&ge;1) |

---

## 2. Genetic & Other Studies Table

This section provides information on human miRNAs implicated in Autism Spectrum Disorder (ASD), based on evidence from genetic and bioinformatics studies.

| Column name | Definition & Purpose | Allowed Values & Formats |
| :--- | :--- | :--- |
| **Precursor miRNA (hairpin)** | Name of the stem-loop precursor miRNA (hairpin), according to miRBase nomenclature (v22.1). It includes a hyperlink to the corresponding miRBase entry. | e.g. `hsa-mir-34a`, `hsa-mir-106b`, `hsa-mir-211`. |
| **Mature miRNA** | Name of the functional, single-stranded mature miRNA derived from a precursor miRNA, according to miRBase nomenclature (v22.1). It includes a hyperlink to the corresponding miRBase entry. | e.g. `hsa-miR-34a-5p`, `miR-106b-5p`, `hsa-miR-211-5p`. |
| **Study Type** | Classification of studies according to the type of evidence supporting the association between the miRNA and ASD. | <ul class="list-unstyled mb-0 ps-0"><li class="mb-1"><strong>Genetics:</strong> Studies in which genetic variants involving miRNA genes were analyzed in individuals with ASD.</li><li><strong>Bioinformatics:</strong> Studies in which computational approaches were used to identify, prioritize, or classify ASD-associated miRNAs based on expression data, without reporting conventional differential expression analyses.</li></ul> |
| **Variant Type** | Type of genetic variation reported within miRNA genes in individuals with ASD. | <ul class="list-unstyled mb-0 ps-0"><li class="mb-1"><strong>CNV:</strong> Copy Number Variant involving the miRNA gene, including genomic deletions and duplications.</li><li class="mb-1"><strong>SNV:</strong> Single Nucleotide Variant identified through sequencing-based studies (e.g. Whole Exome Sequencing, Whole Genome Sequencing).</li><li><strong>SNP:</strong> Single Nucleotide Polymorphism identified in genetic association studies.</li></ul> |
| **Evidence from expression studies** | Classification of expression evidence based on the direction and consistency of miRNA dysregulation across independent ASD studies included in *miR4ASD*. | <ul class="list-unstyled mb-0 ps-0"><li class="mb-1"><strong>Consistent upregulation:</strong> Reported in &ge;2 independent studies, with all studies showing increased expression of the miRNA.</li><li class="mb-1"><strong>Consistent downregulation:</strong> Reported in &ge;2 independent studies, with all studies showing decreased expression of the miRNA.</li><li class="mb-1"><strong>Conflicting evidence:</strong> Reported in &ge;2 independent studies, with opposing directions of differential expression (both increased and decreased expression of the miRNA).</li><li class="mb-1"><strong>Single-study evidence:</strong> Only one study reported altered miRNA expression in individuals with ASD, with no independent replication among the studies included in the database.</li><li><strong>None:</strong> No expression evidence is reported in the studies included in the database.</li></ul> |
| **Total expression studies** | Number of independent ASD expression studies included in the database reporting differential expression of the miRNA. | Positive integer (&ge;1) |
| **Description of expression evidence** | Detailed description of the expression evidence, including the direction of differential expression, number of independent studies, sample types analyzed, and mature miRNA-specific findings (e.g., -5p and -3p). | Free text describing the available expression evidence, including mature miRNA-specific findings when applicable; no predefined categorical values. |

---

## 3. Study Metadata

This section provides detailed information from the original studies included in *miR4ASD*. The information is accessible by clicking the "+" button associated with each miRNA entry in the *Expression Studies* and *Genetic and Other Studies* tabs.

| Column name | Definition & Purpose | Allowed Values & Formats |
| :--- | :--- | :--- |
| **Study** | Reference to the original publication, displayed using the first author’s surname and publication year and linked to the corresponding publication. | Author (year) format, with a hyperlink to the original publication (e.g. `Mor (2015)`, `Wu (2016)`, `Toma (2015)`). |
| **Description** | Brief description of the study, including the main experimental approach, biological sample analyzed, and miRNA-related analysis performed. | Free-text study description; no predefined categorical values. |
| **Sample Type** <span class="text-muted" style="font-size: 0.8rem;"></span> | Broad classification of the biological sample used for miRNA analysis. | e.g., `Brain`, `Blood`, `Saliva`, `Umbilical cord`, `Other`. |
| **Sample Subtype** <span class="text-muted" style="font-size: 0.8rem;"></span> | Specific biological material, cell type, or anatomical region analyzed within the corresponding sample type. | Free text specifying the biological material, cell type, or anatomical region analyzed (e.g., `plasma`, `serum`, `whole blood`, `LCLs`, `NSCs`, or specific `post-mortem brain regions`). |
| **Methodology** | Experimental or analytical method used to generate or analyze the data reported in the study. | e.g., `RT-qPCR`, `Small RNA-seq`, `RNA-seq`, `miRNA microarray`, `WES`, `WGS`, `SNP array`, `aCGH`. |
| **Diagnostic Tools** | Diagnostic criteria and/or standardized assessment instruments used to establish or support ASD diagnosis in study participants. | e.g. `DSM-5`, `DSM-IV`, `DSM-IV-TR`, `ADI-R`, `ADOS`, `CARS`, `ABC`, `GARS`, `SRS`. `N/A` indicates that diagnostic information was not available or not reported in the publication. |
| **ASD Samples** | Number of ASD samples analyzed in each study, with separate sample groups or analysis stages reported when applicable. | Number of ASD samples (*N*), reported as a single value or separately for distinct study groups, cohorts, analysis stages, or methodologies (e.g., ASN *N* = 31). |
| **Control Samples** | Number of control samples analyzed in each study, with separate sample groups or analysis stages reported when applicable. | Number of control samples (*N*), reported as a single value or separately for distinct study groups, cohorts, analysis stages, or methodologies (e.g., Control *N* = 30). |
| **Country** | Country where the study was conducted and/or population reported for the participants included in the study. | e.g., `USA`, `Brazil`, `China`, `Italy`, `Japan`. |

---

## 4. Target Genes Table

This section contains information on experimentally validated target genes of ASD-associated miRNAs, retrieved from **miRTarBase** version 10.0. It provides miRNA-target gene interactions and their supporting experimental evidence, enabling users to explore potential regulatory relationships. Additionally, it includes **SFARI Gene** evidence classifications, indicating the strength of evidence supporting the involvement of these target genes in ASD risk.

| Column name | Definition & Purpose | Allowed Values & Formats |
| :--- | :--- | :--- |
| **Precursor miRNA** | Name of the stem-loop precursor miRNA (hairpin), according to miRBase nomenclature (v22.1). It includes a hyperlink to the corresponding miRBase entry. | e.g., `hsa-mir-34a`, `hsa-mir-106b`, `hsa-mir-211`. |
| **Mature miRNA** | Name of the stem-loop precursor miRNA (hairpin), according to miRBase nomenclature (v22.1). It includes a hyperlink to the corresponding miRBase entry. | e.g., `hsa-mir-34a`, `hsa-mir-106b`, `hsa-mir-211`. |
| **Target Gene** | Official HGNC gene symbol of an experimentally validated target of the corresponding miRNA. It includes a hyperlink to the corresponding GeneCards entry. | e.g. `PTEN`, `SHANK3`, `MECP2`, `CHD8`, `AGO1`, `AGO4` |
| **ASD Susceptibility (SFARI)** | 	Evidence category assigned to the target gene by SFARI Gene (Simons Foundation Autism Research Initiative), a database that curates genes implicated in ASD risk and classifies them according to the strength of evidence supporting their association with ASD. | `SFARI Category 1` High Confidence: Genes with strong genetic evidence supporting their association with ASD, typically including at least three <em>de novo</em> likely gene-disrupting mutations.<li> `SFARI Category 2` Strong Candidate: Genes supported by substantial genetic evidence, such as two <em>de novo</em> likely gene-disrupting mutations or compelling genome-wide association evidence.</li><li> `SFARI Category 3` Suggestive Evidence: Genes with preliminary evidence of association with ASD, such as a single <em>de novo</em> likely gene-disrupting mutation or an unreplicated association.</li><li> `SFARI Syndromic` Genes associated with increased ASD risk and additional clinical features characteristic of a genetic syndrome.</li><li> `None` Genes not listed in the SFARI Gene database.</li> |
| **Support Type** | 	Classification of miRNA-target interactions (MTIs) based on the experimental evidence reported in miRTarBase v10.0. | `Functional MTI` miRNA-target interaction is supported by strong experimental evidence (Reporter assay, qPCR or Western blot).</li><li> `Weak Support` miRNA-target interaction is supported by other type of experiments (e.g., pSILAC, microarray).</li> |
| **PubMed Reference** | Reference for the original publication reporting the miRNA-target interaction, with a hyperlink to the corresponding PubMed record. | PubMed identifier (PMID, e.g.,`24312487`, `20144220`, `23974008`). |
| **Experiments** | Experimental methods used to validate the miRNA-target interaction, as reported in miRTarBase v10.0. | e.g., `Luciferase reporter assay`, `Western blot`, `RT-qPCR`, `Microarray`, `HITS-CLIP`, `PAR-CLIP`, `ChIP-seq`, `pSILAC`, `Immunohistochemistry`, `Flow cytometry`. |

---

## 5. Functional Enrichment Analysis

This section allows users to perform functional enrichment analyses by selecting ASD-associated miRNAs and/or their target genes. Gene Ontology (GO) and pathway enrichment analyses are executed through the **g:Profiler** REST API, and the results are displayed on the *miR4ASD* website, highlighting enriched biological processes and pathways associated with the selected target genes.

| Column name | Definition & Purpose | Allowed Values & Formats |
| :--- | :--- | :--- |
| Multiple Testing `Advanced Parameters` | Statistical method used to adjust enrichment p-values for multiple hypothesis testing, reducing the occurrence of false-positive results. | <li>`g:SCS` g:Profiler multiple testing correction method that accounts for the number, size and overlap of functional gene sets to control false-positive enrichment results.</li><li>`Bonferroni` Conservative multiple testing correction method that adjusts p-values according to the number of statistical tests performed, controlling the family-wise error rate.</li><li>`Benjamini-Hochberg (FDR)` Controls the expected proportion of false discoveries among statistically significant results.</li> |
| Significance Threshold `Advanced Parameters` | Allows users to define the statistical significance threshold for functional enrichment analysis, retaining only functional terms with adjusted p-values below the selected threshold. | <li>`p_adj < 0.01`</li><li>`p_adj < 0.05`</li><li>`p_adj < 0.10`</li> |
| Significance Score `Bar Chart Metric` | Adjusted enrichment p-values in negative log10 scale [−log₁₀(Adjusted p-value)]. Higher scores indicate stronger statistical evidence of enrichment. | Non-negative numeric value. |
| **Source** | Biological knowledge resource from which the enriched functional term, pathway, or phenotype is retrieved. | `GO:BP` Gene Ontology Biological Process<br>`GO:MF` Gene Ontology Molecular Function<br>`GO:CC` Cellular Component<br>`KEGG` KEGG Pathways<br>`REAC` Reactome Pathways<br>`HP` Human Phenotype Ontology<br>`WP` WikiPathways |
| **Term ID** | Official ontology or pathway database identifier. It includes a hyperlink to the corresponding external source repository. | e.g., `GO:0007268`, `KEGG:04724`, `REAC:R-HSA-112316`, `HP:0000729` |
| **Term Name** | Descriptive name of the enriched biological process, molecular function, cellular component, pathway, or phenotype. | e.g., `chemical synaptic transmission`, `Glutamatergic synapse`, `Autistic behavior` |
| **Adjusted P-Value** | Statistical significance of the observed enrichment after correction for multiple hypothesis testing. Lower values indicate stronger statistical evidence of enrichment. | Numeric value (e.g., `2.35 × 10⁻⁶`). |
| **Overlap ($k$ / $N$)** | Number of query genes associated with the corresponding functional term ($k$) relative to the total number of query genes considered in the enrichment analysis ($N$). | Two integer values displayed as $k$ / $N$ (e.g., `12/150`) |
| **Term Size** | Total number of annotated human protein-coding genes belonging to this functional term. | Positive integer (e.g. `210`, `450`, `1,280`). |
| **Intersecting Target Genes** | List of genes from the query gene set annotated to the corresponding functional term and contributing to its enrichment. Includes information on SFARI risk score. | List of gene symbols (e.g., `PTEN`, `SHANK3`, `MECP2`). |

---

## 6. Experimental Methodologies

Standardized molecular profiling assays, high-throughput sequencing technologies, and cytogenetic platforms used across the expression and genetic studies in *miR4ASD*.

| Method Abbreviation | Method | Study Type | Description |
| :--- | :--- | :--- | :--- |
| **Gene expression microarray** | Gene expression microarray | Expression | Hybridization-based technology using predefined probes to measure the relative expression levels of mRNA transcripts/genes across multiple targets simultaneously. |
| **miRNA microarray** | MicroRNA expression microarray | Expression | Hybridization-based technology using predefined probes specifically designed to detect and measure the relative expression levels of multiple mature miRNAs. |
| **RT-qPCR** | Reverse transcription-quantitative PCR | Expression | PCR-based method in which RNA is reverse-transcribed into cDNA and specific miRNAs or transcripts are quantified through real-time amplification. Includes individual, multiplex, and array-based RT-qPCR assays such as TLDA/TaqMan miRNA arrays. |
| **RNA-seq** | RNA sequencing | Expression | High-throughput sequencing of RNA-derived libraries used for transcriptome-wide characterization and quantification of RNA expression, particularly mRNA and other longer RNA transcripts. |
| **Small RNA-seq** | Small RNA sequencing | Expression | High-throughput sequencing using libraries enriched for small RNA molecules, enabling detection and quantification of miRNAs and other small non-coding RNAs. |
| **NanoString** | NanoString nCounter | Expression | Direct digital RNA detection and counting using sequence-specific barcoded probes, without enzymatic amplification. |
| **SNP array** | Single nucleotide polymorphism array | Genetics | DNA hybridization-based technology using predefined probes to genotype large numbers of SNPs across the genome. Probe intensity and allelic signals can also be used to identify copy-number variants and regions of homozygosity. |
| **WES** | Whole exome sequencing | Genetics | High-throughput DNA sequencing targeting primarily the protein-coding regions (exons) of the genome, enabling detection of SNVs and small insertions/deletions and, depending on the analytical pipeline, other variant types. |
| **WGS** | Whole genome sequencing | Genetics | High-throughput sequencing of genomic DNA across coding and non-coding regions, enabling comprehensive detection of SNVs, insertions/deletions, and, depending on the analytical pipeline, structural and copy-number variants. |
| **aCGH** | Array comparative genomic hybridization | Genetics | DNA hybridization-based technology comparing test and reference DNA across genomic probes to identify copy-number gains and losses, including genomic deletions and duplications. |

---

## 7. Clinical Diagnostic Tools and Assessment Instruments

Standardized clinical diagnostic criteria, structured interview schedules, and behavioral rating scales reported across included publications to characterize ASD cohorts.

| Diagnostic Tool / Abbreviation | Full Name & Description |
| :--- | :--- |
| **DSM-5** | Diagnostic and Statistical Manual of Mental Disorders 5th Edition |
| **DSM-IV** | Diagnostic and Statistical Manual of Mental Disorders 4th Edition |
| **DSM-IV-TR** | Diagnostic and Statistical Manual of Mental Disorders 4th Edition Text Revision |
| **ADI-R** | Autism Diagnostic Interview-Revised |
| **ADOS** | Autism Diagnostic Observation Schedule |
| **CARS** | Childhood Autism Rating Scale |
| **ABC** | Autism Behavior Scale |
| **GARS** | Gilliam Autism Rating Scale |
| **SRS** | Social Responsiveness Scale |

---

## 8. How to cite *miR4ASD*

* If you use *miR4ASD* in your research, please cite the following publication:

Marques AR, Martiniano H, Vilela J, Vicente AM. miR4ASD: A Database of Human microRNAs Associated with Autism Spectrum Disorder. *Current Issues in Molecular Biology*. 2026; 48(10):1044. https://doi.org/10.3390/cimb48101044

* If your work uses information or analyses obtained from external resources integrated into *miR4ASD*, please also cite the corresponding original resources:
  * `miRBase` https://www.mirbase.org/
  * `miRTarBase` https://mirtarbase.cuhk.edu.cn/
  * `g:Profiler` https://biit.cs.ut.ee/gprofiler/



