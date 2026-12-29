# *miR4ASD*: A Database of microRNAs Associated with Autism Spectrum Disorder

[![Python: 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Package Manager: uv](https://img.shields.io/badge/Package%20Manager-uv-blueviolet.svg)](https://docs.astral.sh/uv/)
[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)


*miR4ASD* is an open-access, literature-based database dedicated to microRNAs (miRNAs) associated with Autism Spectrum Disorder (ASD).

This database compiles manually curated evidence from peer-reviewed case-control studies investigating miRNA expression and genetic variation, providing a centralized resource for exploring the potential contribution of miRNAs to ASD pathophysiology.
It also integrates complementary information from external resources, including experimentally supported miRNA–target gene interactions, evidence supporting the involvement of target genes in ASD susceptibility, and functional enrichment analysis.
 
This resource is designed for researchers working in neurogenetics, transcriptomics, and biomarker discovery. Its goal is to enable rapid identification of previously reported miRNAs and support the selection of strong candidates for future ASD-focused studies.
All miRNA names from different studies are standardized to miRBase version 22.1 (https://www.mirbase.org/). 


> If you use this database, **please cite**: 
> Marques AR, Martiniano H, Vilela J, Vicente AM. miR4ASD: A Database of Human microRNAs Associated with Autism Spectrum Disorder. Current Issues in Molecular Biology. 2026; 48(10):1044. https://doi.org/10.3390/cimb48101044
>
>
> 🌐 ***miR4ASD* website:** [https://miR4ASD.github.io/miR4ASD](https://miR4ASD.github.io/miR4ASD)  
> 📁 **Repository:** [https://github.com/miR4ASD/miR4ASD](https://github.com/miR4ASD/miR4ASD)

---

## ℹ️ Key Features

### 📈 Expression Evidence

* Comprehensive collection of miRNA expression alterations reported in human ASD case–control studies, highlighting the biological sample types in which each miRNA has been reported as dysregulated.
* Available information includes:
  * Precursor and mature miRNA identifiers.
  * Direction of expression alterations.
  * Biological sample types.
  * Consistency of expression findings across independent studies.
  * Number of studies reporting upregulation or downregulation.
  * Complementary evidence from genetic and bioinformatics studies.
  * Detailed information on individual studies.

### 🧬 Genetic and Other Evidence

* Collection of genetic and bioinformatics findings supporting the potential involvement of miRNAs in ASD.
* Available information includes:
  * Copy number variants (CNVs).
  * Single nucleotide variants (SNVs).
  * Single nucleotide polymorphisms (SNPs).
  * Evidence from computational studies.
  * Cross-references to available expression evidence.
  * Study methodologies and descriptions.

### 🎯 Target Gene Information

* Exploration of experimentally supported miRNA–target gene interactions retrieved from *miRTarBase* version 10.0, with target genes cross-referenced against the SFARI Gene database to identify ASD susceptibility genes and their corresponding evidence categories.
* Available information includes:
  * Precursor and mature miRNA identifiers.
  * Target gene symbols and descriptions.
  * SFARI Gene susceptibility classifications.
  * Experimental support classifications (Functional MTI and Weak Support).
  * Experimental validation techniques.
  * References to the original publications.

### 🫧 Functional Enrichment Analysis

* Interactive functional enrichment analysis of target genes associated with user-selected miRNAs, implemented through the *g:Profiler* platform.
* This functionality enables users to:
  * Select miRNAs of interest.
  * Retrieve their experimentally supported target genes.
  * Explore and customize the target gene set.
  * Identify target genes implicated in ASD susceptibility.
  * Investigate enriched biological processes, molecular functions, cellular components, pathways, and phenotypes.
  * Visualize and export functional enrichment results.
* Supported resources include Gene Ontology (GO), KEGG, Reactome, WikiPathways, and Human Phenotype Ontology (HPO).

### 🔍 Advanced Filtering Options

* Interactive filtering tools facilitate the identification of miRNAs, target genes, and studies of interest.
* Available filters include:
  * Precursor and mature miRNA identifiers.
  * Biological sample type.
  * Direction of expression alterations.
  * Overall expression evidence.
  * Number of independent studies.
  * Genetic variant type.
  * Experimental methodology.
  * Clinical diagnostic tools.
  * Target gene symbol.
  * SFARI Gene susceptibility category.
  * Experimental support type and validation technique.
* Filters are maintained during navigation between database tables, facilitating integrated exploration of the available evidence.

### 📋 Detailed Study Information

* Expandable table entries provide access to additional information on individual studies, including, where available:
  * Publication references and DOI links.
  * Study descriptions.
  * ASD and control sample sizes.
  * Biological sample types and subtypes.
  * Experimental methodologies.
  * Clinical diagnostic tools.
  * Countries of origin.

### 📖 Help and Documentation

* The database includes a dedicated "Help" section providing:
  * A comprehensive data dictionary.
  * Definitions of evidence categories and database fields.
  * Descriptions of experimental methodologies.
  * Information on clinical diagnostic tools.
  * Guidance on database functionalities and filtering options.

---

## :globe_with_meridians: Accessing and Using *miR4ASD*

* *miR4ASD* is freely accessible through its online interactive web interface, without requiring software installation or programming expertise.
* Users can explore the available evidence, apply advanced filters, investigate individual miRNAs and their target genes, perform functional enrichment analysis, and export selected data for downstream research.
* Access the database: [miR4ASD](https://mir4asd.github.io/miR4ASD)

---

## :card_index: Data Sources and External Resources

*miR4ASD* integrates manually curated scientific literature with information from established biological databases and analytical resources.

| Resource | Application in miR4ASD |
| --- | --- |
| [miRBase](https://www.mirbase.org/) | Standardization of miRNA nomenclature and identifiers (version 22.1). |
| [miRTarBase](https://mirtarbase.cuhk.edu.cn/) | Experimentally supported miRNA–target gene interactions (version 10.0). |
| [SFARI Gene](https://gene.sfari.org/) | Identification and classification of genes implicated in ASD susceptibility. |
| [g:Profiler](https://biit.cs.ut.ee/gprofiler/gost) | Functional enrichment analysis of target genes. |
| [GeneCards](https://www.genecards.org/) | Complementary target gene information. |
| [PubMed](https://pubmed.ncbi.nlm.nih.gov/) | Access to original scientific publications. |

---

## :computer: Project Architecture

* *miR4ASD* is implemented as a web-based database with a client-side architecture, providing interactive access to structured datasets without requiring local software installation.

* The main technologies used include:

  * HTML, CSS, and JavaScript: Web interface and interactive functionalities.
  * JSON: Structured representation of curated database records.
  * DataTables: Interactive data exploration, filtering, sorting, and export.
  * Chart.js: Interactive visualization of database information and functional enrichment results.
  * g:Profiler API: Dynamic functional enrichment analysis.

* The repository contains the source files and structured datasets supporting the *miR4ASD* web interface.


---

## ⚖️ License & Citation

* **Data & Application License:** [Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).
* If you use *miR4ASD* database in your research, please cite the associated publication.
> Marques AR, Martiniano H, Vilela J, Vicente AM. miR4ASD: A Database of Human microRNAs Associated with Autism Spectrum Disorder. Current Issues in Molecular Biology. 2026; 48(10):1044. https://doi.org/10.3390/cimb48101044

---

## :speech_balloon: Contact and Feedback

* We welcome scientific feedback, suggestions, and information on relevant studies that may contribute to future updates of *miR4ASD*.

* For questions, comments, or suggestions, please contact the research team.
