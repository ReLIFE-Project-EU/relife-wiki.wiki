# Home Renovation Assistant (HRA)

## Introduction

The Home Renovation Assistant (HRA) is the ReLIFE tool for homeowners, tenants, and small-scale building owners who want guidance for a single building renovation.

In plain terms, this tool helps you explore renovation options for one home (or one small building) and compare the likely impact before making decisions. It is designed to answer practical questions such as: Which measures should I consider first? How much could energy performance improve? What might the financial outcome look like under different assumptions?

The HRA brings together building inputs, renovation scenario evaluation, and financial results in one guided workflow. It lets users test supported renovation measures, compare scenarios side by side, and review decision-support ranking in a format that is easier to understand than raw technical calculations.

> [!NOTE]
> Current runtime behavior: the HRA uses real Forecasting, Financial, and Technical API integrations in the active user flow. Forecasting and Financial APIs power the core calculations, and the decision-support ranking step calls the Technical API.

## Current Implementation Snapshot

| Area                                  | Current status                                                           |
| ------------------------------------- | ------------------------------------------------------------------------ |
| HRA workflow                          | Available as a 3-step wizard                                             |
| Forecasting integration               | Implemented (baseline + renovation simulation path)                      |
| Financial integration                 | Implemented (including financial indicators and risk assessment calls)   |
| Technical API integration             | Used in the decision-support ranking step                                |
| MCDA ranking                          | Available in UI through the Technical API                                |
| Renovation measure simulation support | Partial (envelope measures are the main supported path; some system scenarios are also analyzed) |

## Methodology (Current Runtime Workflow)

The HRA matches the building information to a reference archetype. It then evaluates the baseline and selected renovation packages through the Forecasting and Financial Services. When at least two scenarios have complete energy and financial data, the Technical Service ranks them for the selected persona.

```mermaid
flowchart LR
    A["Building information"] --> B["Archetype matching"]
    B --> C["Forecasting Service<br/>baseline and packages"]
    C --> D["Financial Service<br/>indicators and risk"]
    C --> E["Technical Service<br/>persona ranking"]
    D --> E
    E --> F["Results"]
```

> [!IMPORTANT]
> The HRA ranking step is a live Technical API integration. It ranks renovation scenarios that have complete financial and energy data, including envelope, system, and PV packages. Five KPI inputs remain interim placeholders while the broader integration expands.

## Sample run

A homeowner opens the [HRA entry page](https://relife.test.ctic.es/home-assistant), selects **Start Renovation Planning**, and enters a 125 m², two-storey home built before 1970.

| Action | Example result |
| ------ | -------------- |
| Compare packages | The homeowner selects a wall-insulation package alongside other supported options. |
| Review energy | In this example, annual energy needs fall from about 58 MWh to 39 MWh for the wall-insulation package. |
| Review finance and ranking | The wall-insulation package has an estimated payback of about 5.6 years. When at least two scenarios have complete data, the homeowner can select a persona to compare the Technical Service ranking. |

## Input

The HRA uses an archetype-based building input workflow.

| Input method            | Current behavior                                                                |
| ----------------------- | ------------------------------------------------------------------------------- |
| **Archetype selection** | User provides building/location data and the tool matches a reference archetype |
| **Modified archetype**  | User starts from a matched archetype and adjusts selected parameters            |

Typical inputs in the current HRA flow include:

- Location (including map-based position / coordinates)
- Building type / category
- Construction period
- Core building characteristics derived from the matched archetype
- Optional cost and financing inputs used for financial calculations

The current financing options in the HRA are:

| Option | Current status |
| ------ | -------------- |
| **Self-funded** | Available |
| **Loan** | Available |
| **Optional incentives** | Available as supplementary inputs |

> [!NOTE]
> Some cost fields may need explicit user input in the current implementation because of temporary backend/API limitations.

## Output

The HRA currently provides scenario comparison and decision-support outputs in the UI.

| Output                                                                 | Current status                                      |
| ---------------------------------------------------------------------- | --------------------------------------------------- |
| Baseline and renovated energy results                                  | Available                                           |
| EPC-related outputs / comparisons                                      | Available in the HRA results workflow               |
| Financial indicators (for example ROI/NPV/IRR/payback-related outputs) | Available through Financial API integration         |
| Financial risk assessment outputs                                      | Available through Financial API integration         |
| Persona-based ranking / recommendation ordering                        | Available through the Technical API for eligible scenarios with complete energy and financial data |

### Personas (Current UI Ranking)

The HRA currently exposes three ranking profiles in the decision-support step:

| Persona | Focus |
| ------- | ----- |
| **Environmentally Conscious** | Sustainability and renewable-energy priorities |
| **Comfort-Driven** | Indoor comfort and energy efficiency |
| **Cost-Optimization Oriented** | Financial returns and cost savings |

These profiles are part of the live UI, but the ranking workflow may still evolve as the Technical integration expands.

## Current Limitations

- Renovation simulation support is partial in the current Forecasting integration path. Envelope measures are the main supported path, though condensing boiler, air-water heat pump, and PV scenarios can also be analyzed and ranked when complete financial and energy data is available.
- Solar thermal is visible in the UI but disabled and excluded from simulation and ranking.
- The ranking step is a live Technical API integration, but five KPI inputs remain interim placeholders (window, solar thermal coverage, embodied carbon, GWP, thermal comfort humidity) while the broader integration expands.
- Some cost fields may require explicit user input because of temporary backend or API limitations.

## Planned Enhancements

The HRA target design in D3.2 includes broader renovation measure support and deeper technical evaluation. These elements are still evolving and may change as backend capabilities mature.

## How To Cite

Please refer to the [How To Cite](https://github.com/ReLIFE-Project-EU/relife-wiki/wiki/Welcome-Page#how-to-cite) section on the Welcome Page.

## Authors And Reviewers

- [Andrés García Mangas](https://github.com/agmangas) (CTIC)
- Simon Pezzutto (EURAC Research) — Reviewer
- [Nikolaus Diez](https://github.com/issoss) (TU Wien) — Reviewer
- [Francesca Conselvan](https://github.com/francescaconselvan) (E-THINK) — Reviewer

For further information, please check the [revisions page](https://github.com/ReLIFE-Project-EU/relife-wiki/wiki/Tool-1/_history) of this page.

## License

The ReLIFE open source projects are licensed under the [EUPL-1.2](https://eupl.eu/) license. Please check each repository for project-specific details.

## Acknowledgement

This work is carried out within the ReLIFE project and is co-funded by the European Union (CINEA) under Grant Agreement No. **101167067**.

Co-funded by the European Union. Views and opinions expressed are however those of the author(s) only and do not necessarily reflect those of the European Union or CINEA. Neither the European Union nor CINEA can be held responsible for them.
