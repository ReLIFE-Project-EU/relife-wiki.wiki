# Renovation Strategy Explorer (RSE)

## Introduction

The Renovation Strategy Explorer (RSE) is the ReLIFE tool intended for policymakers, urban planners, researchers, and public authorities working on regional or national renovation strategy analysis.

Unlike the HRA and PRA, which focus on individual buildings or portfolios, the RSE is intended for strategic planning at a larger scale. Its goal is to help users explore how different renovation strategies could affect energy use, investment needs, and emissions across a city, region, or country.

The RSE supports scenario comparison for policy and planning decisions, not detailed building-by-building project execution. It helps stakeholders compare alternative strategies and communicate expected impacts in a structured way.

> [!IMPORTANT]
> Open the [RSE entry page](https://relife.test.ctic.es/strategy-explorer) and select **Start Strategy Analysis** to open the 4-step workflow. The interface is under active development: cost assumptions are temporary, and the package catalog covers an initial predefined set.

## Current Availability

The RSE is available to anonymous and signed-in users. Open the [RSE entry page](https://relife.test.ctic.es/strategy-explorer) and select **Start Strategy Analysis** to begin the 4-step workflow.

The workflow runs as follows:

- Portfolio step: select building archetypes and assign building counts
- Goal step: choose a renovation objective
- Packages step: select renovation packages to compare
- Results step: view ranked strategies and detailed comparisons

Energy and emissions data come from a pre-computed cache of archetype-package result matrices. The workflow calculates financial indicators (NPV, IRR, ROI, payback) through live Financial API calls. The browser computes strategy rankings locally. The RSE does not call the Technical Service.

> [!IMPORTANT]
> Energy and emissions results come from pre-computed archetype-package matrices rather than live building simulation. Financial indicators come from live Financial API calls. The workflow does not support individual building-level inputs; it operates on archetype counts.

## Current Implementation Snapshot

| Area                                  | Current status                                                |
| ------------------------------------- | ------------------------------------------------------------- |
| RSE workflow                          | Available from the [RSE entry page](https://relife.test.ctic.es/strategy-explorer); select **Start Strategy Analysis** for the 4-step wizard |
| Energy and emissions data             | Pre-computed archetype-package cache                          |
| Financial integration                 | Live Financial API calls (risk assessment, NPV, IRR, ROI, payback) |
| Technical API integration             | Not called; rankings computed in the browser                  |
| Package catalog                       | Predefined set (envelope, heat pump, boiler, combined)        |
| Cost assumptions                      | Temporary planning values, not authoritative                  |

## Methodology (Current Runtime Workflow)

The RSE combines archetype counts, package choices, and a policy goal. It looks up energy and emissions data in a pre-computed cache, calls the Financial Service for financial indicators, and calculates package rankings in the browser. The Technical Service is not part of this runtime path.

```mermaid
flowchart LR
    A["Archetype counts,<br/>goal, and packages"] --> B["Pre-computed cache<br/>energy and emissions"]
    B --> C["Financial Service<br/>financial indicators"]
    B --> D["Browser-side<br/>package ranking"]
    C --> D
    D --> E["Results"]
```

## Sample run

A policy user opens the [RSE entry page](https://relife.test.ctic.es/strategy-explorer), selects **Start Strategy Analysis**, and compares four packages for two archetype groups representing 55 buildings with energy efficiency as the goal.

| Action | Example result |
| ------ | -------------- |
| Compare packages | The user compares envelope, heat-pump, boiler, and combined packages. |
| Review the top-ranked option | In this example, the envelope package ranks first for the energy-efficiency goal. |
| Review aggregate impact | The envelope package has an investment of about €1.51 million, annual primary-energy savings of about 7.8 GWh, and an annual emissions reduction of about 1,466 tCO₂. |

## Current Inputs

The RSE works with building-stock level inputs rather than individual-building definitions.

| Input                         | Description                                                        |
| ----------------------------- | ------------------------------------------------------------------ |
| Country / Category / Archetype | Building archetype selection per portfolio row                    |
| Building count                | Number of buildings assigned to each archetype                     |
| Renovation goal               | Financial (with budget), energy efficiency, or emission reduction |
| Package selection             | One or more predefined renovation packages to compare              |

## Current Outputs

| Output                | Description                                                       |
| --------------------- | ---------------------------------------------------------------- |
| Strategy rankings     | Ranked renovation packages based on the selected goal            |
| Score composition     | Breakdown of how each package scores across criteria             |
| Per-package results   | Detailed energy, emissions, and financial indicators per package |
| Comparison charts     | Visual comparison of strategies across metrics                   |
| Comparison table      | Side-by-side numerical comparison of packages                    |
| Energy tariff panel   | Tariff context for the financial calculations                    |

> [!NOTE]
> Investment and maintenance figures are planning assumptions, not authoritative values. Authoritative cost data will come from ReLIFE service and data APIs in future releases.

## Current Limitations

- Energy and emissions results come from pre-computed archetype-package matrices, not live building simulation. If no published cache version exists, the workflow returns empty or unavailable results.
- Individual building-level inputs are not supported. The workflow operates on archetype counts.
- Cost assumptions are temporary planning values, not authoritative.
- The package catalog covers a predefined initial set. User-composed packages are not yet supported.

## Planned Enhancements

The RSE target design in D3.2 includes broader inputs (renovation target volumes, time horizons, intervention phasing), user-composed packages, and authoritative cost data from ReLIFE service and data APIs. These remain planned and are subject to change during development.

## How To Cite

Please refer to the [How To Cite](https://github.com/ReLIFE-Project-EU/relife-wiki/wiki/Welcome-Page#how-to-cite) section on the Welcome Page.

## Authors And Reviewers

- [Andrés García Mangas](https://github.com/agmangas) (CTIC)
- Simon Pezzutto (EURAC Research) — Reviewer
- [Nikolaus Diez](https://github.com/issoss) (TU Wien) — Reviewer
- [Francesca Conselvan](https://github.com/francescaconselvan) (E-THINK) — Reviewer

For further information, please check the [revisions page](https://github.com/ReLIFE-Project-EU/relife-wiki/wiki/Tool-3/_history) of this page.

## License

The ReLIFE open source projects are licensed under the [EUPL-1.2](https://eupl.eu/) license. Please check each repository for project-specific details.

## Acknowledgement

This work is carried out within the ReLIFE project and is co-funded by the European Union (CINEA) under Grant Agreement No. **101167067**.

Co-funded by the European Union. Views and opinions expressed are however those of the author(s) only and do not necessarily reflect those of the European Union or CINEA. Neither the European Union nor CINEA can be held responsible for them.
