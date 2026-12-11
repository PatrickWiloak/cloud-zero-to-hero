# GitHub Administration High-Yield Scenarios

## Scenario 1: Enterprise Identity Setup

**Scenario**: A company with 500 developers is migrating to GitHub Enterprise Cloud. They use Okta as their identity provider and want centralized authentication, automated user provisioning, and team synchronization. What should be configured?

**Solution Pattern**:
- **SAML SSO**: Configure at the organization level with Okta as the IdP
- **SCIM**: Enable automated provisioning so users are created/deactivated based on Okta
- **Team Sync**: Map Okta groups to GitHub teams for automatic team membership
- **2FA**: Require 2FA for all organization members as an additional security layer

**Common Distractors**:
- Configuring SCIM without SAML (SCIM requires SAML as a prerequisite)
- Using EMU when standard SAML/SCIM is sufficient (EMU restricts users from personal activity)
- Setting up SSO at the repo level (SSO is org or enterprise level)

---

## Scenario 2: Actions Policy Design

**Scenario**: A security team requires that only approved GitHub Actions can be used across the organization. Internal actions and select verified creators should be allowed, but arbitrary third-party actions should be blocked.

**Solution Pattern**:
- Set Actions policy to "Allow select actions"
- Allow actions by GitHub (actions/*)
- Allow actions by verified creators (optional)
- Allow specific third-party actions by owner/repo
- Set GITHUB_TOKEN default to read-only
- Require approval for first-time contributors on fork PRs

**Common Distractors**:
- Setting "Allow all actions" (does not restrict third-party actions)
- Setting "Local actions only" (too restrictive, blocks GitHub's own actions)

---

## Scenario 3: Repository Governance

**Scenario**: An enterprise needs to enforce consistent branch protection across all 200 repositories. The main branch should require PR reviews, status checks, and signed commits. How should this be implemented?

**Solution Pattern**:
- Use **organization-level rulesets** (not individual branch protection rules)
- Create a ruleset targeting the `main` branch across all repositories
- Configure: require PR reviews (2 reviewers), require status checks, require signed commits
- Use bypass list for release automation service accounts
- Enterprise-level rulesets for policies that span multiple organizations

**Common Distractors**:
- Configuring branch protection rules on each repo individually (does not scale)
- Using branch protection instead of rulesets (rulesets support org-level application)

---

## Scenario 4: GHAS Rollout

**Scenario**: An enterprise wants to enable GitHub Advanced Security across 50 private repositories. They need code scanning, secret scanning, and dependency management. Budget constraints limit GHAS licensing.

**Solution Pattern**:
- GHAS is licensed per committer for private repos (not per repo)
- Enable GHAS at the organization level
- Start with default CodeQL setup for code scanning (simpler)
- Enable secret scanning with push protection
- Dependabot alerts and security updates (included free)
- Use security overview to prioritize remediation
- Roll out in phases to manage committer count

**Common Distractors**:
- Thinking GHAS is free for private repos (it is only free for public repos)
- Confusing Dependabot (free) with GHAS code/secret scanning (paid for private)

---

## Scenario 5: Audit and Compliance

**Scenario**: An auditor asks for evidence of all repository creation, permission changes, and secret access over the last 90 days. How do you provide this?

**Solution Pattern**:
- Use the **audit log** with filters for relevant actions
- Filter by action categories: `repo.create`, `org.update_member`, `org_secret.*`
- Export via API for the 90-day period
- Set up **audit log streaming** to external SIEM for ongoing compliance
- IP allow lists can provide additional access control evidence

---

## Scenario 6: Enterprise Managed Users

**Scenario**: A regulated financial company needs complete control over developer accounts - no personal repos, no contributions to public projects, all activity auditable. Which approach should they use?

**Solution Pattern**:
- **Enterprise Managed Users (EMU)** - enterprise controls all user accounts
- Users are provisioned via SCIM from the corporate IdP
- Accounts are namespaced (username_company)
- Users cannot create personal repos or interact with public repos
- Full audit trail of all user activity

**When EMU is NOT the right choice**:
- Company wants developers to contribute to open source
- Developers need personal GitHub accounts
- Less strict compliance requirements

---

## Scenario 7: Collecting Diagnostic Data for GitHub Support

**Scenario**: Users of a GitHub Enterprise Server (GHES) instance have seen intermittent 500 errors for five days. The administrator opens a ticket, and GitHub Support wants logs that go back to when the errors began. The administrator has SSH access to the instance. What should they collect?

**Solution Pattern**:
- Match the file to the question Support is asking:
  - **Diagnostics file**: the instance's settings and environment
  - **Support bundle**: a diagnostics file plus sanitized logs from the past two days by default
  - **Extended support bundle**: a diagnostics file plus sanitized logs from the past eight days
- The errors began five days ago, so choose the **extended support bundle**
- Create it over SSH. The `-x` flag makes the bundle extended:

```bash
ssh -p 122 admin@HOSTNAME -- 'ghe-support-bundle -o -x' > support-bundle.tgz
```

- Upload the file to the open ticket

**Common Distractors**:
- Running `ghe-support-bundle -o` without `-x` (the default two days of logs miss the start of the problem)
- Sending only the output of `ghe-diagnostics` (it describes settings and environment, and does not include the log files)
- Looking for the extended bundle in the Management Console (it offers the diagnostics file and the standard bundle, but the extended bundle needs SSH)

**[📖 Providing data to GitHub Support](https://docs.github.com/en/enterprise-server@latest/support/contacting-github-support/providing-data-to-github-support)** - What each file contains and how to create and upload it

---

## Scenario 8: Choosing a Support Ticket Priority

**Scenario**: The replica node in a production GHES high availability setup has failed. The primary still serves all users at normal speed, but the instance has lost its redundancy. The administrator is writing the support ticket. Which priority fits?

**Solution Pattern**:
- Ask two questions: is production failing, and how much does it affect the business?
- Production is affected but the business impact is limited, so this is **High**
- Describe the business impact and suggest an urgency in the ticket. GitHub sets the priority and can change it later
- Know when each level applies:
  - **Urgent**: production is failing and the failure directly impacts the operation of your business
  - **High**: production is failing, but the impact on your business is limited
  - **Normal**: limited or moderate issues, or general questions about running the instance
  - **Low**: a question or suggestion that is not time-sensitive and does not block your team

**Common Distractors**:
- Asking for Urgent because the failure is in production (Urgent also needs a direct impact on business operations, such as an outage of core Git functionality for all users)
- Asking for Normal because users have not noticed (reduced redundancy from a failed high availability node is one of GitHub's examples of High)
- Asking for Low because there is a working primary (Low is for questions and suggestions, not a production failure)

**[📖 About ticket priority](https://docs.github.com/en/enterprise-server@latest/support/learning-about-github-support/about-ticket-priority)** - GitHub's definitions and examples for each priority level

## Key Decision Factors

### Domain Priority for Study
1. **Manage User Identities (20%)** - SAML, SCIM, EMU, roles
2. **Manage Actions (20%)** - Policies, runners, secrets
3. **Support Enterprise (15%)** - Plans, support, migration
4. **Manage Repositories (15%)** - Branch protection, rulesets, policies
5. **Manage GHAS (15%)** - Licensing, enablement, features
6. **Enterprise Administration (15%)** - Audit logs, policies, governance
