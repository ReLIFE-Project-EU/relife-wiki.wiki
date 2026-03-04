# Baseline Reference Data

## Introduction
 
Baseline Reference Data consists of pre-compiled, infrequently updated datasets that describe the European building stock and its context. In ReLIFE, these datasets serve as the starting point for analyses and services: they provide harmonized assumptions for building archetypes, technology costs, climate indicators, and typical end-use energy needs. The baseline is designed to be consistent across EU-27, transparent in scope, and suitable for comparisons with evidence-based (“dynamic”) enhancements.
 
**[Go To Top](#top)**
 
## Sections
 
### Building stock (EU-27 archetype baseline)

The building stock dataset provides a harmonized description of buildings across all 27 EU Member States. Buildings are structured by sector and type, using a typology that supports consistent cross-country comparisons and downstream modelling.

<details>
  <summary><b>Building categories</b></summary>

| Sector | Categories |
|---|---|
| **Residential** | Single-family and terraced houses<br>Multifamily houses<br>Apartment blocks |
| **Service** | Offices<br>Trade<br>Education<br>Health<br>Hotels and restaurants<br>Other non-residential buildings |

</details>

* Residential buildings are represented as:
  * single-family and terraced houses,
  * multifamily houses,
  * apartment blocks.

* Service buildings are represented as:
  * offices,
  * trade,
  * education,
  * health,
  * hotels and restaurants,
  * other non-residential buildings.

To capture the effect of construction standards and renovation history, each building type is further differentiated by construction vintage classes:
* before 1945,
* 1945 – 1969,
* 1970 – 1979,
* 1980 – 1989,
* 1990 – 1999,
* 2000 – 2010,
* 2011 – 2023.

Each resulting building set (e.g., “Austrian multifamily houses, 1970–1979”) is characterized by a comprehensive parameter vector (currently ~65 parameters). These parameters cover, among others, geometry and size, construction and materials, thermal properties, energy demand for space heating, cooling, and domestic hot water, and selected occupancy/ownership descriptors. The intent is not to describe individual buildings, but to provide a representative baseline for statistical groups.

### Technology investment costs - Capital Expenditure (CAPEX) 
CAPEX data provides harmonized investment costs for common renovation measures and technologies across EU-27. These costs are used as baseline inputs for economic assessments and scenario analyses. Covered measures include (among others):
* envelope measures (wall, roof, floor insulation; window replacement),
* heating technologies (e.g., heat pump installation, condensing boiler installation),
* onsite generation and solar heat (PV systems, solar thermal panels).

### Technology operating costs - Operating Expenditure (OPEX)  
To be added.

### Climate indicators
To be added.

### Energy Performance Certificates & building registry baseline
In addition to EU-wide archetype baselines, ReLIFE analyses also rely on administrative building datasets where available (e.g., national Energy Performance Certificates (EPCs) and building registries). In the context of ReLIFE research workflows (including analyses related to EPC validity as a proxy for operational performance), these datasets act as a baseline description at the building record level.

Typical contents include:
* EPC information (e.g., label/class, calculated indicators, technology descriptors where available, validity periods),
* building registry attributes (e.g., construction year, building type, floor/heated area, number of dwellings/units, and other structural descriptors depending on the registry).

These sources are particularly valuable because they provide structured, standardized descriptors that are widely used in policy and professional practice. At the same time, they are not measurements of real operation; therefore they are often evaluated and complemented using dynamic data (e.g., metered time series) in dedicated workflows.

> [!NOTE]
> Access and licensing conditions for national registries and EPC datasets can differ substantially. ReLIFE documents dataset-specific terms in the metadata.

**[Go To Top](#top)**
 
## How To Cite
 
Write your content here
 
**[Go To Top](#top)**
 
## Authors And Reviewers
 
Write your content here
 
**[Go To Top](#top)**
 
## License
 
Write your content here
 
**[Go To Top](#top)**
 
## Acknowledgement
 
Write your content here
 
**[Go To Top](#top)**