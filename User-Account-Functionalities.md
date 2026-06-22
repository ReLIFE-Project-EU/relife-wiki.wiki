# User Account Functionalities

## Introduction

The ReLIFE platform allows users to explore the currently public parts of the web UI without creating an account first.

User accounts are optional and currently unlock portfolio management features that are not available to anonymous users.

> [!NOTE]
> The platform is still in active development. Authentication is already wired into the web UI, but the account lifecycle and available user features may change as the platform evolves.

## Using the Tools Without an Account

The [HRA](https://relife.test.ctic.es/home-assistant), [PRA](https://relife.test.ctic.es/portfolio-advisor), and [RSE](https://relife.test.ctic.es/strategy-explorer) can be accessed anonymously through a web browser. No installation is required.

## Registered Accounts

Registered accounts unlock additional capabilities beyond the anonymous experience. In the current web UI, authentication is handled through Supabase Auth, with Keycloak as the external identity provider for sign-in.

### Available Account Features

The following features are currently available to registered users:

| Feature | What it lets you do today |
| ------- | ------------------------- |
| **My Portfolios** | Create, rename, and switch between saved portfolios |
| **CSV upload** | Upload CSV files for later reuse in PRA |
| **File management** | Review uploaded files and rename, move, download, or delete them |
| **Quota tracking** | See the storage quota associated with your uploaded portfolio files |
| **PRA CSV import from saved files** | Select a saved portfolio file and import it into the PRA workflow |

### Planned Account Features

The following features are planned for registered users but are not yet visible in the current web UI:

- **Job history**: Review past submissions and retrieve previous results.
- **Report export**: Generate and download reports from completed analyses.
- **Roles and permissions**: Role-based access for different levels of platform functionality.

These features will be documented here as they become available.

## Privacy and Data Protection

ReLIFE is being developed with GDPR and privacy-by-design requirements in mind. Exact data-handling workflows can still evolve during development, so deployment-specific privacy notices and terms should be treated as the authoritative source for the currently deployed platform.

## How To Cite

Please refer to the [How To Cite](https://github.com/ReLIFE-Project-EU/relife-wiki/wiki/Welcome-Page#how-to-cite) section on the Welcome Page.

## Authors And Reviewers

- [Andrés García Mangas](https://github.com/agmangas) (CTIC)
- Simon Pezzutto (EURAC Research) — Reviewer
- Elisenda Clèries (ECOSERVEIS) — Reviewer

For further information, please check the [revisions page](https://github.com/ReLIFE-Project-EU/relife-wiki/wiki/User-Account-Functionalities/_history) of this page.

## License

The ReLIFE open source projects are licensed under the [EUPL-1.2](https://eupl.eu/) license. Please check each repository for project-specific details.

## Acknowledgement

This work is carried out within the ReLIFE project and is co-funded by the European Union (CINEA) under Grant Agreement No. **101167067**.

Co-funded by the European Union. Views and opinions expressed are however those of the author(s) only and do not necessarily reflect those of the European Union or CINEA. Neither the European Union nor CINEA can be held responsible for them.
