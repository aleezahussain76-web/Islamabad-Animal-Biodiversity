# Islamabad-Animal-Biodiversity
Exploratory analysis of animal biodiversity in Islamabad, Pakistan, using GBIF occurrence records, Python and data visualisation.
# Animal Biodiversity in Islamabad, Pakistan

### An Exploratory Analysis of GBIF Occurrence Records Using Python

**Independent Biodiversity Data Analysis Project**

**Author:** Aleeza Hussain  
**Academic Background:** BS Zoology

---

## Project Overview

This project explores animal biodiversity occurrence records from Islamabad Capital Territory, Pakistan, using data obtained from the [Global Biodiversity Information Facility (GBIF)](https://www.gbif.org/).

Using Python, the analysis examines recorded species richness, taxonomic composition, annual occurrence patterns, frequently recorded species and the geographic distribution of available observations.

The project demonstrates the application of data cleaning, exploratory data analysis and visualisation to publicly available biodiversity data.

## Study Area and Research Questions

**Study area:** Islamabad Capital Territory, Pakistan  
**Study period:** 2020–2025

The project investigates:

1. How many unique animal species are represented in the dataset?
2. Which taxonomic classes have the highest recorded species richness?
3. How do occurrence records vary across observation years?
4. Which species have the highest number of occurrence records?
5. How are available occurrence records geographically distributed?

## Data Source

The primary dataset was obtained from GBIF.

- Data type: Animal occurrence records
- Geographic focus: Islamabad Capital Territory
- Study period: 2020–2025
- Download DOI: https://doi.org/10.15468/dl.vsuyua

**Citation**

GBIF.org (11 November 2026). GBIF Occurrence Download. https://doi.org/10.15468/dl.vsuyua

The original GBIF download is not included in this repository. The DOI identifies the source dataset.

## Dataset Overview

| Measurement | Value |
|---|---:|
| Total occurrence records | 86,278 |
| Species-level occurrence records | 85,196 |
| Unique animal species | 493 |
| Records with valid dates | 85,388 |
| Records with missing dates | 890 |

### Species richness by taxonomic class

| Taxonomic class | Unique species |
|---|---:|
| Aves | 368 |
| Insecta | 86 |
| Mammalia | 18 |
| Reptilia | 11 |
| Arachnida | 6 |
| Amphibia | 3 |
| Malacostraca | 1 |
| **Total** | **493** |

## Tools and Technologies

- **Python** — data processing and analysis
- **Pandas** — data cleaning and tabular analysis
- **Matplotlib** — data visualisation
- **Google Colab** — computational environment

## Methodology

The analysis followed these steps:

1. Obtained animal occurrence records from GBIF.
2. Inspected the dataset and selected relevant taxonomic, temporal and geographic variables.
3. Removed unnecessary columns and corrected column names.
4. Examined missing species names and filtered species-level records.
5. Converted Excel serial date values from the source `day` column into standard dates and extracted observation years.
6. Standardised an apparent taxonomic hierarchy inconsistency: 28 records initially labelled as `Squamata` in the class column were assigned to class `Reptilia` and order `Squamata` in the working dataset.
7. Calculated species richness, annual occurrence records and species-by-year summaries.
8. Generated visualisations to explore taxonomic, temporal and geographic patterns.

The original downloaded dataset was kept separate from the corrected working analysis dataset.

## Results and Visualisations

Six visualisations were produced.

### 1. Annual Animal Occurrence Records

The number of GBIF occurrence records varied across the study period. The highest number was documented in 2023 (18,613), while 2022 had the lowest (9,176).

![Annual occurrence records](figures/yearly_occurrence_records.png)

### 2. Unique Species Recorded Each Year

This figure compares the number of unique animal species represented in the records for each observation year.

![Unique species by year](figures/unique_species_by_year.png)

### 3. Species Richness by Taxonomic Class

Aves represented the highest recorded species richness, with 368 unique species. Reptilia includes the 11 species previously labelled under Squamata in the class column.

![Species richness by taxonomic class](figures/species_richness_by_group.png)

### 4. Annual Species Richness by Taxonomic Class

This visualisation compares unique recorded species within each taxonomic class across the study period.

![Species by taxonomic class and year](figures/species_by_group_and_year.png)

### 5. Top 10 Most Frequently Recorded Species

This figure identifies the ten species with the highest number of occurrence records in the downloaded dataset.

![Top ten recorded species](figures/top_10_recorded_species.png)

### 6. Geographic Distribution of Occurrence Records

The geographic visualisation displays available occurrence coordinates across the study area.

![Geographic distribution](figures/geographic_distribution.png)

## Key Observations

- The dataset represented 493 unique animal species.
- Aves had the highest recorded species richness.
- Occurrence-record numbers varied across 2020–2025.
- Taxonomic standardisation was necessary for the reptile records.
- Geographic coordinates provided a spatial overview of documented observations.

## Limitations

This analysis is based on available GBIF occurrence records and has several limitations:

- **Sampling bias:** Records depend on where and when observations were collected.
- **Reporting effort:** Differences in annual records may reflect changes in observation and data submission.
- **Missing data:** Some records lacked dates or geographic coordinates.
- **Taxonomic inconsistencies:** The downloaded records contained apparent inconsistencies in taxonomic hierarchy.
- **Incomplete coverage:** The dataset does not necessarily represent all animal species present in Islamabad.

Occurrence records are not direct estimates of population abundance. Similarly, differences between years should not be interpreted as population trends.

## Repository Structure

```text
Islamabad-Animal-Biodiversity/
│
├── README.md
├── Islamabad_Biodiversity_Analysis.ipynb
│
├── figures/
│   ├── yearly_occurrence_records.png
│   ├── unique_species_by_year.png
│   ├── species_richness_by_group.png
│   ├── species_by_group_and_year.png
│   ├── top_10_recorded_species.png
│   └── geographic_distribution.png
│
└── results/
    ├── project_summary.csv
    ├── yearly_occurrence_records.csv
    └── species_year_records.csv
```

## Reproducibility

The analysis notebook is provided as an `.ipynb` file.

To reproduce the analysis:

1. Access the original GBIF occurrence download using the DOI above.
2. Download the occurrence dataset.
3. Open the notebook in Google Colab.
4. Upload the source dataset using the filename or path expected by the notebook.
5. Run the notebook cells in sequence.

Processed summary tables and visualisations are available in the `results/` and `figures/` directories.

## Author

**Aleeza Hussain**  
BS Zoology Graduate | Independent Biodiversity Data Analysis

**Areas of Interest:** Zoology, Biodiversity, Molecular Biology, Genetics and Python for Biology.
