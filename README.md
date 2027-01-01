# R Programming and Bioinformatics

## Project Overview

A collection of R programming scripts and supporting datasets developed to explore statistical computing, data analytics, data visualization and biological sequence analysis.

This repository integrates R programming fundamentals with practical applications in data processing, statistical analysis and computational biology.

## Problem Statement

Real-world data science and bioinformatics applications require efficient programming techniques to process heterogeneous datasets, perform statistical analysis and interpret biological information.

This repository demonstrates how R can be applied to foundational computational and analytical problems.

## Project Objectives

- Develop foundational R programming skills.
- Implement control structures and user-defined functions.
- Import and process multiple data formats.
- Perform statistical computing and exploratory data analysis.
- Generate informative data visualizations.
- Apply R programming to biological sequence analysis.
- Organize supporting datasets and analytical scripts within a single repository.

## Repository Modules

| Script | Description |
|---|---|
| R_programming.R | R programming fundamentals |
| variables (3).R | Variable declaration and manipulation |
| datatypes (3).R | Data types and structures |
| R_Control_Structure.R | Conditional statements and loops |
| function (4).R | User-defined functions |
| subsetting (7).R | Data indexing and filtering |
| file_handling (5).R | Multi-format data processing |
| statistics (9).R | Statistical computing |
| visualization (3).R | Data visualization |
| ORF_finder.R | Biological sequence analysis and ORF identification |

## Supporting Datasets

The repository includes supporting datasets for R programming and analytical practice.

| Dataset | Potential Application |
|---|---|
| HBVB_PPI.csv | Protein–protein interaction analysis |
| covid19_data.csv | Healthcare data analysis |
| drug-target.csv | Drug-target interaction analysis |
| drug_BMR.csv | Pharmaceutical data exploration |
| galExpData.csv | Gene expression data exploration |
| books.xml | XML data processing |
| color.json | JSON data processing |
| cran.html | HTML parsing |
| R classroom datasets | Statistical programming practice |

## Supported Data Formats

- CSV
- TXT
- Excel
- JSON
- XML
- HTML

## Bioinformatics Application: Open Reading Frame Finder

The ORF finder demonstrates the application of R programming to DNA sequence analysis.

The implementation uses string manipulation, conditional statements, functions and nested loops to identify candidate open reading frames in a supplied DNA sequence.

### Standard Codons

| Codon Type | Sequence |
|---|---|
| Start codon | ATG |
| Stop codon | TAA |
| Stop codon | TAG |
| Stop codon | TGA |

### Workflow

```text
Input DNA Sequence
        |
        v
Start Codon Identification
        |
        v
Reading Frame Analysis
        |
        v
Stop Codon Identification
        |
        v
Candidate ORF Extraction
```

## Technologies Used

- R Programming
- RStudio
- Base R
- readxl
- jsonlite
- xml2
- rvest
- tibble
- Statistical Computing
- Data Visualization
- Bioinformatics
- Git and GitHub

## Getting Started

Clone the repository:

```bash
git clone https://github.com/anuragyadav-ds/R-Programming-and-Bioinformatics.git

cd R-Programming-and-Bioinformatics
```

Install the recommended R packages:

```r
install.packages(c(
  "readxl",
  "jsonlite",
  "xml2",
  "rvest",
  "tibble"
))
```

Open the repository in RStudio, review the selected script and update any machine-specific dataset paths before execution.

### Run the ORF Finder

```r
source("ORF_finder.R")
```

### Example Data Import

After organizing the supporting datasets into a `data` directory:

```r
df <- read.csv("data/covid19_data.csv")

head(df)
str(df)
summary(df)
```

## Skills Demonstrated

| Technical Skill | Application |
|---|---|
| R Programming | Computational scripting |
| Data Processing | Multi-format data import |
| Statistical Computing | Numerical and statistical analysis |
| Data Visualization | Graphical data exploration |
| Algorithm Development | Biological sequence processing |
| Bioinformatics | Candidate ORF identification |
| Data Management | Organization of supporting datasets |

## Limitations

- The repository contains foundational programming and educational analytical workflows.
- Some scripts require updates to machine-specific file paths.
- Dataset sources and redistribution permissions require further documentation.
- The ORF finder currently focuses on forward DNA sequence analysis.
- Automated testing and comprehensive dependency management are not implemented.

## Future Improvements

- Reproducible R Markdown notebooks
- Advanced statistical analysis
- Gene expression analysis
- Protein–protein interaction network analysis
- Drug-target interaction analysis
- Bioconductor integration
- Six-frame ORF identification
- Interactive R Shiny dashboards
- Automated testing
- Dataset documentation and attribution

## Responsible Use

This independent educational portfolio repository demonstrates R programming, statistical computing, data analytics and bioinformatics skills.

Supporting datasets should be used in accordance with their original licensing conditions and appropriate scientific validation.

## Author

**Anurag Yadav**

M.Tech Bioinformatics | University of Hyderabad

Research interests: Data Science, Statistical Computing, Bioinformatics, Machine Learning and Computational Biology.
