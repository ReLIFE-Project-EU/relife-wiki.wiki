---
title: "{Technical Service}"
---
 
## Introduction

The Technical Service is a comprehensive, data-driven framework designed to support the implementation of deep renovation measures in buildings. By integrating technical, financial, and market insights, it provides stakeholders with actionable information to assess the suitability, performance, and added value of renovation strategies.

The service is organised into three interconnected components:

* **Technical Sheets** – A structured archive that standardises each renovation measure by capturing key performance, cost, and environmental parameters.
* **Multi-Criteria Decision Analysis (MCDA)** – A decision-support module that scores and ranks renovation measures across five performance pillars using the TOPSIS method.
* **Building Stock Analysis** – A large-scale analysis component that estimates the potential impact of renovation measures at regional or national levels.

**[Go To Top](#top)**

## Sections

### Technical Sheets

To ensure a consistent and transparent basis for evaluating and comparing renovation options, each measure is documented in a standardised Technical Sheet. Measures are grouped into three categories:

* **Building Envelope** (e.g., wall, roof, and floor insulation)
* **HVAC Systems** (e.g., heat pumps, condensing boilers)
* **On-site Renewables** (e.g., photovoltaic systems, solar thermal collectors)

Each Technical Sheet follows a structured template covering the following sections:

| Section | Description |
|---|---|
| Description | Brief overview of the measure and its main purpose |
| Application | Where and how the measure can be applied |
| Generic Information | Key background details, including benefits and limitations |
| Advantages | Strengths and positive aspects of the measure |
| Disadvantages | Potential limitations, risks, or drawbacks |
| Technical Information | Performance data such as efficiency, durability, and energy impact |
| Embodied Carbon | Environmental footprint associated with producing or implementing the measure |
| Installation Data | Requirements, duration, and complexity of installation |
| Maintenance Data | Expected maintenance needs, frequency, and associated costs |
| Cost of Labor and Materials | Estimate of the financial resources required for implementation |

This archive offers consistent and comprehensive technical information to homeowners, building managers, and engineers, facilitating the assessment and comparison of different renovation technologies.

---

### Multi-Criteria Decision Analysis (MCDA)

The MCDA module helps stakeholders evaluate and prioritize renovation options by integrating environmental, economic, and technical considerations into a structured decision-making process. The framework is structured around **five key performance pillars**:

1. **Energy Efficiency** – Evaluates the energy performance of the building envelope, windows, and heating and cooling systems.
2. **Renewable Energy Integration** – Evaluates the extent to which solar and RES-generated energy covers critical building energy needs.
3. **Sustainability & Environmental Impact** – Evaluates the carbon footprint based on energy needs and building materials.
4. **User Comfort** – Evaluates occupant comfort based on indoor temperature and humidity conditions.
5. **Financial Viability** – Evaluates the overall viability of investments based on a variety of financial indicators.

#### Method: TOPSIS

The MCDA module employs the **Technique for Order Preference by Similarity to Ideal Solution (TOPSIS)** to score and rank renovation measures. The method follows these steps:

1. **Normalisation** – Each criterion is transformed onto a 0–100 scale using min-max normalisation.
2. **Weighted normalised matrix** – Normalised values are multiplied by their assigned weights.
3. **Ideal and anti-ideal solutions** – The best and worst performing values across all alternatives are identified.
4. **Distance measures** – The Euclidean distance of each alternative from both the ideal and anti-ideal solutions is calculated.
5. **Relative closeness and ranking** – A closeness score (0–1) is assigned to each alternative; the alternative with a score closest to 1 is the most preferable.

#### Evaluation Criteria

**Pillar 1: Energy Efficiency**
* **1.1 Building Envelope Performance** – U-value (W/m²·K) of renovated walls, roofs, and floors. Lower is better.
* **1.2 Windows Performance** – U-value of windows. Lower is better.
* **1.3 Heating Systems Performance** – Coefficient of Performance (COP) or seasonal efficiency (%). Higher is better.
* **1.4 Cooling Systems Performance** – Seasonal Energy Efficiency Ratio (SEER). Higher is better.

**Pillar 2: Renewable Energy Integration**
* **2.1 Solar Thermal Coverage** – Percentage of annual domestic hot water demand met by a solar thermal system. Higher is better.
* **2.2 On-site RES Coverage** – Percentage of total building energy demand covered by on-site photovoltaic generation. Higher is better.
* **2.3 Net Energy Export to Grid** – Annual excess electricity generated and exported to the utility grid (kWh/year). Higher is better.

**Pillar 3: Sustainability & Environmental Impact**
* **3.1 Embodied Carbon of Materials** – Total GHG emissions from material extraction, transport, and manufacturing (kgCO₂e/m²).
* **3.2 Global Warming Potential (GWP)** – Operational GHG emissions from building energy use (kgCO₂e/m²·year).

**Pillar 4: User Comfort**
* **4.1 Thermal Comfort – Air Temperature** – Percentage of occupied hours within the acceptable indoor air temperature range.
* **4.2 Thermal Comfort – Humidity** – Percentage of occupied hours within the acceptable indoor relative humidity range.

**Pillar 5: Financial Viability**
* **5.1 Initial Investment (CAPEX)** – Total upfront capital required to implement the renovation.
* **5.2 Annual Operating Cost (OPEX)** – Yearly costs for energy, maintenance, and system servicing.
* **5.3 Internal Rate of Return (IRR)** – Discount rate that makes the Net Present Value equal to zero. Higher is better.
* **5.4 Net Present Value (NPV)** – Present value of all future cash flows generated by the renovation, discounted at a predefined rate.
* **5.5 Payback Period** – Time required to recover the initial investment through operational savings.
* **5.6 After Renovation Value (ARV)** – Estimated market value of the property following renovation.

#### Criteria Weighting Schemes

To reflect the differing priorities of various user profiles, the MCDA employs a **persona-based weighting model**. Three representative personas are defined:

| Persona | Priority Focus |
|---|---|
| **Environmentally Conscious** | Embodied carbon, GWP, solar thermal and RES coverage |
| **Comfort-Driven** | Thermal comfort (air temperature and humidity), envelope and system performance |
| **Cost-Optimization Oriented** | CAPEX, OPEX, IRR, NPV, Payback Period, ARV |

For stakeholders not represented by an existing persona, the **Analytic Hierarchy Process (AHP)** can be used to derive custom pillar weights through structured pairwise comparisons.

---

### Building Stock Analysis

The Building Stock Analysis component supports public authorities, policymakers, and energy communities in estimating the energy performance and renovation potential of building stocks at national or regional scales.

**Methodology overview:**

1. **Building stock characterisation** – The existing building stock is described using archetypes defined by climatic zone, construction period, floor area, and HVAC system type. Statistical datasets (e.g., Eurostat, EU Building Stock Observatory, National Census) are integrated to ensure national representativeness.

2. **Scenario generation** – Stakeholders define the percentage of buildings within each archetype to be renovated. The Forecasting Service then simulates each archetype using a set of predefined renovation packages (e.g., insulation upgrades, window replacements, HVAC improvements, PV systems). Where multiple renovation pathways exist, the MCDA framework can be applied to identify the most suitable package.

3. **Evaluation criteria** – Simulation outputs are translated into the following metrics per scenario:
   * Total investment (€) required for the renovation package
   * Annual energy cost savings (€)
   * Annual reduction in energy consumption (kWh)
   * CO₂ emissions before and after renovation (Megatons)
   * Total and per-building CO₂ emission reduction

Results should be interpreted as **indicative trends** guiding strategic decision-making, rather than as prescriptive recommendations for specific buildings.

---

### Data Requirements

The Technical Service relies on three categories of data inputs:

* **Technical Sheets data** – Performance parameters, cost breakdowns, embodied carbon values, and installation data for each renovation measure, sourced from the literature and market data.
* **MCDA data** – Values for all evaluation criteria across the five pillars, sourced primarily from the Forecasting Service outputs and user inputs.
* **Building Stock Analysis data** – Distribution of the national or regional building stock by construction period, typology, and climatic zone, complemented by statistical datasets from Eurostat and national censuses.

---

### Demonstration

An indicative demonstration was conducted using the **Greek residential building stock**, focusing on Single-Family Houses (SFHs) and Multi-Family Houses (MFHs) across different climatic zones and construction periods.

**Example scenario – Moderate renovation path (2030 horizon):**

* **Target**: 40% of SFHs built between 1946–1970 in Climate Zone B (~103,690 units, ~5.2% of the national stock)
* **Renovation packages compared**:
  * *Package 1 – Envelope Improvements*: 70 mm EPS wall insulation + replacement of existing windows with double-glazed units
  * *Package 2 – System Replacement*: Installation of a 4 kW air-to-water heat pump
* **Evaluation**: Performed using the financially oriented persona (Cost-Optimization Oriented)
* **Result**: Package 1 outperformed Package 2 with a TOPSIS closeness score of **0.6746 vs 0.3254**, reflecting the higher financial attractiveness of envelope-focused measures. Package 2 would score higher under a comfort- or environment-oriented persona.

The aggregated energy, financial, and environmental impacts of the winning package across the ~103,000 targeted buildings confirm the capability of the Technical Service to translate individual building analyses into large-scale, evidence-based renovation strategies.

**[Go To Top](#top)**

## How To Cite

Write your content here

**[Go To Top](#top)**

## Authors

This wiki page was authored by the **Decision Support Systems Laboratory (DSS Lab)** at the **National Technical University of Athens (NTUA)**, as part of the ReLIFE project (Grant Agreement No. 101167067), co-funded by the European Union under the LIFE23-CET Programme.

**[Go To Top](#top)**

## License

This work is licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0).

You are free to share and adapt this material for any purpose, provided appropriate credit is given to the authors and the ReLIFE project. The ReLIFE project has received funding from the European Union's LIFE programme under Grant Agreement No. 101167067.

**[Go To Top](#top)**

## Acknowledgement

This wiki page is based on the work carried out in the context of the ReLIFE project, which has received funding from the European Union's LIFE programme (LIFE-CET) under Grant Agreement No. 101167067.

The content is derived from results produced by the ReLIFE Consortium, which consists of: EURAC, TUW, IEECP, ECOSERVEIS, e-think, REVOLVE, NTUA, and CTIC.

Views and opinions expressed are those of the authors only and do not reflect those of the European Union or CINEA. Neither the European Union nor the granting authority can be held responsible for them.

**[Go To Top](#top)**
