# MCGH for Drone-Based Medical Delivery during Hajj

## Overview

This repository contains the source code and datasets for the MCGH heuristic developed to support drone-based medical delivery during Hajj in Saudi Arabia. The experiments cover three geographical regions: Arafat, Mina, and AlMashair.

## Repository Contents

- **Arafat:** Source code and datasets for Arafat.
- **Mina:** Source code and datasets for Mina.
- **AlMashair:** Source code and datasets for AlMashair.

## Dataset Description

The healthcare facility datasets are based on data from the 1443 AH (2022) Hajj season.

| Region | Hospitals | Healthcare Centers | Ambulance Centers | Total Facilities |
|---|---:|---:|---:|---:|
| Arafat | 4 | 46 | 18 | 68 |
| Mina | 8 | 27 | 25 | 60 |
| AlMashair | 12 | 73 | 43 | 128 |

The AlMashair healthcare facility dataset combines the Mina and Arafat datasets. Duplicated facility coordinates were corrected using Google Maps.

For each region, three synthetic patient datasets were generated:

- **Small:** 500 patients.
- **Medium:** 1,000 patients.
- **Large:** 2,000 patients.

Patient locations were randomly generated within the geographical boundaries of each region. Demand weights were generated using a discrete uniform distribution ranging from 1 to 5 kg.

Patient–facility distances were estimated using Euclidean distance based on latitude and longitude coordinates.

The CSV files include patient information, facility-to-patient information, and patient-to-facility information required by the heuristic.

## Data Sources

The original healthcare facility data and geographical information were obtained from the following sources:

1. **Ministries and Government Agencies – Arafat (2022).** Available online: [http://www.scouts.org.sa/haj/pdf/2022/arafat22.pdf](http://www.scouts.org.sa/haj/pdf/2022/arafat22.pdf) (accessed on September 15, 2022).

2. **Ministries and Government Agencies – Mina (2022).** Available online: [http://www.scouts.org.sa/haj/pdf/2022/mina22.pdf](http://www.scouts.org.sa/haj/pdf/2022/mina22.pdf) (accessed on September 15, 2022).

3. **Google Maps.** Available online: [https://maps.google.com/](https://maps.google.com/) (accessed in July 2022).

The patient datasets are synthetically generated and are not obtained from actual patient records.

## Code Information

The MCGH heuristic is implemented in Python and provided as Jupyter Notebook files for the three geographical regions.

The implementation includes:

- Loading and validating the input datasets.
- Selecting healthcare facilities.
- Assigning patients to selected facilities.
- Allocating drones to facilities.
- Assigning patient demands to drones while considering battery capacity.
- Calculating performance metrics.
- Automatically exporting experimental results to Excel files.

The `run_mcgh_experiments()` function executes the experimental configurations for the selected region and dataset sizes.

## Methodology

### Data Preparation

1. Collect healthcare facility data for Arafat and Mina.
2. Correct duplicated facility coordinates using Google Maps.
3. Combine the Arafat and Mina facility datasets to construct the AlMashair dataset.
4. Generate synthetic patient locations within the geographical boundaries of each region.
5. Generate patient demand weights ranging from 1 to 5 kg.
6. Estimate patient–facility distances using Euclidean distance.

### Heuristic Implementation

The MCGH heuristic follows a greedy approach to facility selection and demand assignment. The main implementation steps are:

1. Rank candidate facilities according to their total potential demand coverage.
2. Select facilities while considering facility capacity and patient assignments.
3. Reassign patients to selected facilities based on energy requirements and capacity constraints.
4. Allocate available drones to facilities according to their remaining requested demands.
5. Assign patient demands to drones while respecting battery capacity constraints.
6. Calculate demand coverage and execution time.

## Experimental Settings

- Drone battery capacity: 777 Wh (100%).
- Different numbers of selected healthcare facilities (p) and available drones (|K|).
- Three patient dataset sizes per region.

| Region | Small | Medium | Large | Total Experiments |
|---|---:|---:|---:|---:|
| Arafat | 15 | 15 | 15 | 45 |
| Mina | 15 | 15 | 15 | 45 |
| AlMashair | 25 | 25 | 25 | 75 |
| **Total** | **55** | **55** | **55** | **165** |

## Requirements

- Python 3
- Jupyter Notebook
- pandas
- openpyxl
- matplotlib

The required packages can be installed using:

```bash
pip install notebook pandas openpyxl matplotlib
```

## How to Run

1. Download and extract the compressed file.
2. Install the required Python packages.
3. Open the Jupyter Notebook corresponding to the desired region.
4. Ensure that all required CSV files are in the notebook's working directory.
5. Run all cells in the notebook.

The following function executes all experimental configurations for the three patient dataset sizes:

```python
assignments = run_mcgh_experiments()
```

To execute experiments for a specific dataset size, for example, 1,000 patients:

```python
assignments = run_mcgh_experiments(patient_counts=(1000,))
```

No external Excel template is required.

## Output

The experimental results are automatically exported to the following Excel files:

- `MCGH_Arafat.xlsx`
- `MCGH_Mina.xlsx`
- `MCGH_AlMashair.xlsx`

Each output file includes:

- Patient dataset size.
- Number of selected healthcare facilities.
- Number of available drones.
- Execution time (seconds).
- Demand coverage (%).
- Average results for each dataset size.
- Overall averages.

Demand coverage is calculated as the percentage of the total patient demand weight served by drones relative to the total patient demand weight.

Execution time may vary depending on the hardware and software environment.

## Statement of Use

The source code and datasets provided in this repository are intended for academic and research purposes, including reproducibility, benchmarking, and further research on drone-based medical delivery.

The patient datasets are synthetic and do not contain real patient information. The provided code and datasets are intended for experimental evaluation and have not been validated for real-world medical operations.

Users are requested to appropriately cite the associated research paper and this repository when using the code or datasets in their work.

## License

The applicable license will be specified in the LICENSE file. Third-party data remain subject to the terms and conditions of their original sources.

## Contribution Guidelines

Suggestions, bug reports, and feedback are welcome through the GitHub Issues section of this repository.

## Citation

If you use the source code or datasets provided in this repository, please cite the associated research paper and the archived version of this repository.

**Research paper:** [Full bibliographic reference].

**Repository DOI:** https://doi.org/10.5281/zenodo.25152825
