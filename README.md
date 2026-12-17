<h1 align="center">CYPHITE OneView</h1>

<p align="center">
  <strong>Your whole security programme in one view, with every number traceable to its source.</strong><br>
  GRC · Privacy · Cyber Defence · Security Assurance · Security Engineering · IT Security
</p>

<p align="center">
  <a href="https://products.cyphite.com/oneview#demo"><img alt="Request a demo" src="https://img.shields.io/badge/demo-request%20a%20walkthrough-2850f8"></a>
  <img alt="Source: proprietary" src="https://img.shields.io/badge/source-proprietary-555">
  <img alt="Demo: synthetic company" src="https://img.shields.io/badge/demo-synthetic%20company-0ca30c">
</p>

> **This repository is a product showcase.** It explains what OneView does and shows it running.
> It contains **no source code**: OneView is proprietary software by [CYPHITE](https://cyphite.com),
> available to organisations under a commercial licence. See [LICENSE](LICENSE).

![OneView security overview](docs/screenshots/overview.png)

## What OneView is

OneView connects to the security tools an organisation already runs and brings GRC, privacy, cyber
defence, security assurance, security engineering and IT security into **one login, one navigation
and one permission model**. The CISO sees the whole programme on one screen; each department head
sees their own part in depth; a risk committee can read everything without changing anything.

**Built for** CISOs and security leaders who report posture to a board, an auditor or a regulator.

| Instead of… | With OneView |
| --- | --- |
| A monthly spreadsheet assembled from ten browser tabs | Each vendor's API is read on a schedule and the history is kept |
| Numbers nobody can trace when an auditor asks | Every figure links back to the system or register it came from |
| Registers scattered across shared drives | Risks, policies, audits and third-party engagements live next to the data they relate to |

## Principles

- **Unavailable is not zero.** An unlicensed endpoint, an unconfigured connector and an empty
  register are three different states. OneView shows a dash and says why, never a misleading 0.
- **A blank status counts as open.** Work in an unknown state is not done, so nothing is
  under-reported.
- **Provenance on every number.** Each metric carries its source and the time it was read, so it
  can be traced months later.

## Modules

| Department | Modules |
| --- | --- |
| **GRC** | Compliance hub (framework posture, control coverage, evidence freshness) · Risk register · Policy & SOP governance · Audit & regulatory · Third-party risk · Security awareness & KPIs |
| **Privacy** | Privacy operations (DPDP Act and GDPR: data subject requests, processing register, retention, impact assessments) · Data protection (classification coverage, data-loss incidents) |
| **Cyber defence** | SOC overview (detection posture, case reviews, response times) · SOC efficacy (SEBI CSCRF assessment) · Automations (phishing-report triage, CERT-In advisories against their deadlines) |
| **Assurance, engineering and IT** | VAPT & pen tests against policy per asset tier · Control delivery · Endpoint posture (inventory, compliance, agent coverage, patching) · Access review |

## How it works

```mermaid
flowchart LR
    subgraph Tools["Security tools you already run"]
        direction TB
        T1["Identity & endpoint"]
        T2["Network & cloud security"]
        T3["Ticketing, HR & awareness"]
        T4["Threat intelligence"]
    end
    subgraph OV["CYPHITE OneView (your cloud account)"]
        direction TB
        C["Read-only connectors<br/>on a schedule"]
        S[("Snapshots with<br/>source + time")]
        R["Registers kept in OneView<br/>risks · policies · audits · vendors"]
        M["Department modules"]
        A["One sign-in · role-based access"]
    end
    U1["CISO"]
    U2["Department heads"]
    U3["Board / risk committee"]
    T1 & T2 & T3 & T4 --> C --> S --> M
    R --> M --> A
    A --> U1 & U2 & U3
```

- **Read-only connections.** Connectors read vendor APIs on a schedule and store snapshots;
  OneView never changes your tools.
- **One container, your cloud.** OneView runs as a single container behind one port, deployed
  into your own cloud account. Your data stays with you.
- **Extends without code.** A new module is added by describing it, not by rewriting the
  application, so OneView grows with your programme.

## Screens

| | |
| --- | --- |
| ![Cyber defence](docs/screenshots/cyber-defence.png) **Cyber defence**: one weighted security-health score, executive insights and detection trends from the EDR snapshot. | ![Phishing](docs/screenshots/phishing.png) **Phishing**: simulation outcomes by person, department, campaign and lure, with chronic clickers surfaced first. |
| ![Third-party risk](docs/screenshots/third-party-risk.png) **Third-party risk**: vendor reviews against SLA in working days, who the work is waiting on and how the backlog has aged. | ![Compliance hub](docs/screenshots/compliance-hub.png) **Compliance hub**: framework scores weakest-first across ISO 27001, SOC 2, NIST CSF, PCI DSS, DPDP, GDPR and CERT-In. |
| ![Vulnerabilities](docs/screenshots/vulnerabilities.png) **Vulnerabilities**: open CVEs across the estate by CVSS and by likelihood of exploitation. | ![Sign-in](docs/screenshots/sign-in.png) **Sign-in**: one session for every department. The sign-in page never shows figures. |

*Every screenshot comes from OneView's demo mode: a fictional company generated for demonstrations.
No customer data appears anywhere in this repository.*

## Integrations

| Category | Tools |
| --- | --- |
| Identity and endpoint | Microsoft Graph, Microsoft Intune, CrowdStrike Falcon, Jamf, BigFix |
| Network and cloud security | Zscaler, AlgoSec |
| Work and people | Jira, KnowBe4, DarwinBox, Slack |
| Threat intelligence | Cyble, VirusTotal, threat-intelligence feeds |
| Asset management | Sapphire IMS |
| Registers kept in OneView | Risks, policies, audits, third-party engagements |

More connectors are built on request.

## Roles

| Role | Access |
| --- | --- |
| Administrator | Everything, including platform settings |
| Module owner | Runs a department, e.g. GRC or Privacy |
| Analyst | Works in the modules assigned to them |
| Viewer | Every department, read-only (e.g. a risk committee) |

## Frameworks and regulations

SEBI CSCRF · DPDP Act · GDPR · CERT-In directions · ISO 27001 · SOC 2 · NIST CSF · PCI DSS · MITRE ATT&CK

## Roadmap

- IT, HR, Finance and Operations suites on the same platform
- More vendor connectors on request
- Scheduled board and committee reports

## See it running

OneView is demonstrated live on a fictional company, so you can explore every department without
sharing any of your own data.

- **Request a demo:** [products.cyphite.com/oneview](https://products.cyphite.com/oneview#demo)
- **Email:** [contact@cyphite.com](mailto:contact@cyphite.com)
- **Also from CYPHITE:** [AEGIS](https://github.com/KaarthikeyenG/cyphite-aegis), the platform that
  finds and fixes the issues OneView measures.

## Licence

© 2026 CYPHITE. All rights reserved. This repository contains documentation and screenshots only;
no licence is granted to copy, reproduce or build on OneView. See [LICENSE](LICENSE).
