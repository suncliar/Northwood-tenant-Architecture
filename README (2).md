# Northwood Architects: Governed Microsoft 365 Tenant

> A governed Microsoft 365 Business Premium tenant for a 45-person architecture practice, covering identity, privileged access, email security, collaboration and external sharing. It was built from scratch in the admin centers, with no PowerShell.

**Author:** Folorunso Sunkanmi Johnson
**Level:** Beginner to Intermediate | **Effort:** 10 to 15 hours over 2 weeks
**Workloads:** Entra ID (IAM, PIM, Conditional Access) · Exchange Online · SharePoint · OneDrive · Teams

---

## 1. The scenario

Northwood Architects grew from 12 to 45 staff in three years and ran on Dropbox and personal Gmail. They are opening a second office and need a properly governed Microsoft 365 environment from day one.

- **Four departments:** Design, Project Management, Finance, Business Development
- **Constant external collaboration** with planning consultants, structural engineers, interior designers and clients
- **Design IP must stay in. Finance must stay internal.**

## 2. Architecture

![Northwood architecture](diagrams/architecture.png)

![Identity flow: PIM, Conditional Access, sign-in](diagrams/identity-flow.png)

Editable sources: [`diagrams/architecture.drawio`](diagrams/architecture.drawio) · [`diagrams/identity-flow.drawio`](diagrams/identity-flow.drawio)

## 3. What was built

| Workload | Key controls |
|---|---|
| **Entra IAM** | 4 department security groups plus an Operations admin group; Microsoft 365 group naming policy with a `{DEPT}-` prefix and blocked words; Team and group creation restricted to Operations |
| **PIM** | Global, Teams, SharePoint and Exchange Admin roles are **eligible, not active**; activation needs MFA, a business justification and has a 4-hour maximum |
| **Conditional Access** | MFA for all users; legacy authentication blocked; compliant device required for sign-in from untrusted countries; MFA enforced on admin role activation |
| **Exchange Online** | 4 shared mailboxes (info, careers, projects, finance); a dynamic distribution list per department; tuned anti-spam and anti-phishing; SPF, DKIM and DMARC; mail flow rule for WeTransfer and Dropbox links |
| **SharePoint** | Communication-site intranet; hub site connecting the department sites; project template for new client projects; external sharing set per site |
| **OneDrive** | 1 TB per user; 90-day retention after offboarding |
| **Teams** | 4 department teams aligned to Entra groups; Public, Internal and Confidential sensitivity labels; shared channel with a structural engineering partner tenant; group expiration policy |

## 4. Success criteria and evidence

| # | Test | Expected result | Evidence |
|---|---|---|---|
| 1 | Invite a guest to the Finance site | Fails with the expected sharing error | [screenshot](screenshots/03-sharepoint-onedrive/) |
| 2 | Standard user tries to create a Team | Blocked | [screenshot](screenshots/04-teams/) |
| 3 | External email with a WeTransfer link | Lands in the reviewer mailbox | [screenshot](screenshots/02-exchange-online/) |
| 4 | Shared channel with the partner tenant | Works in both directions | [screenshot](screenshots/04-teams/) |
| 5 | SPF, DKIM and DMARC on mail-tester.com | All pass | [screenshot](screenshots/02-exchange-online/) |
| 6 | Global Admin PIM activation | Requires MFA and a justification | [screenshot](screenshots/01-entra-iam-pim/) |

> Replace each link with the exact screenshot filename once uploaded.

## 5. Repository structure

```
.
├── README.md
├── docs/
│   ├── northwood-tenant-handover-runbook.md   # 5-page runbook
│   ├── handover-notes.md
│   ├── reflection.md                          # 500-word trade-offs
│   └── sample-consulting-invoice.md
├── diagrams/                                  # .drawio sources + .png exports
├── screenshots/
│   ├── 01-entra-iam-pim/
│   ├── 02-exchange-online/
│   ├── 03-sharepoint-onedrive/
│   └── 04-teams/
└── scripts/
    └── README.md                              # why this folder is empty
```

## 6. Documentation

- [Tenant handover runbook](docs/northwood-tenant-handover-runbook.md)
- [Handover notes](docs/handover-notes.md)
- [Reflection on trade-offs](docs/reflection.md)
- [Sample consulting invoice](docs/sample-consulting-invoice.md)

## 7. Why there are no scripts

PowerShell was out of scope. Everything was configured through the Microsoft Entra, Exchange, SharePoint and Teams admin centers, and a few settings used Graph Explorer. The exact paths and queries are listed in [`scripts/README.md`](scripts/README.md).

## 8. Skills demonstrated

Identity and access management · Privileged Identity Management · Conditional Access design · Email authentication and threat protection · Information governance with sensitivity labels · External collaboration controls · Technical documentation and handover

## 9. Licensing note

PIM requires **Microsoft Entra ID P2**. Microsoft 365 Business Premium includes Entra ID P1, so P2 was added as a trial or add-on for this build.

## 10. Contact

**Folorunso Sunkanmi Johnson**: [LinkedIn](https://www.linkedin.com/in/your-profile) · sukkiesincliar@gmail.com

---
*This is a fictional scenario built for learning and portfolio purposes. No real client data is included, and tenant identifiers have been redacted from screenshots.*
