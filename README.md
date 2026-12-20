# Satellite Based Inference for Disaster Induced Power Outages Using Daily Nighttime Light Observations

## Overview

This repository documents a computational framework for detecting and estimating disaster-induced power outages using daily satellite nighttime light observations.

The methodology integrates a physically motivated representation of nighttime light attenuation with a two-stage machine learning framework that accounts for variations in satellite coverage, background radiance, and moonlight conditions.

The framework first identifies outage conditions and then estimates the fraction of customers without electricity. It relies on hazard-independent satellite-derived inputs, enabling scalable power outage monitoring across geographic regions, including areas without conventional outage reporting systems.

The methodology was trained and validated using data from Hurricanes Irma (2017), Michael (2018), Ida (2021), and Ian (2022).

Additional out-of-sample evaluations include Public Safety Power Shutoffs in Humboldt County, California, and Hurricane Fiona (2022) in Puerto Rico. Applications to the 2023 Türkiye and 2025 Myanmar earthquakes illustrate the framework's potential in data-scarce regions.

## Publication

Arora, P., Ceferino, L., & Dobler, G. (2026).
Satellite based inference for disaster induced power outages using daily nighttime light observations.
*npj Natural Hazards*.

**DOI:** https://doi.org/10.1038/s44304-026-00270-z

## Code and Data

The Python implementation, training and testing datasets, trained models, and associated results are publicly available through the NSF-supported DesignSafe Data Depot.

**Code and data archive:** https://doi.org/10.17603/ds2-a8cv-yc65

**DesignSafe Project:** PRJ-6056 — Power Outage Prediction Utilizing Satellite-based Nightlights Decay.

**Archived version:** Version 5.

### Archive Structure

- `README.pdf`: Documentation describing the computational workflow and archive contents.
- `Scripts/`: Python scripts for model training, testing, and visualization.
- `Input/`: Training and testing datasets, including applications to Puerto Rico, Myanmar, and Türkiye.
- `Output/`: Model predictions and files used to reproduce the figures in the publication.

### Getting Started

1. Access the DesignSafe archive using the DOI above.
2. Download the required scripts and datasets.
3. Consult the README.pdf for instructions on model training, testing, and reproduction of the published results.

## Funding and Acknowledgments

This research was supported by:

- National Science Foundation (NSF), Award No. CMMI-2529327.
- Pacific Gas and Electric Company (PG&E).
- NYU Tandon School of Engineering Fellowship.

The authors also acknowledge the computational resources, services, and technical support provided by NYU IT High Performance Computing.

## License

The DesignSafe archive is publicly available under the Open Data Commons Attribution license (ODC-By).

Please consult the original archive and any accompanying software licensing terms before reusing or redistributing the materials.

## Maintenance Status

This repository documents the research software associated with the 2026 publication and provides access to the archived code and data to facilitate research dissemination and reproducibility.

## Citation

If you use this code, data, or methodology in your research, please cite:

Arora, P., Ceferino, L., & Dobler, G. (2026).
Satellite based inference for disaster induced power outages using daily nighttime light observations.
*npj Natural Hazards*.
https://doi.org/10.1038/s44304-026-00270-z

Please also cite the associated code and data archive:

Arora, P., & Ceferino, L. (2025).
Power Outage Prediction Utilizing Satellite-based Nightlights Decay (Version 5).
DesignSafe-CI.
https://doi.org/10.17603/ds2-a8cv-yc65

## Research Group

[Disaster Risk Analysis Lab](https://disasterrisklab.berkeley.edu/)  
Department of Civil and Environmental Engineering  
University of California, Berkeley
