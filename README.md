<h1 align="center"><img src="./assets/in-case-of-crisis-logo.png" width="32" align="absmiddle"> In Case of Crisis — Microsoft 365 Copilot Plugin</h1>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.2.2-203864" alt="version 1.2.2">
  <img src="https://img.shields.io/badge/platform-Microsoft%20365%20Copilot%20%7C%20Copilot%20Studio%20%7C%20Azure%20AI%20Foundry-3E91C5" alt="Microsoft 365 Copilot | Copilot Studio | Azure AI Foundry">
  <img src="https://img.shields.io/badge/status-active-27AE60" alt="status active">
</p>

<p align="center"><img src="./assets/rockdove-logo.png" width="18" align="absmiddle"> <em>Built by RockDove Solutions</em></p>

---

<h2 align="center">Skool Community</h2>

<p align="center"><strong>New to In Case of Crisis AI? Start here.</strong></p>

<p align="center">
  Your step-by-step guide to adding In Case of Crisis to Microsoft Copilot.<br>
  Follow it after you sign up.
</p>

<p align="center">
  <a href="./docs/icc-mcp-connector-install-guide-copilot-v2.0.pdf"><img src="https://img.shields.io/badge/%F0%9F%93%84%20Open%20the%20Install%20Guide-PDF%20v2.0-203864?style=for-the-badge" alt="Open the Install Guide, PDF v2.0"></a>
</p>

<p align="center"><sub>Prefer to follow along on this page? Jump to <a href="#getting-started">Getting started</a>.</sub></p>

---

> *The rest of this page is reference material for the connector.
> If you just signed up, the install guide above is all you need.*

In Case of Crisis MCP puts your organization's approved crisis, emergency, and incident-response protocols inside Microsoft 365 Copilot, Copilot Studio agents, and Azure AI Foundry. When an employee describes a workplace safety situation, the agent pulls the matching protocol from your In Case of Crisis account and returns it verbatim, with its citation. It doesn't improvise or paraphrase safety-critical steps.

> **Not an emergency dispatch service.** If anyone is in immediate danger, contact local emergency services first.

## Publisher

RockDove Solutions, Inc. ([incaseofcrisis.ai](https://www.incaseofcrisis.ai/), [rockdovesolutions.com](https://www.rockdovesolutions.com))

## Prerequisites

- An active **In Case of Crisis** subscription with your organization's protocols loaded. Without one, the connector has nothing to return.
- An In Case of Crisis user account for each person who'll use the connector.
- Microsoft 365 Copilot, Copilot Studio, or Azure AI Foundry. A Microsoft 365 admin has to allow the app in the Microsoft 365 admin center. A Power Platform admin has to allow the connector in data policies for Copilot Studio.

## Supported operations

No operation creates, changes, or deletes protocols. The `protocols__*` tools only read, as do the forms list, submitted-reports list, and `list_organizations`. `incidentreports__start_incident_report` returns a short-lived link, and the user submits the report on that form page. `switch_organization` changes which of the user's organizations is active for later calls.

| Tool | Purpose | Key inputs |
|---|---|---|
| `protocols__list_crisis_protocols` | Search or browse the organization's approved protocols, plans, playbooks, and preparedness guidance. Always called first. | `query` (the situation in the user's words; omit to browse), `protocol_type` (`All`, `Custom`, or `Sponsored`) |
| `protocols__get_crisis_protocol` | Return one protocol's verbatim guidance, citation, and escalation contacts. | `name` (an exact name from the list results), `event_id` (preferred, authoritative), `asked` (the user's original wording) |
| `incidentreports__list_incident_report_forms` | List the forms available for filing a new incident report. | none |
| `incidentreports__start_incident_report` | Return a link to one form, valid for about 5 minutes. The user completes and submits the report on that form page. | `event_id` (required, from the forms list) |
| `incidentreports__get_submitted_incident_reports` | List the user's most recent submitted reports, or return one in full. | `incident_id` (optional), `max_return` (1 to 50, default 10), `include_report_html` (optional, with `incident_id`) |
| `list_organizations` | List the organizations the user belongs to and which one is active. | none |
| `switch_organization` | Make another of the user's organizations active, so every tool answers from that organization. Call it only when the user asks. | `org_id` (required, from `list_organizations`) |

