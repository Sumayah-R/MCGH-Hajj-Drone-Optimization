# MCGH-Hajj-Drone-Optimization
Source code and datasets for the research study
# MCGH for Drone-Based Medical Delivery during Hajj

## Overview

This repository contains the source code and datasets for the MCGH heuristic developed to support drone-based medical delivery during Hajj in Saudi Arabia. The experiments cover three geographical regions: Arafat, Mina, and AlMashair.

## Repository Contents

- **Arafat:** Source code and datasets for Arafat.
- **Mina:** Source code and datasets for Mina.
- **AlMashair:** Source code and datasets for AlMashair.

## Dataset Description

The healthcare facility datasets are based on data from the 1443 AH (2022) Hajj season.

| Region    | Hospitals | Healthcare Centers | Ambulance Centers | Total Facilities |
| --------- | --------: | -----------------: | ----------------: | ---------------: |
| Arafat    |         4 |                 46 |                18 |               68 |
| Mina      |         8 |                 27 |                25 |               60 |
| AlMashair |        12 |                 73 |                43 |              128 |

The AlMashair healthcare facility dataset combines the Mina and Arafat datasets. Duplicated facility coordinates were corrected using Google Maps.

For each region, three synthetic patient datasets were generated:

- **Small:** 500 patients.
- **Medium:** 1,000 patients.
- **Large:** 2,000 patients.

Patient locations were randomly generated within the geographical boundaries of each region. Demand weights were generated using a discrete uniform distribution ranging from 1 to 5 kg.

Patient–facility distances were estimated using Euclidean distance based on latitude and longitude coordinates.

## Experimental Settings

- Drone battery capacity: 777 Wh (100%).
- Different numbers of selected healthcare facilities and available drones.
- Three patient dataset sizes per region.

| Region    |  Small | Medium |  Large | Total Experiments |
| --------- | -----: | -----: | -----: | ----------------: |
| Arafat    |     15 |     15 |     15 |                45 |
| Mina      |     15 |     15 |     15 |                45 |
| AlMashair |     25 |     25 |     25 |                75 |
| **Total** | **55** | **55** | **55** |           **165** |

## Requirements

- Python 3
- Jupyter Notebook
- pandas
- openpyxl

## How to Run

1. Download and extract the compressed file.
2. Open the Jupyter Notebook corresponding to the desired region.
3. Ensure that all required CSV files are in the notebook's working directory.
4. Run all cells in the notebook.

## Output

The experimental results are automatically exported to the following Excel files:

- `MCGH_Arafat.xlsx`
- `MCGH_Mina.xlsx`
- `MCGH_AlMashair.xlsx`

Each output file includes execution time (seconds), patient coverage (%), average results for each dataset size, and overall averages.

## Citation

If you use the source code or datasets provided in this repository, please cite the associated research paper and the archived version of this repository.

The DOI will be added once the repository is archived on Zenodo.

## Statement of Use

The source code and datasets provided in this repository are intended for academic and research purposes, including reproducibility, benchmarking, and further research on drone-based medical delivery.

The patient datasets are synthetic and do not contain real patient information. The provided code and datasets are intended for experimental evaluation and have not been validated for real-world medical operations.

Users are requested to appropriately cite the associated research paper and this repository when using the code or datasets in their work.

## References
