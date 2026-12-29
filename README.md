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

### **Expression Evidence**

* Comprehensive collection of miRNA expression alterations reported in human ASD case–control studies, highlighting the biological sample types in which each miRNA has been reported as dysregulated.

* Available information includes:
  * Precursor and mature miRNA identifiers.
  * Direction of expression alterations.
  * Biological sample types.
  * Consistency of expression findings across independent studies.
  * Number of studies reporting upregulation or downregulation.
  * Complementary evidence from genetic and bioinformatics studies.
  * Detailed information on individual studies.

### 🧬 **Genetic and Other Evidence**

* Collection of genetic and bioinformatics findings supporting the potential involvement of miRNAs in ASD.

* Available information includes:
  * Copy number variants (CNVs).
  * Single nucleotide variants (SNVs).
  * Single nucleotide polymorphisms (SNPs).
  * Findings from complementary computational studies.
  * Cross-references to available expression evidence.
  * Study methodologies and descriptions.


  * **Subtable Methodology & Diagnostic Reactivity:** Main table rows are reactively filtered based on matching nested study records in expandable child rows.
  * **Cross-Tab Filter Memory & Single-Click Reset:** Filters remain active during tab navigation and can be cleared instantly.
* **Master-Detail Expandable Rows:** Click the `+` icon on any entry to reveal nested study metadata including DOI hyperlinks, multi-cohort sample sizes (ASD vs. control counts formatted as distinct pill badges for semicolon-separated cohorts), sample types, sample subtypes, diagnostic tools, and origin countries.
* **Help Tab & Reference Specifications:**
  * **Interactive Data Dictionary:** Full in-app specification accordion detailing definitions, purpose, and categorical values across all tables.
  * **Molecular Methodologies Table:** Standardized definitions and study types for assays (RT-qPCR, Small RNA-seq, WES, WGS, SNP array, etc.).
  * **Clinical Diagnostic Tools Table:** Detailed catalog of clinical criteria and rating instruments (DSM-5, ADOS, ADI-R, CARS, SRS, etc.).
* **Automatic miRBase Hyperlinking:** Precursor hairpins and mature miRNAs automatically resolve to their respective [miRBase](https://www.mirbase.org/) entry pages.
* **High-Resolution Visualizations:** Interactive About section containing curation workflows, distribution charts, and image lightbox zoom.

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
