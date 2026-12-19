---
last-updated: 2026-12-19
---

# Power Platform Fundamentals (PL-900) Practice Plan

## Overview

**Exam:** PL-900 - Microsoft Power Platform Fundamentals
**Outline:** skills measured as of December 18, 2026 ([study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-900))
**Timeline:** 4-5 weeks (adjust based on your experience)
**Study Time:** 5-8 hours per week
**Exam length:** 45 minutes ([certification page](https://learn.microsoft.com/en-us/credentials/certifications/power-platform-fundamentals/))

This plan follows the five current domains. **Power BI is no longer in the skills measured** and **building Power Pages sites is not tested** (only its business value is), so neither gets a study week or a lab. Copilot Studio agents now carry 20-25% of the exam: give them a full week.

| Domain | Weight | Week | Notes page |
|---|---|---|---|
| 1. Business value of Power Platform | 5-10% | 1 | [power-platform-business-value.md](./notes/power-platform-business-value.md) |
| 2. Manage the Power Platform environment | 20-25% | 1-2 | [dataverse-and-administration.md](./notes/dataverse-and-administration.md) |
| 3. Capabilities of Power Apps | 20-25% | 2 | [power-apps-capabilities.md](./notes/power-apps-capabilities.md) |
| 4. Capabilities of Power Automate | 20-25% | 3 | [power-automate-capabilities.md](./notes/power-automate-capabilities.md) |
| 5. Agents in Copilot Studio | 20-25% | 4 | [copilot-studio-agents.md](./notes/copilot-studio-agents.md) |

## Prerequisites

- [ ] Basic understanding of business processes
- [ ] Familiarity with Microsoft 365 (Teams, Outlook, SharePoint)
- [ ] A free [Power Apps Developer Plan](https://learn.microsoft.com/en-us/power-platform/developer/plan) environment or a Power Platform trial
- [ ] A Copilot Studio trial for week 4

## Study Resources

**Primary Resources:**
- [ ] [Official PL-900 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-900) - the five domains and every objective
- [ ] [Power Platform Fundamentals learning path](https://learn.microsoft.com/en-us/credentials/certifications/power-platform-fundamentals/) (FREE)
- [ ] [Practice Assessment](http://aka.ms/PL900-PA) - Microsoft's new practice assessment on AI Skills Navigator (the legacy Learn one is no longer updated)
- [ ] The notes pages in this folder

**Additional Resources:**
- [ ] [Complete Azure Study Resources Guide](../../../.templates/resources-azure.md)
- [ ] Third-party practice tests: check they mention Copilot Studio agents and MCP; a bank full of Power BI questions is for the old outline

## Week-by-Week Breakdown

### Week 1: Business Value, Dataverse

**Learning Objectives:**
- Describe the value of Power Apps, Power Automate, Dataverse, connectors, Power Pages, Copilot and Copilot Studio
- Compare Dataverse with a traditional database
- Describe tables, columns, relationships, forms, views and business logic (Power Fx)

**Daily Tasks:**
- [ ] Day 1: Read the study guide end to end; note the five domains and weights
- [ ] Day 2: Business value: match each service to a scenario ([notes](./notes/power-platform-business-value.md))
- [ ] Day 3: Dataverse vs traditional databases; table types
- [ ] Day 4: Columns, relationships, forms and views
- [ ] Day 5: Business rules, formula columns and Power Fx
- [ ] Day 6: Create tables with Copilot from a description
- [ ] Day 7: Review and practice questions

**Hands-on Labs:**
- [ ] Create a developer environment
- [ ] Create a custom table with a lookup to another table
- [ ] Add a form and a view to it
- [ ] Add a business rule and a Power Fx formula column
- [ ] Ask Copilot to create a table from a plain-language description

**Practice Questions:**
- [ ] 20-30 questions on business value and Dataverse

### Week 2: Administration, Governance and Power Apps

**Learning Objectives:**
- Describe environments, the security model, privacy and accessibility, monitoring, and ALM with pipelines
- Describe canvas apps, model-driven apps, plans and code apps
- Describe building canvas and model-driven apps with AI, and the vibe experience

**Daily Tasks:**
- [ ] Day 1: Environment types and environment strategy ([notes](./notes/dataverse-and-administration.md))
- [ ] Day 2: Security roles, business units, data policies (DLP)
- [ ] Day 3: Monitoring in the admin center; solutions and pipelines
- [ ] Day 4: Canvas vs model-driven apps ([notes](./notes/power-apps-capabilities.md))
- [ ] Day 5: Plans and code apps: what each is for
- [ ] Day 6: Build apps with Copilot
- [ ] Day 7: Review and practice questions

**Hands-on Labs:**
- [ ] Open the Power Platform admin center; look at environments, analytics and data policies
- [ ] Create a canvas app from a prompt, then edit it in Power Apps Studio
- [ ] Create a model-driven app on the week 1 tables
- [ ] Start a plan from a business problem description and see which tables, apps, flows and agents it proposes
- [ ] Put the app in a solution (pipelines need a target environment: read the docs if you can't set one up)

**Practice Questions:**
- [ ] 30-40 questions on administration and Power Apps

### Week 3: Power Automate

**Learning Objectives:**
- Describe use cases for cloud and desktop flows
- Describe approvals, Teams, Outlook, SharePoint, Forms and document automation scenarios
- Describe connector triggers and actions, and creating cloud and desktop flows with AI

**Daily Tasks:**
- [ ] Day 1: Cloud flow types: automated, instant, scheduled ([notes](./notes/power-automate-capabilities.md))
- [ ] Day 2: Desktop flows and RPA; attended vs unattended
- [ ] Day 3: Triggers, actions, conditions and loops; standard vs premium connectors
- [ ] Day 4: Approvals, Teams and Outlook scenarios
- [ ] Day 5: SharePoint, Forms and document automation scenarios
- [ ] Day 6: Build and change flows with Copilot
- [ ] Day 7: Review and practice questions

**Hands-on Labs:**
- [ ] Automated flow: new SharePoint item sends an email
- [ ] Instant flow started from a button
- [ ] Scheduled flow that posts a Teams message every morning
- [ ] Approval flow for a Forms response
- [ ] Describe a flow to Copilot and then ask it to add a step
- [ ] Install Power Automate for desktop and record a simple desktop flow (Windows only)

**Practice Questions:**
- [ ] 30-40 questions on Power Automate

### Week 4: Copilot Studio Agents

**Learning Objectives:**
- Describe use cases for agents
- Describe knowledge sources, tools (including MCP servers) and publishing to channels
- Describe monitoring usage and adoption, and agent evaluation

**Daily Tasks:**
- [ ] Day 1: What an agent is; conversational vs autonomous ([notes](./notes/copilot-studio-agents.md))
- [ ] Day 2: Knowledge sources and their authentication
- [ ] Day 3: Tools: connectors, agent flows, prompts, REST API, MCP, computer use
- [ ] Day 4: Publishing, channels and authentication options
- [ ] Day 5: The Monitor page: active users, outcomes, satisfaction
- [ ] Day 6: Agent evaluation: test cases, test sets, graders, safety evaluators
- [ ] Day 7: Review and practice questions

**Hands-on Labs:**
- [ ] Create an agent in Copilot Studio from a description
- [ ] Add a public website and an uploaded document as knowledge
- [ ] Add a connector tool (for example Outlook send email) and test it
- [ ] Read the MCP tool page and note what an MCP server adds (tools and resources)
- [ ] Publish to the demo website and to Teams; change something and publish again
- [ ] Generate a test set and run an agent evaluation

**Practice Questions:**
- [ ] 30-40 questions on Copilot Studio agents

### Week 5: Review and Exam

**Daily Tasks:**
- [ ] Day 1: Take Microsoft's Practice Assessment
- [ ] Day 2: Review every wrong answer against the notes page for its domain
- [ ] Day 3: Re-do the labs for the two weakest domains
- [ ] Day 4: Re-read the study guide; confirm nothing changed since 2026-12-18
- [ ] Day 5: Second practice test
- [ ] Day 6-7: Schedule and take the exam

## Key Topics Checklist

### Business Value (5-10%)
- [ ] Value of Power Apps, Power Automate, Dataverse and connectors
- [ ] Value of Power Pages for external websites (value only)
- [ ] Value of Copilot and generative AI features
- [ ] Value of Copilot Studio for agents

### Manage the Environment (20-25%)
- [ ] Dataverse vs traditional databases
- [ ] Tables, columns and relationships
- [ ] Forms and views
- [ ] Business logic, including Power Fx
- [ ] Using AI to create and edit tables, columns and relationships
- [ ] Environments
- [ ] Security model
- [ ] Data privacy and accessibility
- [ ] Monitoring and analytics
- [ ] ALM with pipelines

### Power Apps (20-25%)
- [ ] Canvas apps
- [ ] Model-driven apps
- [ ] Plan agents (plans)
- [ ] Code apps
- [ ] Using AI to create a canvas app and a model-driven app
- [ ] The vibe experience (preview, retiring end of 2026)

### Power Automate (20-25%)
- [ ] Cloud and desktop flow use cases
- [ ] Approvals, Teams, Outlook, SharePoint, Forms, document automation
- [ ] Connector triggers and actions
- [ ] Using AI to create and modify cloud and desktop flows

### Copilot Studio Agents (20-25%)
- [ ] Agent use cases
- [ ] Knowledge sources
- [ ] Tools, including MCP servers
- [ ] Publishing with channels
- [ ] Monitoring usage and adoption
- [ ] Agent evaluation

## Practice Exam Strategy

- [ ] Time yourself to 45 minutes
- [ ] Mark questions you're unsure about; come back at the end
- [ ] Read for the keyword that picks the service ("external users", "legacy app with no API", "only what the user can see")
- [ ] After each test, review ALL questions, not only the wrong ones

## Exam Day Checklist

- [ ] Light review only the day before; prepare ID and confirmation
- [ ] Online exam: test the computer and webcam the day before
- [ ] Log in early; watch the time (45 minutes)

## Tips for Success

### Common Pitfalls to Avoid
- Don't study from a Power BI-heavy course or question bank: it is the old outline
- Don't confuse canvas apps (design first) with model-driven apps (Dataverse first)
- "External customers sign in to a website" is Power Pages, not Power Apps
- "Chatbot" or "Power Virtual Agents" in older material means a Copilot Studio agent
- An agent change is not live until you publish again

### Key Component Decisions
- **Canvas app:** flexible UI, any data source, mobile
- **Model-driven app:** data-heavy process on Dataverse
- **Plans:** whole solution from a problem description
- **Code app:** developer-written web app on the managed platform
- **Cloud flow:** API-based automation; **desktop flow:** UI automation of legacy apps
- **Copilot Studio agent:** answer questions from knowledge and act through tools
- **Power Pages:** website for external users

## Progress Tracking

- [ ] Week 1: Business value and Dataverse labs done
- [ ] Week 2: Admin center tour and three apps built
- [ ] Week 3: Five flows built
- [ ] Week 4: Agent built, published and evaluated
- [ ] Practice Assessment score: _____%
- [ ] Second practice test score: _____%
- [ ] Exam scheduled

## Additional Resources

**[📖 PL-900 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-900)** - Skills measured as of December 18, 2026, and the change log.

**[📖 Power Platform Fundamentals certification](https://learn.microsoft.com/en-us/credentials/certifications/power-platform-fundamentals/)** - Exam details, length and scheduling.

**[📖 Power Platform documentation](https://learn.microsoft.com/en-us/power-platform/)** - The docs set behind every objective.

**[📖 Copilot Studio documentation](https://learn.microsoft.com/en-us/microsoft-copilot-studio/)** - Agents, knowledge, tools, channels and evaluation.

- [Complete Azure Study Resources](../../../.templates/resources-azure.md) - Courses, practice tests, labs, communities
