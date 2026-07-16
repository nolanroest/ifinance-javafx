# iFINANCE

A JavaFX desktop application for personal-finance administration, developed through the SE 2203 software design course sequence.

## What it demonstrates

- Java domain modelling for users, accounts, groups, transactions, and transaction lines
- JavaFX controllers and FXML-based desktop interfaces
- Adapter-based persistence through JDBC and an embedded Apache Derby database
- Multi-window workflows for authentication, account administration, and profile management
- Maven-based builds with the included Maven wrapper

## Structure

```text
src/main/java/        domain models, controllers, and persistence adapters
src/main/resources/   FXML views and desktop assets
pom.xml               JavaFX, Derby, test, and build configuration
```

## Run locally

Requirements: JDK 19+.

```powershell
.\mvnw.cmd clean javafx:run
```

The embedded database is created locally as `iFinanceDB/` and is ignored by Git.

## Project context

This is an academic application and includes course-provided scaffolding; original author attributions are retained in the relevant source files. The portfolio release uses a clean history and excludes IDE metadata, generated targets, logs, and local database state.

Credential storage and SQL construction reflect the original course scope and are not presented as production security patterns. A future modernization pass should introduce password hashing, prepared statements, migrations, and automated tests.

## Status

The principal desktop and persistence layers are present. Planned portfolio improvements include screenshots, schema documentation, deterministic seed data, and a focused test suite.
