---
last-updated: 2026-12-19
---

# Dataverse, Administration and Governance

## Overview
Domain 2 of the [study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-900) (skills measured as of December 18, 2026): **Manage the Microsoft Power Platform environment, 20-25% of the exam**. Two halves: what Dataverse is, and how admins keep environments secure, private, monitored and deployable.

This page replaces the old Power BI note: Power BI is not in the current skills measured.

## Part 1: Microsoft Dataverse

**[📖 What is Microsoft Dataverse?](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/data-platform-intro)** - Capabilities, security and integration of the platform's data store.

### Dataverse vs a traditional database

| Traditional database (for example SQL Server) | Dataverse |
|---|---|
| You design storage, indexes, backups and security | Managed by Microsoft: storage, backup, scaling included |
| Security written in the app or as database grants | Role-based security down to row and column, built in |
| Business logic in stored procedures or app code | Business rules, Power Fx formula columns, workflows, plug-ins |
| Shared schema is up to you | Standard tables (Account, Contact) shared by Dynamics 365 and apps |
| Any client can connect with a driver | Apps, flows and agents connect natively; others through connectors or the Web API |

### Tables, columns and relationships

- **Tables** hold rows of data. Types: standard (out of the box, such as Account), custom (yours), activity (emails, tasks), virtual (data that lives in another system but appears as a table), elastic (very large volumes).
- **Columns** have a data type (text, number, choice, lookup, file, image, formula and more).
- **Relationships**: one-to-many (one Account, many Contacts), many-to-one (the same relationship seen from the other side) and many-to-many.

**[📖 Types of tables](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/types-of-entities)** - Standard, activity, virtual and elastic tables.

**[📖 Create and edit tables](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/create-edit-entities-portal)** - Table designer in Power Apps.

### Forms and views

- A **form** shows one row for viewing or editing (main, quick create, quick view, card).
- A **view** is a saved list of rows with chosen columns, filters and sort order (public, personal, system views).
- Model-driven apps are assembled from these forms and views.

### Business logic, including Power Fx

- **Business rules**: no-code rules on a table (set a value, show an error, make a column required).
- **Formula columns** written in **Power Fx**, the same Excel-like language as canvas apps.
- **Business process flows**: guided stages a user moves through.
- **Power Automate flows** triggered by Dataverse events, and **plug-ins** (code) for pro developers.

**[📖 Power Fx overview](https://learn.microsoft.com/en-us/power-platform/power-fx/overview)** - The low-code formula language used across Power Platform.

**[📖 Dataverse processes](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/processes)** - Business process flows and other built-in logic.

### Using AI to create and edit tables

Describe the data in plain language (or upload a file) and Copilot proposes tables, columns and relationships, which you then edit before saving. Plans (domain 3) do the same as part of a whole solution.

**[📖 Create a table](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/data-platform-create-entity)** - Including the Copilot-assisted path.

## Part 2: Administration and governance

### Environments

An **environment** is a container for apps, flows, agents and (optionally) one Dataverse database, with its own security and region. Types: default, production, sandbox, trial, developer, and Dataverse for Teams. A common strategy is separate development, test and production environments.

**[📖 Environments overview](https://learn.microsoft.com/en-us/power-platform/admin/environments-overview)** - Types, regions and when to create one.

### Security model

- Identity comes from **Microsoft Entra ID**.
- Access to an environment and its data comes from **security roles** (system administrator, system customizer, environment maker, basic user, custom roles).
- Dataverse adds **business units**, **teams**, row ownership and **column-level security**.
- **Data policies** (formerly data loss prevention policies) group connectors into business, non-business and blocked so data can't flow between the wrong services.

**[📖 Security in Power Platform](https://learn.microsoft.com/en-us/power-platform/admin/security/security-overview)** - The layered security model.

**[📖 Data policies](https://learn.microsoft.com/en-us/power-platform/admin/wp-data-loss-prevention)** - Connector grouping and what it blocks.

### Data privacy and accessibility

Power Platform supports privacy obligations (data residency by region, data subject requests, encryption at rest and in transit) and accessibility guidelines (accessible controls, the app checker in Power Apps).

**[📖 Compliance and data privacy](https://learn.microsoft.com/en-us/power-platform/admin/wp-compliance-data-privacy)** - Microsoft's privacy and compliance commitments for the platform.

### Monitoring and analytics

The **Power Platform admin center** shows capacity, usage and health analytics for environments, apps, flows and agents; Dataverse analytics show active users, API calls and storage.

**[📖 Dataverse analytics](https://learn.microsoft.com/en-us/power-platform/admin/analytics-common-data-service)** - Usage and performance reports in the admin center.

### ALM with pipelines

**Application lifecycle management (ALM)** packages apps, flows, tables and agents into **solutions** and moves them from development to test to production. **Pipelines in Power Platform** automate that move from inside the maker portal, so makers deploy without exporting and importing files by hand.

**[📖 Pipelines in Power Platform](https://learn.microsoft.com/en-us/power-platform/alm/pipelines)** - Set up and run deployment pipelines.

## Common traps

- A **security role** grants access; an **environment** separates resources. A question about "testers must not change production" wants separate environments plus roles.
- **Data policies** act on connectors, not on individual rows.
- **Virtual tables** do not copy the data into Dataverse.

## Key terms

- **Dataverse** - the Microsoft data platform that stores and manages data for Power Platform apps, flows and agents in tables.
- **Table** - the Dataverse structure, formerly called an entity, that holds rows of data in columns.
- **Relationship** - a link between two Dataverse tables: one-to-many, many-to-one or many-to-many.
- **Form** - a Dataverse layout for viewing or editing one row.
- **View** - a saved Dataverse list of rows with chosen columns, filters and sort order.
- **Business rule** - a no-code rule in Dataverse that applies validation or logic to a table.
- **Power Fx** - the low-code, Excel-like formula language used in canvas apps and Dataverse formula columns.
- **Environment** - a space that holds a set of Power Platform resources, such as apps and flows, and separates them from other sets.
- **Security role** - a set of privileges that controls what a user can do with data and resources in an environment.
- **Data policy** - an admin rule (formerly a DLP policy) that groups connectors so data cannot flow between business and non-business services.
- **Solution** - the package that carries apps, flows, tables and agents between environments.
- **Pipeline** - a Power Platform feature that deploys solutions from one environment to the next.
