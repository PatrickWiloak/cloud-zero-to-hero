---
last-updated: 2026-12-19
---

# Capabilities of Power Apps

## Overview
Domain 3 of the [study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-900) (skills measured as of December 18, 2026): **Demonstrate the capabilities of Power Apps, 20-25% of the exam**. Two parts: the four kinds of thing you can build (canvas apps, model-driven apps, plan agents, code apps) and how AI builds them.

External websites are Power Pages, which is now value-only (domain 1). Power Apps portals are not on this exam.

## Part 1: Capabilities and use cases

| Option | What it is | Pick it when |
|---|---|---|
| **Canvas app** | You design every screen freely, then connect to data (Dataverse, SharePoint, SQL, 1,000+ connectors) | Task-focused or mobile app, custom layout, data in many places |
| **Model-driven app** | Layout generated from Dataverse tables, forms, views and business process flows | Data-heavy back-office process on Dataverse, consistent responsive UI |
| **Plan (plan agents)** | Describe a business problem; Copilot designs a whole solution: tables, canvas and model-driven apps, Power Pages sites, flows and Copilot Studio agents | Starting a new solution from a problem statement |
| **Code app** | A web app a developer writes in an IDE (React, Vue and others) that runs on Power Platform with its connectors, Entra sign-in and governance | Pro developer wants full code control but managed hosting and policies |

**[📖 Canvas apps](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/getting-started)** - What canvas apps are and how they are built.

**[📖 Model-driven apps](https://learn.microsoft.com/en-us/power-apps/maker/model-driven-apps/model-driven-app-overview)** - Components and design of model-driven apps.

**[📖 Plans in Power Apps](https://learn.microsoft.com/en-us/power-apps/maker/plan-designer/plan-designer)** - Copilot-first solution design (was Plan designer; generally available).

**[📖 Code apps overview](https://learn.microsoft.com/en-us/power-apps/developer/code-apps/overview)** - Code-first apps on the managed platform.

### Canvas vs model-driven: the classic question

- Canvas: **design first**, any data source, pixel control, great on phones.
- Model-driven: **data first**, Dataverse only, UI generated, strong for complex relationships and processes.
- Both are licensed through Power Apps; code apps need a Power Apps Premium license (or pay-as-you-go) for end users.

## Part 2: Building basic apps with AI

- **Canvas app from a prompt**: describe the app ("track equipment loans with a return date"), Copilot creates a Dataverse table and the app, then you refine it by chatting or in Power Apps Studio.
- **Model-driven app with AI**: Copilot proposes the tables, then the app is generated from them; you adjust forms and views.
- **The vibe experience**: an AI-native workspace that builds the plan, data and app together from a prompt. It is in preview, and Microsoft's own page now says **Power Apps Vibe is retiring** (no editing from 2026-12-01, no access after 2026-12-31; apps migrate to Copilot Studio). It is still an objective, so know what it is, but expect it to fade from the exam.

**[📖 Create a canvas app with Copilot](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/ai-conversations-create-app)** - Build an app through conversation.

**[📖 Power Apps vibe experience](https://learn.microsoft.com/en-us/power-apps/vibe/overview)** - Overview and retirement dates.

## Common scenarios

| Scenario | Answer |
|---|---|
| Field inspectors fill a form on a phone, data in SharePoint | Canvas app |
| Case management with many related Dataverse tables and stages | Model-driven app |
| "Describe our onboarding process and get the apps, flows and an agent" | Plans |
| Developer has a React app and wants Power Platform connectors and governance | Code app |
| External customers check their orders | Power Pages (not a Power Apps app) |

## Key terms

- **Canvas app** - a Power Apps app where the maker designs the screen layout freely and connects it to data.
- **Model-driven app** - a Power Apps app whose layout is generated from the data model and business processes in Dataverse.
- **Plan** - a Power Apps feature where Copilot turns a business problem description into a full solution of tables, apps, flows and agents.
- **Code app** - a web app written in a code-first IDE that runs on Power Platform with its connectors and governance.
- **Power Apps Studio** - the designer used to build and edit canvas apps.
- **Delegation** - passing a filter or query to the data source so a canvas app can work with more rows than it can load.
- **Vibe experience** - a preview, AI-native Power Apps workspace that builds plan, data and app from a prompt; retiring at the end of 2026.
