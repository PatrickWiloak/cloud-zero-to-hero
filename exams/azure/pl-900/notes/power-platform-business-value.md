---
last-updated: 2026-12-19
---

# Business Value of Microsoft Power Platform

## Overview
Domain 1 of the [study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-900) (skills measured as of December 18, 2026): **5-10% of the exam**. It is the smallest domain. Every objective is "describe the value of" one service, so the questions are scenario matching: a business need, pick the service.

Power BI is no longer one of the services in this domain. It is still part of the wider Microsoft family, but the exam no longer asks you to build or describe it.

## The seven objectives

| Service | Its value in one line | Typical scenario |
|---|---|---|
| **Power Apps** | Build business apps with low code, on any device | Replace a paper inspection form with a phone app |
| **Power Automate** | Automate processes across apps and services | Route an expense report for approval and email the result |
| **Dataverse** | Store and organize business data securely, with a shared data model | One customer table used by an app, a flow and an agent |
| **Connectors** | Connect apps, flows and agents to data and services without custom code | Read a SharePoint list, post to Teams, call Salesforce |
| **Power Pages** | Build secure, external-facing business websites | A customer self-service portal that reads Dataverse |
| **Copilot and generative AI** | Build and change solutions by describing them in natural language | "Create an app to track equipment loans" |
| **Copilot Studio** | Create agents that answer questions and take actions | An IT help desk agent in Teams that opens tickets |

**[📖 Business value of Power Platform](https://learn.microsoft.com/en-us/power-platform/guidance/adoption/business-value)** - Microsoft's adoption guidance on measuring the value of Power Platform solutions.

**[📖 What is Microsoft Dataverse?](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/data-platform-intro)** - Dataverse capabilities and why apps share one data platform.

**[📖 Connectors overview](https://learn.microsoft.com/en-us/connectors/connectors)** - Standard, premium and custom connectors.

**[📖 What is Power Pages?](https://learn.microsoft.com/en-us/power-pages/introduction)** - Low-code external websites on Dataverse.

**[📖 What is Copilot Studio?](https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio)** - Agents, knowledge, tools and channels.

## Power Pages: value only, not building

The outline asks for the **value** of Power Pages ("build websites"), not how to build a site. Know:

- It is for **external** users (customers, partners, citizens), unlike Power Apps, which is for people inside the organization.
- It stores and shows data from Dataverse, with sign-in and table permissions controlling who sees what.
- It replaced the older "Power Apps portals" name.

You do not need site-design studio steps, templates or Liquid code for this exam.

## Copilot and generative AI across the platform

Generative AI shows up in every domain, so expect it here as the "why":

- Describe an app, table, flow or agent in plain language and Copilot drafts it.
- **Plans** (domain 3) turn a business problem description into a whole solution: tables, apps, flows and agents.
- Copilot Studio agents use knowledge sources to answer with generative answers instead of hand-written replies.

## Common traps

- "Analyze sales data in interactive dashboards" points at Power BI, which is out of scope now. On this exam, look for an answer about apps, flows, Dataverse or agents instead.
- "External customers need to sign in and see their orders" is **Power Pages**, not a canvas app.
- "Chatbot" in an older question means a **Copilot Studio agent** (Power Virtual Agents was renamed).

## Key terms

- **Low-code** - building software mostly by configuring visual designers and formulas rather than writing code.
- **Citizen developer** - a business user who builds apps, flows or agents with low-code tools under IT governance.
- **Power Pages** - the Power Platform service for building secure, external-facing business websites on Dataverse data.
- **Copilot Studio** - the Microsoft service for building, publishing and managing agents (formerly Power Virtual Agents).
- **Agent** - a Copilot Studio solution that uses AI, knowledge sources and tools to answer questions and take actions.
- **Center of Excellence** - a team and toolkit that governs and drives Power Platform adoption across an organization.
