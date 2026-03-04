# Baseline Reference Data

## Introduction
 
Baseline Reference Data consists of pre-compiled, infrequently updated datasets that describe the European building stock and its context. In ReLIFE, these datasets serve as the starting point for analyses and services: they provide harmonized assumptions for building archetypes, technology costs, <!-- climate indicators, --> and typical end-use energy needs. The baseline is designed to be consistent across EU-27, transparent in scope, and suitable for comparisons with evidence-based (“dynamic”) enhancements.
 
**[Go To Top](#top)**
 
## Sections
 
### Building stock (EU-27 archetype baseline)

The building stock dataset provides a harmonized description of buildings across all 27 EU Member States. Buildings are structured by sector and type, using a typology that supports consistent cross-country comparisons and downstream modelling.

| Sector | Categories used in ReLIFE|
|---|---|
| **Residential buildings** | Single-family and terraced houses<br>Multifamily houses<br>Apartment blocks |
| **Service buildings** | Offices<br>Trade<br>Education<br>Health<br>Hotels and restaurants<br>Other non-residential buildings |

To capture the effect of construction standards and renovation history, each building type is further differentiated by construction vintage classes:
| Vintage class | Years |
|---|---|
| 1 | before 1945 |
| 2 | 1945–1969 |
| 3 | 1970–1979 |
| 4 | 1980–1989 |
| 5 | 1990–1999 |
| 6 | 2000–2010 |
| 7 | 2011–2023 |

Each resulting building set (e.g., “Austrian multifamily houses, 1970–1979”) is characterized by a comprehensive parameter vector (currently ~65 parameters). These parameters cover, among others, geometry and size, construction and materials, thermal properties, energy demand for space heating, cooling, and domestic hot water, and selected occupancy/ownership descriptors. The intent is not to describe individual buildings, but to provide a representative baseline for statistical groups.

### Technology investment costs - Capital Expenditure (CAPEX) 
CAPEX data provides harmonized investment costs for common renovation measures and technologies across EU-27. These costs are used as baseline inputs for economic assessments and scenario analyses. Covered measures include (among others):
* envelope measures (wall, roof, floor insulation; window replacement),
* heating technologies (e.g., heat pump installation, condensing boiler installation),
* onsite generation and solar heat (PV systems, solar thermal panels).

### Technology operating costs - Operating Expenditure (OPEX)  
To be added.

<!-- ### Climate indicators -->
<!-- To be added. -->

### Energy Performance Certificates baseline
In addition to EU-wide archetype baselines, ReLIFE analyses also rely on administrative building datasets where available (e.g., national Energy Performance Certificates (EPCs) and building registries). In the context of ReLIFE research workflows (including analyses related to EPC validity as a proxy for operational performance), these datasets act as a baseline description at the building record level.

Typical contents include:
* EPC information (e.g., label/class, calculated indicators, technology descriptors where available, validity periods),
* building registry attributes (e.g., construction year, building type, floor/heated area, number of dwellings/units, and other structural descriptors depending on the registry).

These sources are particularly valuable because they provide structured, standardized descriptors that are widely used in policy and professional practice. At the same time, they are not measurements of real operation; therefore they are often evaluated and complemented using dynamic data (e.g., metered time series) in dedicated workflows.

> [!NOTE]
> Access and licensing conditions for national registries and EPC datasets can differ substantially. ReLIFE documents dataset-specific terms in the metadata.

**[Go To Top](#top)**
 
## How To Cite
 
When using Baseline Reference Data, please cite (i) the ReLIFE dataset entry (name + version), and (ii) the original upstream sources where applicable.

A recommended citation format is:

* ReLIFE Baseline Reference Data (Dataset Name), Version X.Y, accessed YYYY-MM-DD.

If a specific subsection is used (e.g., CAPEX assumptions or the building stock archetype table), cite that subsection explicitly in your text and include the dataset version in the reference list.

> [!NOTE]
> This section needs to be reviewed and is only a preliminary version!

**[Go To Top](#top)**
 
## Authors And Reviewers

This page and the associated datasets are maintained within the ReLIFE consortium. Dataset-specific ownership, reviewers, and contacts are listed in the metadata of each dataset entry.

| Dataset | Maintainer | Reviewer | Last review |
|---|---|---|---|
| Building stock | EURAC | TUW | 2026-03-04 |
| CAPEX | EURAC | TUW | 2026-03-04 |
| OPEX | EURAC | TUW | — |
| EPC | TUW | EURAC | — |

> [!NOTE]
> This section needs to be reviewed and is only a preliminary version!
 
**[Go To Top](#top)**
 
## License
 
Licensing depends on the underlying source. Wherever redistribution is permitted, ReLIFE publishes harmonized outputs with clear metadata describing:

* source and provenance,

* permitted use,

* access conditions,

* and any restrictions.

If a dataset is released openly through the platform, its license is stated explicitly on the dataset page (e.g., ODbL v1.0 for open releases). For restricted inputs (e.g., certain administrative registries), ReLIFE provides derived indicators and documentation in compliance with the applicable terms.

> [!NOTE]
> This section needs to be reviewed and is only a preliminary version!

**[Go To Top](#top)**
 
## Acknowledgement
 
This work is carried out within the ReLIFE project and is co-funded by the European Union (CINEA) under Grant Agreement No. **101167067**.

Co-funded by the European Union. Views and opinions expressed are however those of the author(s) only and do not necessarily reflect those of the European Union or CINEA. Neither the European Union nor CINEA can be held responsible for them.

> [!NOTE]
> This section needs to be reviewed and is only a preliminary version!
 
**[Go To Top](#top)**