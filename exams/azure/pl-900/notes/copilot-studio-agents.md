---
last-updated: 2026-12-19
---

# Agents in Microsoft Copilot Studio

## Overview
Domain 5 of the [study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-900) (skills measured as of December 18, 2026): **Describe features and capabilities of agents in Microsoft Copilot Studio, 20-25% of the exam**. A quarter of the exam, and the newest material. Copilot Studio is the renamed Power Virtual Agents.

**What changed on 2026-12-18:** the July 2026 outline also listed "conversation paths with topics", "agent flows" by name and "Microsoft Agent 365". The December outline drops all three from the bullets. Topics still exist and still show up in the docs below, so know what they are, but spend your time on knowledge, tools, channels, monitoring and evaluation.

**[📖 What is Copilot Studio?](https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio)** - Agents, the maker experience and where they run.

## Part 1: Building agents

### Use cases

- **Conversational agents**: answer employee or customer questions (HR policy, IT help desk, order status) in Teams, a website or Microsoft 365 Copilot.
- **Autonomous agents**: started by an event trigger (a new email, a new record) rather than a person, and act on it.
- Agents can call other agents (multi-agent orchestration).

### Knowledge sources

Knowledge grounds the agent's generative answers in your data, so you don't write a reply for every question.

| Source | How it works | Who sees what |
|---|---|---|
| Public website | Bing search limited to the sites you list | Anyone |
| Documents | Files uploaded to the agent (stored in Dataverse) | Anyone who can use the agent |
| SharePoint | Searches the SharePoint URLs you give | Only what the signed-in user can access |
| Dataverse | Retrieval over the tables you choose | Signed-in user's permissions |
| Enterprise data via connectors | Data indexed by Microsoft Search through Copilot connectors | Signed-in user's permissions |

With generative orchestration, an agent filters its sources when it has more than 25. Knowledge can be added for the whole agent or inside a topic with a generative answers node.

**[📖 Knowledge sources](https://learn.microsoft.com/en-us/microsoft-copilot-studio/knowledge-copilot-studio)** - Supported sources, limits and authentication.

### Tools, including MCP servers

Tools let the agent **do** things, not only answer. Types:

| Tool | What it does |
|---|---|
| Prebuilt connector | Any Power Platform connector (Outlook, ServiceNow, Dataverse) |
| Custom connector | Your own API wrapped as a connector |
| Agent flow | A flow of actions the agent runs |
| Prompt | A single-turn model prompt |
| REST API | Call chosen endpoints of an API |
| **Model Context Protocol (MCP)** | Connect to an MCP server and use the tools and resources it exposes |
| Computer use | Operate a website or desktop app through its UI |

With generative orchestration on (the default) the agent picks the tool from its **name and description**, so a clear description matters. A tool can also run from a topic, can ask the user to confirm before running, and runs with the end user's or the maker's credentials. Admins' **data policies** decide which tools makers can add. Limit: 128 tools per agent, 25-30 recommended.

**[📖 Add tools to agents](https://learn.microsoft.com/en-us/microsoft-copilot-studio/add-tools-custom-agent)** - Tool types and settings.

**[📖 Connect to an MCP server](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agent-extend-action-mcp)** - Extend an agent with MCP.

### Publishing with channels

- An agent must be **published** before users can reach it, and **published again** after every change. Publishing updates every connected channel.
- Channels include **Teams and Microsoft 365 Copilot**, SharePoint, WhatsApp, a demo website, your own website, a mobile app, Facebook, and Azure Bot Service channels (Slack, Telegram, Twilio, email and others).
- Authentication: **Authenticate with Microsoft** (default; Entra ID in Teams, Power Apps and Copilot), **Authenticate manually**, or **No authentication** (anyone with the link; then tools can't use user credentials).
- The demo website is for testers, not customers.

**[📖 Publish and deploy your agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/publication-fundamentals-publish-channels)** - Publishing, channels and authentication.

### Topics (background)

A **topic** is an authored conversation path with trigger phrases and nodes (message, question, condition, call a tool). System topics handle greetings, escalation and fallback. Dropped from the December bullets, but they are how classic agents work and still appear in Monitor.

**[📖 Topics](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-fundamentals)** - Authoring basics.

## Part 2: Managing agents

### Monitoring usage and adoption

The **Monitor** page (formerly Analytics) shows:

- **Active users** (daily and monthly; needs an authenticated agent)
- Sessions and **outcomes**: resolved, escalated, abandoned
- **Customer satisfaction** from surveys, sentiment, themes of user questions
- Knowledge source and tool use, and cost and savings (ROI)

Data is kept 360 days; transcripts 28 days in Copilot Studio. Testing in the test panel is not counted. Share the **Analytics Viewer** role to let someone see only the Monitor page.

**[📖 Monitor agent performance](https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-overview)** - Metrics and refresh rates.

### Agent evaluation

Automated, repeatable testing:

- A **test case** is a question (or a whole conversation) with an optional expected answer; a group of them is a **test set**.
- Test sets can be generated from knowledge or topics, imported from a file, or written by hand.
- Each run scores the answers (for example meaning match or text match) and four safety evaluators check for hateful, sexual, violent and self-harm content.
- Runs as the signed-in user; can be automated with REST APIs or connectors (for CI/CD).
- Test chat is for one-off checks while building; evaluation is for repeatable quality measurement.

**[📖 Agent evaluation](https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-agent-evaluation-intro)** - Test sets, methods and limits.

## Common scenarios

| Scenario | Answer |
|---|---|
| Agent must answer only from HR's SharePoint, respecting permissions | SharePoint knowledge source with user authentication |
| Agent must open a ticket in ServiceNow | Add a connector tool |
| Company already runs an MCP server for its CRM | Add an MCP tool |
| Users in Teams don't see a change | Publish again (or type "start over") |
| Prove a new version answers as well as the old one | Agent evaluation with the same test set |
| Leadership asks how many people use the agent | Monitor: active users |

## Key terms

- **Agent** - a Copilot Studio solution that uses AI, knowledge sources and tools to answer questions and take actions.
- **Knowledge source** - data an agent searches to ground its generative answers, such as a website, SharePoint, Dataverse or uploaded files.
- **Generative orchestration** - the default agent mode where AI chooses which topic, tool or knowledge source answers each request.
- **Tool** - a capability an agent can call to act, such as a connector, agent flow, prompt, REST API, MCP server or computer use.
- **MCP server** - a Model Context Protocol server whose tools and resources an agent can connect to and use.
- **Agent flow** - a flow of actions, built in Copilot Studio, that an agent runs as a tool.
- **Channel** - a place users reach a published agent, such as Teams, Microsoft 365 Copilot, a website or WhatsApp.
- **Topic** - an authored conversation path with trigger phrases and nodes in a Copilot Studio agent.
- **Test set** - a group of test cases used in agent evaluation to score an agent's answers repeatably.
- **Analytics Viewer** - a sharing role that lets someone see only an agent's Monitor page.
