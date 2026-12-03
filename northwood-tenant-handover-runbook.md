# Northwood Architects tenant handover

**Document type:** Runbook | **Audience:** Head of Operations and IT support | **Version:** 1.0
**Tenant:** northwood.example.com (replace with your domain) | **Licence:** Microsoft 365 Business Premium plus Entra ID P2

---

## Page 1: Overview and identity foundations

### 1.1 Purpose
This runbook documents how the Northwood Architects tenant was configured, how to operate it, and how to verify that each control still works. It is written for the Head of Operations, who owns the tenant.

### 1.2 Design principles
1. **Least privilege.** Admin roles are eligible, never permanently active.
2. **Design IP stays in.** Confidential content cannot be shared with guests.
3. **Finance stays internal.** Guest access is blocked on the Finance site and team.
4. **Controlled collaboration.** External work happens through named guests and shared channels, not personal accounts.

### 1.3 Groups

| Group | Purpose | Members |
|---|---|---|
| NW-Design | Design department | Design staff |
| NW-ProjectManagement | Project Management department | PM staff |
| NW-Finance | Finance department | Finance staff |
| NW-BusinessDevelopment | Business Development department | BD staff |
| NW-Operations | Admin group; the only group allowed to create Teams | Head of Operations, IT |

**Path:** Entra admin center → Groups → All groups → New group (Security).

### 1.4 Naming policy and blocked words
- **Path:** Entra admin center → Groups → Naming policy.
- Prefix: attribute `[Department]` followed by `-` so groups appear as `Design-ProjectName`.
- Blocked words list: `CEO, Payroll, HR, Legal, Salary, Admin` (adjust to taste).
- Note: Global Admins and some admin roles are exempt from the policy.

### 1.5 Restricting group and Team creation
1. Entra admin center → Groups → General → set **Users can create Microsoft 365 groups** to **No** (applies tenant-wide).
2. The portal toggle cannot allow a specific group. In **Graph Explorer** (signed in as Global Admin, `Directory.ReadWrite.All` consented), create the directory setting from the **Group.Unified** template with:
   - `EnableGroupCreation = false`
   - `GroupCreationAllowedGroupId = <object ID of NW-Operations>`
3. Verify with a standard user (see section 6).

> Record the exact request body you used in your repo's `scripts/README.md`.

---

## Page 2: Privileged access and Conditional Access

### 2.1 PIM role configuration
**Path:** Entra admin center → Identity governance → Privileged Identity Management → Microsoft Entra roles.

| Role | Assignment type | Who | Max activation | MFA | Justification |
|---|---|---|---|---|---|
| Global Administrator | **Eligible** | Head of Operations, IT lead | 4 hours | Required | Required |
| Teams Administrator | **Eligible** | IT lead | 4 hours | Required | Required |
| SharePoint Administrator | **Eligible** | IT lead | 4 hours | Required | Required |
| Exchange Administrator | **Eligible** | IT lead | 4 hours | Required | Required |

Steps for each role: Roles → select role → **Settings** → Edit → on the Activation tab set maximum duration to 4 hours, select **On activation, require Azure MFA**, select **Require justification on activation** → Update. Then **Assignments** → Add assignments → **Eligible**.

### 2.2 Emergency access (break-glass)
- Two cloud-only Global Admin accounts with long random passwords stored offline.
- Excluded from all Conditional Access policies; sign-ins alerted by email.
- Tested every quarter.

### 2.3 Conditional Access baseline
**Path:** Entra admin center → Protection → Conditional Access → Policies.

| # | Policy | Users | Condition | Grant / block |
|---|---|---|---|---|
| CA01 | MFA for everyone | All users (exclude break-glass) | All cloud apps | Require MFA |
| CA02 | Block legacy authentication | All users (exclude break-glass) | Client apps: Exchange ActiveSync and other clients | Block |
| CA03 | Untrusted countries need compliant device | All users (exclude break-glass) | Location: any, excluding named location "Trusted countries" | Require compliant device |
| CA04 | Admin role activation needs MFA | PIM role requires MFA at activation (section 2.1); optionally also an admin-roles policy requiring MFA | Directory roles | Require MFA |

