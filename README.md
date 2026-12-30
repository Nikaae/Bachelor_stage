# Bachelor_stage
# XMM-Newton FXT Search & Validation
Code for processing XMM-Newton PN data, generating exposure maps, searching for fast X-ray transient (FXT) candidates, and running statistical validation for my thesis.

## Repository Structure
- `Process/` Contains code for downloading and processing data
- `Search/` Contains the search algorithm
- `Filter/` Contains code for filtering candidates with catalogues 
- `fxts_data/obsids_csv_list/` — Observation ID lists used by the pipeline

## Data & Pipeline Notes
Large archive products (PPS/ODF `.tar`/`.gz` files) and generated `.fits` products are excluded from this repository.
- **PPS:** Provides PN event files used for event filtering, imaging, and time-window slicing.
- **ODF:** Processed with `odfingest`, `cifbuild`, and `atthkgen` to build `ccf.cif` and `AttHk.ds` for exposure map generation (`eexpmap`).

## Requirements
- Python 3 (`numpy`, `pandas`, `astropy`, `astroquery`)
- XMM-Newton SAS and HEASoft (for exposure mapping and source detection steps)

## Usage
1. Configure local data/output paths in the script.
2. Run the pipeline / search scripts on your target observation lists.
