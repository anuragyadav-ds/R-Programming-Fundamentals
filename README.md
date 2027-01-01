# R Programming Fundamentals

## Overview

A collection of foundational R programming scripts and supporting datasets covering programming concepts, data manipulation, statistical computing, data visualization and practical algorithm development.

This repository demonstrates hands-on experience with R programming and its applications in data analytics and scientific computing.

## Objectives

- Understand R programming fundamentals.
- Work with variables, data types and data structures.
- Implement conditional statements, loops and functions.
- Import and process multiple data formats.
- Perform descriptive statistical analysis.
- Explore and visualize datasets.
- Apply programming concepts to practical computational problems.

## Repository Modules

| Script | Description |
|---|---|
| `R_programming.R` | R programming fundamentals |
| `variables (3).R` | Variables and operators |
| `datatypes (3).R` | Data types and structures |
| `R_Control_Structure.R` | Conditional statements and loops |
| `function (4).R` | User-defined functions |
| `subsetting (7).R` | Data indexing and subsetting |
| `file_handling (5).R` | Multi-format data import and processing |
| `statistics (9).R` | Statistical computing |
| `visualization (3).R` | Data visualization |
| `ORF_finder.R` | Practical algorithm development using DNA sequences |

## Supporting Datasets

The `Data/` directory contains supporting datasets for programming, statistical computing and analytical practice.

The repository supports multiple data formats:

| Format | Application |
|---|---|
| CSV | Tabular data processing |
| TXT | Text and delimited data import |
| Excel | Spreadsheet data analysis |
| JSON | Structured data extraction |
| XML | Hierarchical data processing |
| HTML | Web data parsing |

The datasets cover general programming, healthcare, pharmaceutical and biological data exploration.

## Core Concepts

### Programming Fundamentals

- Variables and operators
- Vectors, matrices, lists and data frames
- Conditional statements
- Loops
- Functions
- Indexing and subsetting

### Data Handling

- Data import
- Data structure inspection
- Data manipulation
- Multi-format file processing
- Exploratory data analysis

### Statistical Computing and Visualization

- Statistical summaries
- Numerical data exploration
- Graphical data representation
- Interpretation of data patterns

## Practical Application: ORF Finder

The `ORF_finder.R` script demonstrates the application of foundational programming concepts to a biological sequence analysis problem.

The algorithm identifies candidate open reading frames in a supplied DNA sequence using string manipulation, conditional statements, functions and nested loops.

This educational implementation demonstrates practical problem-solving and algorithm development using R.

## Technologies Used

- R
- RStudio
- Base R
- readxl
- jsonlite
- xml2
- rvest
- tibble
- Git and GitHub

## Repository Structure

```text
R-Programming-Fundamentals/
├── Data/
├── ORF_finder.R
├── R_Control_Structure.R
├── R_programming.R
├── datatypes (3).R
├── file_handling (5).R
├── function (4).R
├── statistics (9).R
├── subsetting (7).R
├── variables (3).R
├── visualization (3).R
└── README.md
```

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/anuragyadav-ds/R-Programming-Fundamentals.git
cd R-Programming-Fundamentals
```

### Install Recommended Packages

```r
install.packages(c(
  "readxl",
  "jsonlite",
  "xml2",
  "rvest",
  "tibble"
))
```

### Run the Scripts

Open the repository in RStudio and select the desired R script.

Review and update any machine-specific file paths before executing the scripts.

For example:

```r
source("ORF_finder.R")
```

## Skills Demonstrated

| Skill | Application |
|---|---|
| R Programming | Computational scripting |
| Data Structures | Data organization and manipulation |
| Control Flow | Logical programming |
| Functions | Reusable code development |
| Data Processing | Multi-format data handling |
| Statistical Computing | Numerical data exploration |
| Data Visualization | Graphical representation |
| Algorithm Development | Practical problem-solving |

## Limitations

- The repository focuses on foundational R programming.
- Some scripts may require local file path adjustments.
- Dataset sources and licensing require further documentation.
- Automated testing is not currently implemented.

## Future Improvements

- Reproducible analytical workflows
- R Markdown reports
- Advanced exploratory data analysis
- Statistical hypothesis testing
- Tidyverse-based data manipulation
- Interactive dashboards using R Shiny
- Automated testing and dependency management

## Author

**Anurag Yadav**

M.Tech Bioinformatics | University of Hyderabad

Interests: Data Science, Data Analytics, Statistical Computing, Programming and Machine Learning.