Deploy each policy in **Report-only** for several days and review sign-in logs before switching to **On**.

### 2.4 Intune compliance (dependency for CA03)
A device compliance policy (BitLocker, password, minimum OS) must exist and devices must be enrolled, otherwise CA03 locks out travelling staff.

---

## Page 3: Exchange Online

### 3.1 Shared mailboxes
**Path:** Exchange admin center → Recipients → Mailboxes → Add a shared mailbox.

| Mailbox | Full Access and Send As |
|---|---|
| info@ | NW-Operations, NW-BusinessDevelopment |
| careers@ | NW-Operations |
| projects@ | NW-ProjectManagement |
| finance@ | NW-Finance |

Shared mailboxes need no licence below 50 GB. Block interactive sign-in for the shared mailbox accounts.

### 3.2 Dynamic distribution lists
**Path:** Exchange admin center → Recipients → Groups → Dynamic distribution list.
One per department, with a rule on the user attribute **Department** equal to the department name. Populate the Department attribute for every user, because the lists depend on it.

### 3.3 Anti-spam and anti-phishing
**Path:** Microsoft Defender portal → Email and collaboration → Policies and rules → Threat policies.
- Apply the **Standard preset** to all users and the **Strict preset** to Finance and executives.
- Anti-phishing: enable impersonation protection for the Head of Operations, directors and Finance staff, plus domain impersonation for northwood.example.com and key partner domains. Enable mailbox intelligence.
- Safe Links and Safe Attachments (included with Business Premium) enabled for Office apps.
- Rationale: a professional services firm is a target for invoice fraud and payment-redirection phishing.

### 3.4 SPF, DKIM, DMARC
Add these at your DNS host.

| Record | Type | Value |
|---|---|---|
| SPF | TXT on `@` | `v=spf1 include:spf.protection.outlook.com -all` |
| DKIM | CNAME | `selector1._domainkey` and `selector2._domainkey` pointing to the values shown in Defender portal → Email authentication settings → DKIM |
| DMARC | TXT on `_dmarc` | Start with `v=DMARC1; p=none; rua=mailto:dmarc@northwood.example.com`, then move to `p=quarantine`, then `p=reject` once reports are clean |

Enable DKIM signing in the Defender portal after the CNAMEs resolve. Test by sending a message to mail-tester.com.

### 3.5 Mail flow rule
**Path:** Exchange admin center → Mail flow → Rules → Create a new rule.
- **Name:** Review external file-transfer links
- **Apply if:** sender is located **Outside the organization** AND subject or body matches `wetransfer.com`, `we.tl`, `dropbox.com`
- **Do:** **Redirect the message to** `reviewer@northwood.example.com`
- Keep an eye on false positives, and consider **Add recipient to the Bcc box** if redirecting disrupts legitimate client work.

---

## Page 4: SharePoint and OneDrive

### 4.1 Sites

| Site | Type | Purpose |
|---|---|---|
| Northwood Intranet | Communication site | News, policies, quick links; home site for the tenant |
| Design, Project Management, Finance, Business Development | Team sites (created with their Teams) | Department work |
| Project Template | Team site | Master copy for new client projects |

**Hub site:** SharePoint admin center → Sites → Active sites → select the Intranet or a dedicated "Northwood Hub" site → Hub → **Register as hub site**. Then associate each department site via **Hub → Associate with hub**. Set shared navigation and theme.

### 4.2 Project template
Build the **Project Template** site with the standard document libraries and folders (Briefs, Drawings, Consultant Inputs, Correspondence, Handover), plus a lists-based task tracker. Clone for each new client project using a **Teams team template** created from the existing team (Teams admin center → Team templates → Add → Create from an existing team), so the structure is repeatable without scripting. Record the template name here: `________`.

### 4.3 External sharing

