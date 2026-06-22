# The ReLIFE Platform

## Introduction

The ReLIFE Platform is the web-based user interface that brings the ReLIFE Tools together in a single application and connects them to the underlying Services.

The architecture follows a layered model:

- **Services** are the foundational building blocks. They handle the heavy computation: energy simulation, financial modelling, and multi-criteria decision analysis.
- **Tools** are the user-facing features built by composing those Services. Each Tool targets a specific audience and combines the Services in a way that fits that audience's needs.
- **Platform** is the web-based UI layer that hosts the Tools and gives users a coherent, integrated experience.

> [!NOTE]
> The platform is currently in active development. Core functionality is operational, while some features continue to evolve.

![ReLIFE Platform, Tools, and Services diagram](imgs/platform-tools-services.png)

*High-level view of the ReLIFE Platform, the three user-facing Tools, and the shared Services that support them.*

## Tools Overview

The platform exposes three Tools for distinct user groups:

| Tool                                             | Audience                                          | Focus                                                              |
| ------------------------------------------------ | ------------------------------------------------- | ------------------------------------------------------------------ |
| **[Home Renovation Assistant (HRA)](Tool-1)**    | Homeowners, tenants, small building owners        | Single-building renovation with simplified guidance                |
| **[Portfolio Renovation Advisor (PRA)](Tool-2)** | Financial institutions, ESCOs, large-scale owners | Portfolio-level assessment with detailed financial analysis        |
| **[Renovation Strategy Explorer (RSE)](Tool-3)** | Policymakers, urban planners, researchers         | National/regional building stock analysis and strategy development |

Current implementation status in the web UI:

| Tool | Current availability |
| ---- | -------------------- |
| **HRA** | Open the [HRA entry page](https://relife.test.ctic.es/home-assistant), then select **Start Renovation Planning** for the 3-step workflow: Building Information, Energy & Renovation, and Results. Uses Forecasting, Financial, and Technical Services. |
| **PRA** | Open the [PRA entry page](https://relife.test.ctic.es/portfolio-advisor), then select **Start Portfolio Analysis** for the 4-step workflow: Building Portfolio, Energy & Renovation, Financing, and Results. Uses Forecasting and Financial Services. |
| **RSE** | Open the [RSE entry page](https://relife.test.ctic.es/strategy-explorer), then select **Start Strategy Analysis** for the 4-step workflow: Portfolio, Goal, Packages, and Results. Energy and emissions data come from pre-computed archetype-package matrices; financial indicators come from live Financial API calls. |

See the individual tool pages for detailed workflows, inputs, outputs, and current limitations.

## Services

Three backend Services provide the building blocks used by the Tools:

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

The current web UI does not use all three Services in the same way for every Tool:

- **HRA** runs a 3-step workflow that uses the Forecasting, Financial and Technical Services.
- **PRA** runs a 4-step workflow that uses the Forecasting and Financial Services. Technical-service-backed ranking is planned but not active yet.
- **RSE** runs a 4-step workflow that reads energy and emissions data from a pre-computed archetype-package cache, calls the Financial Service for live financial indicators, and computes strategy rankings in the browser without calling the Technical Service.

## How To Cite

Please refer to the [How To Cite](https://github.com/ReLIFE-Project-EU/relife-wiki/wiki/Welcome-Page#how-to-cite) section on the Welcome Page.

## Authors And Reviewers

- [Andrés García Mangas](https://github.com/agmangas) (CTIC)
- Simon Pezzutto (EURAC Research) — Reviewer
- Elisenda Clèries (ECOSERVEIS) — Reviewer

For further information, please check the [revisions page](https://github.com/ReLIFE-Project-EU/relife-wiki/wiki/The-ReLIFE-Platform/_history) of this page.

## License

The ReLIFE open source projects are licensed under the [EUPL-1.2](https://eupl.eu/) license. Please check each repository for project-specific details.

## Acknowledgement

This work is carried out within the ReLIFE project and is co-funded by the European Union (CINEA) under Grant Agreement No. **101167067**.

Co-funded by the European Union. Views and opinions expressed are however those of the author(s) only and do not necessarily reflect those of the European Union or CINEA. Neither the European Union nor CINEA can be held responsible for them.
