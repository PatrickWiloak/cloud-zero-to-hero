---
last-updated: 2026-12-19
---

# Capabilities of Power Automate

## Overview
Domain 4 of the [study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-900) (skills measured as of December 18, 2026): **Demonstrate the capabilities of Power Automate, 20-25% of the exam**. Use cases for cloud and desktop flows, the Microsoft 365 scenarios Microsoft names, and building flows with connectors and AI.

Chatbots used to share this page as "Power Virtual Agents". They are now Copilot Studio agents and have their own domain: see [copilot-studio-agents.md](./copilot-studio-agents.md).

## Part 1: Use cases and capabilities

### Cloud flows vs desktop flows

| | Cloud flow | Desktop flow |
|---|---|---|
| Runs | In Microsoft's cloud | On a Windows machine (Power Automate for desktop) |
| Talks to | Services with APIs, through connectors | Desktop and web apps through their user interface (RPA) |
| Starts | Automated (an event), instant (a button) or scheduled | Attended (user present) or unattended, usually called from a cloud flow |
| Example | New SharePoint item, send an approval | Copy invoice data into a legacy app with no API |

**[📖 Cloud flows overview](https://learn.microsoft.com/en-us/power-automate/overview-cloud)** - Automated, instant and scheduled flows.

**[📖 Desktop flows introduction](https://learn.microsoft.com/en-us/power-automate/desktop-flows/introduction)** - Robotic process automation with Power Automate for desktop.

### The named scenarios

The study guide lists these by name, so expect one question each:

- **Approvals**: request, approve or reject, with the result in Teams, Outlook or the Approvals app.
- **Microsoft Teams**: post messages, adaptive cards, trigger a flow from a message.
- **Outlook**: act on new email, save attachments, send notifications.
- **SharePoint**: when an item or file is created or changed, start a process.
- **Forms**: when a response is submitted, store it and notify someone.
- **Document automation**: extract data from invoices or forms with AI and route it for review.

**[📖 Approvals](https://learn.microsoft.com/en-us/power-automate/modern-approvals)** - Build approval flows.

## Part 2: Building basic flows

### Connector triggers and actions

- A **trigger** starts the flow (for example "When a new email arrives" from the Outlook connector).
- **Actions** are the steps (create an item, send a message, start an approval).
- Controls add logic: conditions, apply to each loops, parallel branches, scopes for error handling.
- Standard connectors come with Microsoft 365 licences; **premium** connectors need a Power Automate licence.

**[📖 Connectors overview](https://learn.microsoft.com/en-us/connectors/connectors)** - Standard, premium and custom connectors.

### Using AI

- **Cloud flows**: describe the flow in plain language ("when a Forms response arrives, add a row to Excel and post in Teams") and Copilot builds it; then ask Copilot to change steps.
- **Desktop flows**: Copilot in Power Automate for desktop generates flows and scripts from a description and answers how-to questions.

**[📖 Create a cloud flow with Copilot](https://learn.microsoft.com/en-us/power-automate/create-cloud-flow-using-copilot)** - Describe it, review it, save it.

**[📖 Copilot in Power Automate for desktop](https://learn.microsoft.com/en-us/power-automate/desktop-flows/copilot-in-power-automate-for-desktop)** - AI help for desktop flows.

## Common scenarios

| Scenario | Answer |
|---|---|
| Legacy desktop app with no API | Desktop flow |
| Every Monday 8 am send a report | Scheduled cloud flow |
| A user taps a button in an app to start a process | Instant cloud flow |
| New file in SharePoint starts a review | Automated cloud flow + approval |
| Pull totals off scanned invoices | Document automation (AI) |

## Key terms

- **Cloud flow** - a Power Automate flow that runs in the cloud and is started by an automatic, instant or scheduled trigger.
- **Automated flow** - a cloud flow that starts when an event occurs, such as a new email arriving.
- **Instant flow** - a cloud flow that a user starts manually, for example with a button.
- **Scheduled flow** - a cloud flow that runs at set times or intervals.
- **Desktop flow** - a Power Automate flow that automates actions in desktop applications, known as robotic process automation.
- **Trigger** - the connector event that starts a flow.
- **Action** - a step a flow performs after its trigger, such as creating an item or sending a message.
- **Connector** - a wrapper around a service's API that lets apps, flows and agents work with that service.
- **Premium connector** - a connector that needs a paid Power Platform licence rather than one included with Microsoft 365.
- **Document automation** - a Power Automate solution that extracts data from documents with AI and routes it for review.