| Scope | Setting |
|---|---|
| Tenant-wide | **New and existing guests** |
| Finance site | **Existing guests** only, and no guests are added to it |

**Path:** SharePoint admin center → Policies → Sharing (tenant), then Sites → Active sites → Finance → Policies → External sharing.
A site setting can only be equal to or stricter than the tenant setting. Additional rules: default link type **Specific people**, link expiry 30 days for guests.

### 4.4 OneDrive
**Path:** SharePoint admin center → Settings → OneDrive (or OneDrive admin center).
- **Storage limit:** 1 TB (1024 GB) per user.
- **Retention for deleted users:** 90 days. During this window, the manager can access the leaver's files.

---

## Page 5: Teams, labels, lifecycle and operations

### 5.1 Department teams
Create four teams (Design, Project Management, Finance, Business Development) from the existing Microsoft 365 groups. Only members of **NW-Operations** can create new teams. Finance is set to **Private**.

### 5.2 Sensitivity labels
**Path:** Microsoft Purview portal → Information protection → Labels. Scope: **Groups and sites**. Then publish through a label policy and enable labels for containers (Entra directory setting `EnableMIPLabels = true`, via Graph Explorer).

| Label | Privacy | External user access | External sharing | Unmanaged devices |
|---|---|---|---|---|
| Public | Public | Allowed | Allowed | Full access |
| Internal | Private | Allowed (named guests) | Existing guests | Limited web-only access |
| Confidential | Private | **Blocked** | **Blocked** | Block access |

Apply **Confidential** to Finance and to restricted Design IP sites.

### 5.3 Shared channel with a partner tenant
1. Entra admin center → External Identities → Cross-tenant access settings → add the partner's tenant ID.
2. **B2B direct connect:** configure **inbound** and **outbound** to allow the relevant users or groups and the Teams app. The partner configures the mirror setting.
3. In the Design team, add a **Shared** channel, then invite the partner organisation's users by email.
4. Test both ways: post from each side and confirm file access.

### 5.4 Group expiration
**Path:** Entra admin center → Groups → Expiration.
The tenant supports **one** expiration policy. Configured: lifetime **180 days**, applied to selected groups (all project and department groups **except Finance**), notification to group owners and a fallback owner. Finance is excluded and protected by an annual access review instead. This is a deliberate trade-off, because a tenant cannot hold a separate 365-day policy for one group.

### 5.5 Day-to-day operations

| Cadence | Task |
|---|---|
| Daily | Review the Defender incident queue and PIM activation alerts |
| Weekly | Check the Sign-in logs for Conditional Access failures; review mail flow rule hits |
| Monthly | Review guest users and PIM audit history |
| Quarterly | Test break-glass accounts; review DMARC reports and move toward `p=reject` |
| Annually | Access reviews for Finance and Operations; review blocked words and sensitivity labels |

**Joiner:** create the user, set the Department attribute, add the user to the department group, assign the licence.
**Leaver:** block sign-in, revoke sessions, convert the mailbox to shared if needed, remove licence last. OneDrive is retained for 90 days.

---

## 6. Verification checklist

| # | Test | Pass condition | Done |
|---|---|---|---|
| 1 | Invite a guest to the Finance site | Fails with the expected sharing error | ☐ |
| 2 | Standard user tries to create a Team | Option unavailable or blocked | ☐ |
| 3 | Send an external email containing a WeTransfer link | Appears in the reviewer mailbox | ☐ |
| 4 | Post in the shared channel from both tenants | Messages and files visible on both sides | ☐ |
| 5 | Send to mail-tester.com | SPF, DKIM and DMARC pass | ☐ |
| 6 | Activate Global Admin in PIM | MFA and justification prompted; expires in 4 hours | ☐ |

## 7. Known limitations
- PIM needs Entra ID P2, which is an add-on above Business Premium.
- Only one group expiration policy can exist per tenant.
- Allowing a single group to create Teams needs a Graph or PowerShell setting; the portal toggle is all-or-nothing.
- CA03 depends on Intune compliance being deployed first.
