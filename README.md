# CJ. Williams
### Identity & Access Management Engineer | AI-Assisted IAM Automation | Zero Trust Architect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-cjwilliamstech-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/cjwilliamstech)
[![Website](https://img.shields.io/badge/Website-cjwilliamstech.com-0a0e17?style=flat&logo=google-chrome&logoColor=white)](http://cjwilliamstech.com)
[![Email](https://img.shields.io/badge/Email-cw@cjwilliamstech.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:cw@cjwilliamstech.com)
[![Location](https://img.shields.io/badge/Location-Honolulu%2C%20Hawaii-00c2ff?style=flat&logo=google-maps&logoColor=white)]()

</div>

---

## About Me

I'm an Identity and Access Management professional with hands-on experience managing enterprise-scale identity infrastructure in a critical infrastructure environment. My work centers on **Privileged Access Management**, **hybrid identity architecture**, and increasingly, **AI-assisted IAM automation** — using Microsoft Graph, PowerShell, and Azure OpenAI to build smarter, faster identity workflows.

I believe the future of IAM isn't just about managing access — it's about automating governance, detecting anomalies intelligently, and enforcing least-privilege principles at scale without slowing the business down.

This GitHub is where I build and share that work publicly.

---

## Core Focus Areas

```
Identity & Access Management    ████████████████████  Enterprise-scale
Privileged Access Management    ████████████████████  BeyondTrust Certified
Microsoft Entra ID / Azure AD   ███████████████████░  Deep hands-on
PowerShell + Graph Automation   ████████████████░░░░  Active development
AI-Assisted IAM Workflows       ████████████░░░░░░░░  Building now
```

---

## Certifications

| Certification | Issuer | Status |
|---|---|---|
| 🏆 BeyondTrust Password Safe Administrator | BeyondTrust | ✅ Active |
| 🏆 SC-900: Security, Compliance & Identity Fundamentals | Microsoft | ✅ Earned Apr 2024 |
| 📚 SC-300: Microsoft Identity & Access Administrator | Microsoft | 🔄 In Progress |
| 📋 AZ-500: Azure Security Engineer Associate | Microsoft | 🎯 Planned Q4 2026 |
| 📋 Okta Certified Professional | Okta | 🎯 Planned Q3 2026 |

---

## What I'm Building

### 🔐 Entra ID IAM Automation Library

Production-ready PowerShell scripts for automating identity lifecycle 
operations using the Microsoft Graph SDK. Built for IAM engineers and 
consultants who need reliable, auditable, least-privilege automation.

**Scripts available:**
- `New-EntraUser.ps1` — Interactive user provisioning with loop support, 
  group assignments, forced password reset, and full audit logging
- `Remove-EntraUser.ps1` — Six-step structured offboarding: revoke sessions 
  → disable → randomize password → remove groups → clear manager → optional deletion
- `Get-StaleAccounts.ps1` — Stale account detection with CSV export for 
  access review and remediation workflows
- `Get-UserAccessReport.ps1` — Full role and group membership reporting 
  per user — ideal for access reviews and audit requests
- `Get-ConditionalAccessReport.ps1` — Audit and export all Conditional 
  Access policies for compliance documentation and gap analysis
- `Import-EntraUsersFromCsv.ps1` — Bulk user provisioning from CSV — 
  automates high-volume onboarding workflows at scale
- `New-EntraGroup.ps1` — Security and Microsoft 365 group creation with 
  static or dynamic membership, owner assignment, and duplicate detection

**Coming next:**
- `Add-EntraGroupMember.ps1` — Bulk and individual group membership 
  management with audit logging
- `Get-MFAStatusReport.ps1` — Organization-wide MFA enrollment and 
  compliance status reporting
- `Get-PrivilegedRoleReport.ps1` — Privileged role assignment audit 
  across Entra ID — flags standing access and PIM eligibility gaps
---

### 🤖 AI-Assisted IAM Workflows *(In Development)*
> Integrating Azure OpenAI with Microsoft Graph to build intelligent identity automation — moving beyond scheduled scripts toward context-aware, anomaly-detecting IAM pipelines.

Planned projects:
- **AI Access Review Summarizer** — Pull group membership data via Graph, pass to Azure OpenAI, generate plain-English executive summary for non-technical stakeholders
- **Stale Access Anomaly Detector** — Flag unusual access patterns using AI scoring against baseline identity behavior
- **Natural Language IAM Query Tool** — Ask questions about your Entra ID tenant in plain English, get structured answers

---

## Tech Stack

<div align="left">

<img align="left" alt="Python" width="30px" style="padding-right:10px;" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" />
<img align="left" alt="GitHub" width="30px" style="padding-right:10px;" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/github/github-original-wordmark.svg" />
<img align="left" alt="Git" width="30px" style="padding-right:10px;" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg"/>
<img align="left" alt="amazon" width="30px" style="padding-right:10px;" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/amazonwebservices/amazonwebservices-original-wordmark.svg" />
<img align="left" alt="Linux" width="30px" style="padding-right:10px;" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg" />
<img align="left" alt="Bash" width="30px" style="padding-right:10px;" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/bash/bash-original.svg" />
<img align="left" alt="Azure" width="30px" style="padding-right:10px;" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/azure/azure-original.svg" />
<img align="left" alt="Powershell" width="30px" style="padding-right:10px;" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/powershell/powershell-original.svg"/>
<img align="left" alt="VSCode" width="30px" style="padding-right:10px;" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/vscode/vscode-original.svg" />

</div>

---

**Identity Platforms:** Microsoft Entra ID · Active Directory · BeyondTrust Password Safe

**Microsoft Graph:** User lifecycle · Group management · Conditional Access · PIM · Identity reporting

**Protocols:** OAuth 2.0 · SAML · OIDC · RBAC · MFA · SSO · Conditional Access

**Automation:** Microsoft Graph PowerShell SDK · Azure CLI · PowerShell scripting · Python

---

## Professional Focus

I work at the intersection of three areas that are increasingly converging in enterprise security:

**1. Identity Governance** — Making sure the right people have the right access, and nothing more. Lifecycle management, access reviews, privilege reduction.

**2. Privileged Access Management** — Protecting the accounts that can do the most damage. Credential vaulting, session governance, just-in-time access.

**3. AI-Assisted Automation** — Using Microsoft Graph + Azure OpenAI to build workflows that don't just execute tasks, but reason about identity data and surface insights human administrators would miss.

---

## 🐧 Linux & Open Source

**Daily driver:** Pop!_OS | **Dev server:** Ubuntu 22.04 LTS

Actively running and maintaining open source security infrastructure 
in my home lab:

- **OPNsense** — Enterprise-grade firewall and routing on a dedicated 
  VP2410 4-port Intel Celeron J4125 appliance. Handles network 
  segmentation, VPN, and perimeter security for the lab environment
- **Wazuh** — SIEM and XDR platform for security monitoring, threat 
  detection, and identity-related event correlation
- **Pi-hole** — Network-level DNS filtering and traffic visibility 
  across the lab environment

Building toward integrating open source IAM tooling alongside my 
Microsoft identity stack — including **Keycloak**, **OpenLDAP**, and 
**HashiCorp Vault** — to develop platform-agnostic identity and 
secrets management skills.

---

## Open To

- **IAM consulting engagements** — implementations, assessments, architecture reviews
- **Contract and fractional IAM work** — remote, part-time or project-based
- **Collaboration** on open-source IAM tooling and automation projects

---

<div align="center">

*Building toward a future where identity security is intelligent, automated, and accessible.*

[![GitHub Stats](https://github-readme-stats.vercel.app/api?username=cjwilliamstech&show_icons=true&theme=dark&hide_border=true&bg_color=0a0e17&title_color=00c2ff&icon_color=00e5b0&text_color=e2e8f0)](https://github.com/cjwilliamstech)

</div>
          
          
          
          
          
          
