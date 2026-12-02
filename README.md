[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.4776435.svg)](https://doi.org/10.5281/zenodo.22718705)

# Soft-linking Economy-wide and Power System Models to Assess Grid Impacts of Deep-decarbonization in Mercosur+

## Contents

- [Abstract](#abstract)
- [Journal Reference](#journal-reference)
- [Contributing Models](#contributing-models)
- [Data Reference](#data-reference)
- [Soft Linking Models](#soft-linking-models)


## Abstract

Evaluating the grid-level implications of deep-decarbonization strategies is strengthened by coupling economy-wide and power system models. However, applications of such integrated frameworks remain limited in several world regions, including Latin America. Here, we develop a coupled modeling framework for Mercosur+, comprising Argentina, Brazil, Chile, Uruguay, and Paraguay. We develop a version of the Global Change Analysis Model (GCAM) that represents Mercosur+ countries individually alongside 32 other world regions, and soft-link this economy-wide model with GridPath, a power system model. GCAM simulates electricity demand, generation, and associated emissions while accounting for broader energy, economic, land, water, and climate interactions at annual and technology-level resolution. GCAM’s projections of electricity demand and emissions serve as boundary conditions for GridPath, which co-optimizes generation capacity, storage, transmission investments, and hourly operations at plant levels. We evaluate two decarbonization pathways—one aligned with the region's Nationally Determined Contributions and another targeting net-zero emissions by 2050—against a reference scenario. Results highlight the central role of the power sector in regional decarbonization, driven by transport and industrial electrification. Both models project a transition toward renewable-dominated electricity systems but differ in their projected technology mixes. By 2050, GCAM projects a greater share of solar generation, whereas GridPath projects larger contributions from hydropower and wind. These differences highlight how model formulations and spatial and temporal representations of electricity grids and renewable resources can influence the projected roles of individual technologies. Our findings demonstrate the value of coupling economy-wide and power system models to better understand regional electricity transitions.

[↑ Back to Contents](#contents)

## Journal Reference
Paper Citation

[↑ Back to Contents](#contents)

## Contributing Models
This section provides details regarding the models we ran as part of this study.

**Table 1:** Model repository and DOI links.
| Model | Version | Link |
|:---|:---|:---|
| GCAM-LAC | v6 | https://doi.org/10.5281/zenodo.3897519 |
| GridPath | v0.8.2 | https://github.com/sylvan-energy/gridpath/tree/v0.8.2 |

[↑ Back to Contents](#contents)

## Data Reference

### 1. Input Data
#### File Modification and Replacement
For the Mercosur+ study, we replaced some of default files in GCAM with modified files listed in [Table 2](#table-2) to better represent dynamics of the region. This includes separating Paraguay and Chile as an individual GCAM region and adding socioeconomic data and technoeconomic parameters for Chile in GCAM, etc. 

<a id="table-2"></a>
**Table 2:** Files replaced in GCAM for model modifications.
| File Category | Directory | Repository|
|:------|:------|:------|
|Input files | gcam_data/extdata| Zenodo
|Configuration files | DataFiles/GCAM/Input | GitHub
|Modified XML files | gcam_data/xml | Zenodo

Input files for running GridPath are available at gridpath_inputs/csvs folder along with the scenario setup file (scenarios_mercosur.csv).

### 2. Figure Scripts
We also provide scripts (/Figures) for reproducing key figures in our paper. Before running each script, make sure you have changed all the directories according to your data and file locations. You can change your desired output locations in the scripts.

### 3. Output Data
For broader use, we provide output dataset from model runs for all scenarios in the zenodo repository.

[↑ Back to Contents](#contents)

## Soft Linking Models
Economy-wide electricity demand and associated CO2 emissions from GCAM serve as boundary conditions in GridPath and are processedto generate required intermediate input files for GridPath.

### 1. System Load File
Electricity demand projections for GridPath are constructed by downscaling GCAM's annual-scale energy demand projections for the buildings, industry and transport sectors into month-hourly demand profiles. Use DataFiles/GridPath/prep_load_gp.ipynb to prepare this file for each scenario.

### 2. Emission Cap File
GCAM's projected electricity-sector CO₂ emissions are used to establish scenario-specific carbon cap targets for GridPath. The following steps are applied:

- Extract GCAM's electricity sector emissions for each model period and aggregate across the selected region
- Convert GCAM emissions from million metric tonnes of carbon (MtC) to million metric tonnes of CO₂ (MtCO₂) using the molecular weight ratio 44/12
- Convert emissions from MtCO₂ to metric tonnes of CO₂ (tCO₂) by multiplying by 10⁶
- Assign the aggregated emissions as scenario-specific, system-wide carbon cap targets for GridPath in each model period

[↑ Back to Contents](#contents)
