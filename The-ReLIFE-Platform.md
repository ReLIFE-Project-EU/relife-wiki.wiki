# The ReLIFE Platform

## Introduction

ReLIFE is an EU LIFE program project developed to accelerate building energy renovation across Europe. The platform is a web-based application that combines energy forecasting, financial analysis, and multi-criteria decision support to help users plan and evaluate renovation scenarios.

Three specialized tools serve different audiences, from individual homeowners to policymakers. Each tool draws on the same set of backend services but presents results at the appropriate level of detail for its users.

> [!NOTE]
> The platform is currently in active development. Core functionality is operational, while some features continue to evolve.

## Tools Overview

| Tool                                             | Audience                                          | Focus                                                              |
| ------------------------------------------------ | ------------------------------------------------- | ------------------------------------------------------------------ |
| **[Home Renovation Assistant (HRA)](Tool-1)**    | Homeowners, tenants, small building owners        | Single-building renovation with simplified guidance                |
| **[Portfolio Renovation Advisor (PRA)](Tool-2)** | Financial institutions, ESCOs, large-scale owners | Portfolio-level assessment with detailed financial analysis        |
| **[Renovation Strategy Explorer (RSE)](Tool-3)** | Policymakers, urban planners, researchers         | National/regional building stock analysis and strategy development |

See the individual tool pages for detailed workflows, inputs, and outputs.

## Backend Services

The platform integrates three backend services that work together:

```mermaid
graph LR
    A["User Input"] --> B["Forecasting Service"]
    B --> C["Financial Service"]
    B --> D["Technical Service"]
    C --> E["Ranked Scenarios &<br/>Recommendations"]
    D --> E
```

- **Forecasting Service** simulates building energy performance under present, 2030, and 2050 climate scenarios.
- **Financial Service** evaluates renovation economics: financial indicators, funding options, and risk assessment.
- **Technical Service** provides renovation measure specifications and ranks scenarios through Multi-Criteria Decision Analysis (MCDA).

Each tool combines these services differently depending on the user's needs. See the tool pages for specifics on how each service is used.

## How To Cite

If you use the ReLIFE platform or reference the project in your work, please cite it as follows:

```bibtex
@misc{relife2024,
  title        = {{ReLIFE}: Open-Source Platform and Services to Boost the Market
                  of Deep Building Energy Refurbishment in {Europe}},
  author       = {{Eurac Research} and {Ecoserveis} and {e-think} and
                  {CTIC Centro Tecnologico} and {IEECP} and
                  {National Technical University of Athens (NTUA)} and
                  {REVOLVE} and {TU Wien (EEG)}},
  year         = {2024},
  note         = {LIFE Programme, Grant Agreement No.\ 101167067
                  (LIFE-2023-CET). Co-funded by the European Union through
                  the European Climate, Infrastructure and Environment
                  Executive Agency (CINEA)},
  url          = {https://relife-project.eu/},
  howpublished = {\url{https://relife-project.eu/}}
}
```

## Acknowledgement

The ReLIFE project has received funding from the European Union's LIFE Programme under Grant Agreement No. 101167067 (LIFE-2023-CET), managed by the European Climate, Infrastructure and Environment Executive Agency (CINEA).

Views and opinions expressed are those of the author(s) only and do not necessarily reflect those of the European Union or CINEA. Neither the European Union nor CINEA can be held responsible for them.