Protocol sources:

- **Custom**: your organization's own plans.
- **Sponsored**: ICC-curated protocols drawn from federal guidance (CISA, FEMA, Ready.gov, OSHA, NIST), each with a citation.

## Authentication

The connector uses **OAuth 2.0 (authorization code)** with per-user delegated sign-in. The first time a user invokes a tool, they're asked to sign in to In Case of Crisis and grant consent. After that, tokens refresh on their own.

- Each user only sees the protocols their own organization is entitled to. Access is enforced server-side for every request.
- No shared API keys are used, and no credentials are stored in this package. The plugin uses Dynamic Client Registration (DCR) against the In Case of Crisis authorization server, so the manifest carries no `authorization` block.

## Getting started

### Copilot Studio

1. Open your agent and go to **Tools > Add a tool > Model Context Protocol**.
2. Select **In Case of Crisis MCP** and create a connection by signing in with your In Case of Crisis account.
3. Recommended agent instruction: *"When a user describes a workplace safety situation or asks for our emergency, crisis, safety, or incident-response plan, call list_crisis_protocols first and answer only from the protocol returned. Relay the steps verbatim with the citation. When a user wants to file an incident report, call list_incident_report_forms, ask which form if several fit, then call start_incident_report and give the user the link; never say a report was filed. Use get_submitted_incident_reports only to show reports the user already submitted. Call list_organizations or switch_organization only when the user asks which organization is active or wants to change it."*
4. Test it with prompts like the ones below.

### Microsoft 365 Copilot

After your admin deploys the app, ask Copilot about a workplace safety situation. Sign in when prompted.

### Example prompts

- "There's a fire on the 3rd floor. What do we do?"
- "What's our severe weather protocol?"
- "Walk me through our lockdown plan."
- "Show me all of our emergency plans."
- "I need to file an incident report."
- "Show the incident reports I submitted."
- "Which organization am I in?"

## Data handling

- **Sent to In Case of Crisis:** the user's situation text, the tool parameters, and the user's identity from the OAuth token. That's all the service needs to find and return the protocol.
- **Returned:** protocol text, the citation, and escalation contacts from your organization's plan, plus incident report form links and the user's submitted reports when asked.
- **Logged:** every request is recorded for audit (principal, tool, inputs, timestamp, server version, outcome) and kept for 365 days. See the [privacy policy](https://www.incaseofcrisis.ai/privacy).
- **Not used for:** model training, profiling, or automated decisions about individuals.

## Known issues and limitations

- **Narrow scope by design.** The connector covers workplace physical-safety situations: fire, weather, medical, security, evacuation, lockdown, and similar. It isn't meant for IT outages, PR incidents, or personal difficulties, and it can return no match for those.
- **No match means no answer.** If no protocol fits, the connector says so. It doesn't substitute general knowledge. Agents shouldn't fill the gap with generated safety advice.
- **Exact names.** `get_crisis_protocol` needs an exact `name` (and preferably the `event_id`) from a prior `list_crisis_protocols` result. Guessed titles are rejected.
- **Organization content is customer-maintained.** The accuracy and currency of Custom protocols are the customer's responsibility. Review them in In Case of Crisis.
- **Sovereign clouds.** GCC, GCC High, DoD, and 21Vianet aren't supported.
- **Latency.** The first call after sign-in may take a few seconds while the session is set up.

## FAQ

**Does the connector change any data?**
Five tools only read. `incidentreports__start_incident_report` returns a short-lived link to an incident report form, and the user submits the report there. `switch_organization` changes which of the user's organizations is active for later calls, and only works for organizations the user belongs to. Neither changes protocols. Each is called only when the user asks, and Copilot asks permission before each tool call.

**Can users see another organization's protocols?**
No. Results are scoped to the signed-in user's organization by the server for every request.

**Does it make decisions about people?**
No. It retrieves approved protocols. Any decision stays with the people following the plan.

## Support

- Email: support@incaseofcrisis.com
- Product site: <https://www.incaseofcrisis.ai/>
- Privacy: <https://www.incaseofcrisis.ai/privacy>
- Terms of use: <https://www.incaseofcrisis.ai/terms>
