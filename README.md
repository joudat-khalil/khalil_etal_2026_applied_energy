[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.4776435.svg)](https://doi.org/10.5281/zenodo.22718705)

# Soft-linking Integrated Assessment and Power System Models to Assess Grid Impacts of Economy-Wide Decarbonization: Insights from Mercosur+ Region

## Contents

- [Abstract](#abstract)
- [Journal Reference](#journal-reference)
- [Contributing Models](#contributing-models)
- [Data Reference](#data-reference)
- [Soft Linking Models](#soft-linking-models)


## Abstract

Modeling effective decarbonization pathways requires capturing their implications for  downstream systems, including reliable power grid operation. To examine how different economy-wide decarbonization strategies affect grid expansion and operation, we propose a soft-linked modelling framework combining a global integrated assessment model, Global Change Analysis Model (GCAM) and GridPath, a power system optimization model. GCAM evaluates long-term, multisectoral decarbonization pathways at relatively coarse spatiotemporal  resolution, while GridPath co-optimizes  capacity investments and hourly operations for electricity generation, storage, and transmission with unit-level technological detail. We apply this approach to the Mercosur+ region, which includes Argentina, Brazil, Chile, Uruguay and Paraguay, using a 35-region GCAM configuration that represents each of the Mercosur+ countries individually. This configuration is spatially aligned with GridPath, which balances electricity supply and demand at country level, while representing power plant operations at hourly resolution. We evaluate a reference scenario and two decarbonization pathways, one aligned with the region’s Nationally Determined Contributions and another targeting net zero emissions by 2050. Our findings show that economy-wide decarbonization reshapes both the electricity generation mix and the operational requirements of the power system. While both models project a transition toward low-carbon dominated electricity generation, the detailed GridPath representation highlights the importance of system flexibility, energy storage, dispatchable generation and cross-border electricity trade in supporting this transition. Achieving deep decarbonization involves coordinating infrastructure investments and system operations alongside low-carbon technology deployment. The proposed modeling framework provides an integrated perspective on technological and operational implications of the energy transition across sectors and spatiotemporal scales.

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
The economy-wide electricity demand  and associated CO2 emissions from GCAM are used as boundary conditions in GridPath and is necessary to produce these intermediate input files for GridPath.

### 1. System Load File
Electricity demand projections for GridPath are constructed by downscaling the annual-scale energy demand for buildings, industry and transport from GCAM into the month-hourly scale. Use DataFiles/GridPath/prep_load_gp.ipynb to prepare this file for each scenario.

### 2. Emission Cap File
Electricity sector’s annual CO₂ emissions from GCAM are also imposed as carbon-cap in GridPath. Electricity-sector carbon cap targets for GridPath are derived from GCAM's projected CO₂ emissions under each scenario. The following steps are applied:

- Extract GCAM's electricity sector emissions for each model period and aggregate by the region
- Convert GCAM emissions from million metric tonnes of carbon (MtC) to million metric tonnes of CO₂ (MtCO₂) using the molecular weight ratio 44/12
- Convert emissions from MtCO₂ to metric tonnes of CO₂ (tCO₂) by multiplying by 10⁶
- Assign the aggregated emissions as scenario-specific, system-wide carbon cap targets for GridPath in each model period

[↑ Back to Contents](#contents)
