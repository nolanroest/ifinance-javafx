<div align="center">

<img src="docs/assets/ifinance-javafx-hero.svg" alt="iFinance JavaFX — desktop finance and embedded persistence banner" width="100%" />

# iFinance JavaFX

**A modular desktop application for personal-finance administration, user management, and embedded persistence.**

![Java](https://img.shields.io/badge/Java_19-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![JavaFX](https://img.shields.io/badge/JavaFX_19-0EA5E9?style=for-the-badge)
![Apache Derby](https://img.shields.io/badge/Apache_Derby-8B5CF6?style=for-the-badge&logo=apache&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

![Status](https://img.shields.io/badge/status-academic_portfolio_project-22C55E?style=flat-square)
![UI](https://img.shields.io/badge/views-FXML-0EA5E9?style=flat-square)
![Persistence](https://img.shields.io/badge/persistence-JDBC_adapter-8B5CF6?style=flat-square)
![Tests](https://img.shields.io/badge/tests-foundation_only-F59E0B?style=flat-square)

</div>

## Overview

iFinance is a JavaFX desktop application developed through Western University's SE 2203 software-design course sequence. It models users, credentials, account groups, financial accounts, transactions, and transaction lines while separating domain objects, FXML controllers, and JDBC persistence adapters.

The portfolio value is architectural: the repository shows how a stateful desktop interface coordinates multiple windows, user roles, model relationships, and an embedded database through a Maven-based Java module.

## Application surface

| Workflow | Implementation evidence |
| --- | --- |
| Application shell | JavaFX entry point, menu-driven desktop frame, and controller-managed windows |
| Authentication | login view, user-account lookup, and role-aware application state |
| User administration | create, modify, delete, and password-change workflows |
| Account organization | master accounts, account categories, and account groups |
| Financial model | user accounts, transactions, and transaction-line domain objects |
| Persistence | JDBC adapters backed by a local Apache Derby database |

## Architecture

```mermaid
flowchart LR
    Views[FXML views] --> Controllers[JavaFX controllers]
    Controllers --> Domain[Domain model]
    Controllers --> Adapters[Persistence adapters]
    Adapters --> JDBC[JDBC]
    JDBC --> Derby[(Embedded Derby database)]
    Domain --> Users[Users + credentials]
    Domain --> Accounts[Accounts + groups]
    Domain --> Ledger[Transactions + lines]
```

### Desktop navigation

```mermaid
flowchart TD
    Shell[iFinance application shell] --> Login[Login]
    Shell --> Create[Create user]
    Shell --> Modify[Modify profile]
    Shell --> Delete[Delete profile]
    Shell --> Password[Change password]
    Shell --> Groups[Account groups]
    Shell --> About[About]
    Login --> Session{Authenticated role}
    Session --> Admin[Administrator workflows]
    Session --> User[User workflows]
```

## Domain model

| Model | Responsibility |
| --- | --- |
| `iFINANCEUser` | shared base for application users |
| `Administrator` / `NonAdminUser` | role-specific user state |
| `UserAccount` | username, credential, expiry, and account-type data |
| `MasterAccount` | top-level financial account grouping |
| `AccountCategory` / `Group` | organization of account data |
| `Transaction` / `TransactionLine` | ledger event and line-item representation |

## Persistence boundary

The adapter classes keep database setup and CRUD operations outside the JavaFX controllers:

- `UserAccountAdapter` manages credential-account records and lookup;
- `AdministratorAdapter` stores administrator-specific profile data;
- `NonAdminUserAdapter` manages regular-user profiles;
- Apache Derby provides a zero-service local database for the desktop application.

The database is created locally as `iFinanceDB/` and remains ignored by Git, keeping machine-specific state out of the repository.

## Repository map

```text
.
├── src/main/java/
│   ├── module-info.java
│   └── se2203b/assignments/ifinance/
│       ├── IFinanceApplication.java   # JavaFX entry point
│       ├── *Controller.java           # view controllers
│       ├── *Adapter.java              # JDBC persistence boundary
│       └── domain model classes
├── src/main/resources/
│   └── se2203b/assignments/ifinance/
│       ├── *.fxml                     # desktop views
│       └── image assets
├── pom.xml
├── mvnw
└── mvnw.cmd
```

## Run locally

### Requirements

- JDK 19
- no global Maven installation is required; the repository includes the Maven wrapper

On Windows PowerShell:

```powershell
.\mvnw.cmd clean javafx:run
```

On macOS or Linux:

```bash
./mvnw clean javafx:run
```

Maven resolves JavaFX, Derby, and JUnit dependencies from `pom.xml`. The first run may create the ignored local `iFinanceDB/` directory.

## Build configuration

| Component | Version / role |
| --- | --- |
| Java compiler | source and target 19 |
| JavaFX Controls | desktop controls and application lifecycle |
| JavaFX FXML | declarative view loading |
| Apache Derby | embedded relational persistence |
| JUnit Jupiter | test foundation |
| JavaFX Maven Plugin | local application launch |

## Current verification status

The repository includes JUnit dependencies but does not currently provide a meaningful automated suite, so no passing-test claim is made. A focused next step would cover:

1. domain-model invariants;
2. adapter CRUD behaviour against an isolated database;
3. login and role-selection logic;
4. controller validation separated from JavaFX rendering;
5. a smoke test for FXML resource loading.

## Security and modernization notes

This code reflects its academic course scope. Credential handling and dynamically constructed SQL are not presented as production-ready patterns. A modernization pass should introduce:

- password hashing with per-user salts;
- prepared statements for every database operation;
- schema migrations and deterministic seed data;
- explicit service interfaces between controllers and adapters;
- automated tests and CI;
- consistent validation and structured error reporting.

## Project context

Course-provided scaffolding and original attributions remain in the relevant source files. The portfolio release excludes IDE metadata, generated build targets, logs, and local database state.

## Roadmap

- [ ] Add an isolated adapter test suite
- [ ] Replace dynamic SQL with prepared statements
- [ ] Add deterministic demo data
- [ ] Document the Derby schema
- [ ] Capture sanitized application screenshots
- [ ] Add CI for build and tests

<div align="center">

**Desktop workflows, explicit models, durable local state.**

[Explore Nolan's portfolio](https://github.com/nolanroest)

</div>
