# Microsoft Power Platform Fundamentals (PL-900)

## Exam Overview

The Power Platform Fundamentals certification validates foundational knowledge of the core components of the Microsoft Power Platform and their business value. This exam is intended for candidates who aspire to improve productivity by automating business processes, analyzing data to produce business insights, and acting more effectively by creating simple app experiences.

**Exam Details:** (checked 2026-12-19 against the [certification page](https://learn.microsoft.com/en-us/credentials/certifications/power-platform-fundamentals/) and [study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-900))
- **Exam Code:** PL-900
- **Duration:** 45 minutes (certification page)
- **Number of Questions:** Not stated by Microsoft
- **Passing Score:** 700 or greater (study guide)
- **Question Types:** Not listed for this exam; Microsoft's exam sandbox shows the possible types
- **Cost:** Priced by the country or region where it is proctored (USD 99 in the US is a commonly quoted figure, not read on the page)
- **Prerequisites:** None
- **Outline:** skills measured as of December 18, 2026 (English). Same five domains and weights as the July 24, 2026 outline; the change log marks every change Minor. Localized exams follow about eight weeks later.

> **Notes follow the December 2026 outline.** Power BI is no longer in the skills measured and building Power Pages sites is not tested (only their business value). Copilot Studio agents (formerly Power Virtual Agents) are a full domain. One notes page per domain (linked under each domain below), and a [practice plan](./practice-plan.md) built on the same five domains.

## Exam Domains

From the [study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-900) (skills measured as of December 18, 2026).

**What changed on 2026-12-18 (vs July 24, 2026):** weights unchanged. Plan designer is now "plan agents"; the Copilot Studio bullets no longer name conversation paths with topics, agent flows or Microsoft Agent 365; minor wording in business value and administration.

### 1. Describe the business value of Microsoft Power Platform (5-10%)

Notes: [power-platform-business-value.md](./notes/power-platform-business-value.md)

- Value of Power Apps, Power Automate, Dataverse, connectors, Power Pages, generative AI features, and Copilot Studio agents

### 2. Manage the Microsoft Power Platform environment (20-25%)

Notes: [dataverse-and-administration.md](./notes/dataverse-and-administration.md)

- **Dataverse:** traditional databases vs Dataverse; tables, columns and relationships; forms and views; business logic including Power Fx; using AI to create and edit tables
- **Administration and governance:** environments; the security model; data privacy and accessibility; monitoring and analytics; ALM with Power Platform pipelines

### 3. Demonstrate the capabilities of Power Apps (20-25%)

Notes: [power-apps-capabilities.md](./notes/power-apps-capabilities.md)

- **Capabilities and use cases:** canvas apps, model-driven apps, plan agents, code apps
- **Building basic apps:** using AI to create canvas and model-driven apps; AI-powered apps with the vibe experience (preview; Microsoft's page says Vibe retires 2026-12-31)

### 4. Demonstrate the capabilities of Power Automate (20-25%)

Notes: [power-automate-capabilities.md](./notes/power-automate-capabilities.md)

- **Use cases:** cloud and desktop flows; approvals, Teams, Outlook, SharePoint, Forms and document automation
- **Building basic flows:** connector triggers and actions; using AI to create and modify cloud and desktop flows

### 5. Describe features and capabilities of agents in Microsoft Copilot Studio (20-25%)

Notes: [copilot-studio-agents.md](./notes/copilot-studio-agents.md)

- **Building agents:** use cases; knowledge sources; tools, including MCP servers; publishing to channels
- **Managing agents:** monitoring usage and adoption; agent evaluation

## Study Tips

### Recommended Study Timeline: 4-5 weeks
1. **Week 1:** Business value and Dataverse
2. **Week 2:** Administration and governance, Power Apps
3. **Week 3:** Power Automate
4. **Week 4:** Copilot Studio agents
5. **Week 5:** Practice Assessment, weak areas, exam

Day-by-day tasks and labs: [practice-plan.md](./practice-plan.md).

### Key Study Resources
- **Microsoft Learn Learning Paths:**
  - Get started with Power Platform
  - Create a canvas app in Power Apps
  - Create a model-driven application in Power Apps
  - Automate a business process using Power Automate
  - Build agents in Microsoft Copilot Studio (formerly Power Virtual Agents)

### Hands-on Practice
- Sign up for Power Platform trial
- Explore an environment in the Power Platform admin center
- Build simple canvas and model-driven apps
- Create automated flows with Power Automate
- Build a basic agent in Copilot Studio with a knowledge source and a tool, publish it, and run an agent evaluation
- Explore Dataverse and data connectivity

### Exam Strategy
- Understand when to use each Power Platform component
- Focus on business scenarios and use cases
- Know the integration capabilities between components
- Understand licensing and deployment options
- Practice identifying appropriate solutions for business needs

### Common Gotchas
- Distinguish between canvas apps and model-driven apps
- Understand different types of Power Automate flows
- Know what an environment is and how Dataverse security roles apply
- Understand Dataverse vs external data sources
- Be familiar with connector limitations and capabilities

## 📚 Comprehensive Study Resources

**👉 [Complete Azure Study Resources Guide](../../../.templates/resources-azure.md)**

For detailed information on courses, practice tests, hands-on labs, communities, and more, see our comprehensive Azure study resources guide which includes:
- Official Microsoft Learn paths (FREE)
- Top-rated video courses with specific instructors
- Practice test platforms with pricing and comparisons
- Hands-on lab environments and free tier details
- Community forums and study groups
- Essential tools and Azure CLI resources
- Pro tips and budget-friendly study strategies

### Quick Links (PL-900 Specific)
- **[PL-900 Official Exam Page](https://learn.microsoft.com/en-us/credentials/certifications/power-platform-fundamentals/)** - Registration and exam details
- **[Microsoft Learn - PL-900 Learning Path](https://learn.microsoft.com/en-us/certifications/power-platform-fundamentals/)** - FREE official study path
- **[Azure Documentation](https://docs.microsoft.com/en-us/azure/)** - Complete Azure documentation
- **[Azure Free Account](https://azure.microsoft.com/en-us/free/)** - $200 free credit for hands-on practice

## Key Components Quick Reference

### Power Apps
- **Canvas Apps:** Flexible, pixel-perfect apps for any device
- **Model-driven Apps:** Data-focused apps based on Dataverse
- **Plans and code apps:** whole solutions from a description; developer-written web apps on the platform

### Power Pages (value only)
- **External-facing websites** on Dataverse data; building sites is not tested

### Power Automate
- **Cloud Flows:** Automated workflows between apps and services
- **Desktop Flows:** Robotic Process Automation (RPA)
- **AI:** create and modify cloud and desktop flows with Copilot

### Copilot Studio (formerly Power Virtual Agents)
- **Purpose:** Building and managing agents
- **Key Features:** Knowledge sources, tools (including MCP servers), publishing to channels, monitoring, agent evaluation
- **Use Cases:** Customer service, FAQ automation, internal help desk

### Dataverse
- **Purpose:** Secure, cloud-based data platform
- **Key Features:** Business logic, security, integration
- **Benefits:** Common data model, scalability, compliance

Remember: This exam focuses on understanding business scenarios and knowing which Power Platform component to use for different requirements. Hands-on experience with each component is highly recommended.