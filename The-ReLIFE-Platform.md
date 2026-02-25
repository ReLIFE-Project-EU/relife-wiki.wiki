---
title: "{The ReLIFE Platform}"
---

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

Write your content here

## Authors And Reviewers

Write your content here

## License

Write your content here

## Acknowledgement

Write your content here
