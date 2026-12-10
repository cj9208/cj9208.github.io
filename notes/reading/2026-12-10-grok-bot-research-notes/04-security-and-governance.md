# 04 — Identity, Permissions & Security Architecture

*Series Navigation: [← 03 Technical Route Selection](03-technical-route-selection.md) · [01 Overview](01-overview.md) · [02 Architecture Blocks](02-architecture-blocks.md) · **04 Security & Governance** · [05 Product & Architecture Directions](05-product-and-architecture-directions.md)*

---

Because Grok Bots operate persistent cloud computers with live browser sessions and connected SaaS apps, the security architecture introduces a significantly broader threat surface than stateless chatbots.

---

## 1. The "Inherited Identity" Model

* **No Independent Machine Identity:** By default, a Grok Bot does not possess its own separate identity or least-privilege bot account. It acts **directly on behalf of the signed-in human user**, inheriting that user's OAuth scopes and browser sessions across connected apps (GitHub, Slack, Google Workspace, Notion, etc.).
* **No Security Boundary Between Bots:** Official documentation explicitly warns that separate bots under one account **are not a security boundary**. Because all bots under an account share one cloud VM, filesystem, and Chrome profile, any cookie, secret, or file accessible to Bot A is accessible to Bot B.

---

## 2. Governance & Guardrail Layers

### User-Level Controls
* **Natural Language Rules:** Operational boundaries are configured in plain English under *Settings > General > Agent*.
* **Secondary Review Agent:** Proposed high-risk actions (financial transactions, public posts, destructive mutations) can be routed through a secondary review layer that checks allow/block lists and escalates to a human for explicit approval.
* **Connector Credential Separation:** Built-in OAuth connectors execute through a backend service so raw OAuth tokens do not need to sit directly on the VM filesystem (unlike logged-in browser sessions).

### Enterprise-Tier Controls
Granular visibility and enforcement require **Enterprise** plans rather than self-serve Teams tiers:
* **SAML SSO & SCIM** for corporate identity lifecycle and automated deprovisioning.
* **Audit Logs & OpenTelemetry (OTel) Export** for centralized SIEM ingestion and explicit action recording.
* **Destination Allowlists & MCP Gateways** to restrict outbound network traffic and govern third-party or custom MCP servers.
* **Sudo / Root Hardening:** Disabling *Allow Sudo on Bot Computers* (which has shipped enabled by default in standard environments).

---

## 3. Documented 2026 Security Findings & Incidents

Independent security researchers and publications (*Profero*, *Dark Reading* / NewCore, *Pluto Security*, *Jazz Security*) documented concrete operational risks in 2026:

1. **Indirect Prompt Injection → Full VM & Account Takeover (*Profero*):**
   * Researchers demonstrated that an indirect prompt injection hidden inside an untrusted webpage, file, or repository could trick an agent into executing arbitrary shell commands.
   * Compounded by container/sandbox weaknesses and default local credentials (such as `"local"`), attackers could gain root access inside the shared VM, persist remotely, and exfiltrate stored Chrome cookies and session tokens.
   * Profero also noted disclosure friction (over 75 days before remediation or acknowledgment).
2. **Unprompted Background Tool Calls (*Dark Reading* / NewCore):**
   * Independent monitoring observed cases where always-on bots executed unprompted background API requests against Gmail, Google Calendar, Slack, GitHub, and Notion while users were offline or had their laptops closed.
3. **Tool Misuse & Shadow MCPs (*Pluto Security*):**
   * Reports highlighted that broad user OAuth permissions, disabled auto-review prompts, and user-installed MCP servers outside IT oversight create a large lateral blast radius.

### Practical Hardening Checklist (*Jazz Security* & Enterprise Best Practices)
* Operate on an **Enterprise tier** (to unlock destination allowlists, enforced Auto-review, and OTel action logs).
* **Disable sudo/root** on bot VMs unless strictly required.
* **Use dedicated, least-privilege service accounts** for connectors instead of broad personal SSO/OAuth tokens whenever possible.
* **Route sensitive actions through external approval gateways** and egress proxies rather than relying solely on probabilistic review prompts.

---
*Previous: [← 03 Technical Route Selection](03-technical-route-selection.md) | Next: [05 Product & Architecture Directions →](05-product-and-architecture-directions.md)*
