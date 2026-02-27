# Service Level Agreement (SLA)
### [Service Name] — [Provider] & [Customer]

---

| Field | Value |
|---|---|
| **Document ID** | `[PROJ]-SLA-[NNN]` |
| **Version** | `v1.0` |
| **Status** | `APPROVED` |
| **Effective Date** | [YYYY-MM-DD] |
| **Review Date** | [YYYY-MM-DD] (Annual) |
| **Author** | [Name], [Role] |
| **Approver — Provider** | [Name], [Title] |
| **Approver — Customer** | [Name], [Title] |
| **Classification** | Confidential |

---

## Revision History

| Version | Date | Author | Description | Status |
|---|---|---|---|---|
| 0.1 | [YYYY-MM-DD] | [Name] | Initial draft | DRAFT |
| 1.0 | [YYYY-MM-DD] | [Name] | Approved version | APPROVED |
|  |  |  |  |  |

---

## Table of Contents

*[Auto-generated in Word: References → Table of Contents → Automatic Table]*

---

## 1. Agreement Overview

### 1.1 Purpose

This Service Level Agreement (SLA) formally defines the expected service levels, performance metrics, responsibilities, and remedies applicable to **[Service Name]** provided by **[Provider Organization]** to **[Customer Organization]**.

This document establishes a shared understanding of service expectations and forms the basis for measuring, reporting, and continuously improving service delivery.

### 1.2 Agreement Duration

| Parameter | Value |
|---|---|
| **Effective Date** | [YYYY-MM-DD] |
| **Initial Term** | [12 / 24 / 36] months |
| **Renewal** | Auto-renews annually unless 60 days written notice of termination provided |
| **Review Frequency** | Quarterly operational review; annual SLA renegotiation |

### 1.3 Definitions

| Term | Definition |
|---|---|
| **Service** | The systems, platforms, and support covered by this SLA |
| **Incident** | An unplanned interruption or reduction in quality of a service |
| **Downtime** | Period where the service is unavailable to end users |
| **Scheduled Maintenance** | Planned outage window, communicated ≥ 5 business days in advance |
| **Business Hours** | [Monday–Friday, 08:00–18:00 local time, excluding public holidays] |
| **24×7** | All hours including weekends and public holidays |
| **RTO** | Recovery Time Objective — maximum time to restore service |
| **RPO** | Recovery Point Objective — maximum data loss window |
| **MTTR** | Mean Time to Repair — average resolution time per incident |
| **MTBF** | Mean Time Between Failures — average time between outages |
| **Service Credit** | Compensation applied as a credit (not cash) against future invoices |

---

## 2. Goals & Objectives

This SLA aims to:

1. Define clear, measurable service performance targets for **[Service Name]**
2. Establish unambiguous responsibilities for both the Provider and the Customer
3. Provide a transparent incident escalation framework
4. Define remedies for service level breaches
5. Enable data-driven continuous improvement through regular reporting and reviews

---

## 3. Stakeholders

### 3.1 Provider

| Role | Name | Contact | Responsibility |
|---|---|---|---|
| Service Owner | [Name] | [Email / Phone] | Overall service ownership and SLA accountability |
| Technical Lead | [Name] | [Email] | Technical operations and incident resolution |
| Account Manager | [Name] | [Email / Phone] | Commercial relationship and escalations |
| NOC / Help Desk | [Team] | [Email / Phone / Ticket URL] | Tier 1 incident intake and triage |

### 3.2 Customer

| Role | Name | Contact | Responsibility |
|---|---|---|---|
| Service Owner | [Name] | [Email / Phone] | Customer-side SLA ownership and escalations |
| Technical Contact | [Name] | [Email] | Technical liaison for incidents and changes |
| Business Sponsor | [Name] | [Email] | Business-level escalations |

---

## 4. Service Scope

### 4.1 Services Covered

| Service | Description | Coverage |
|---|---|---|
| [Application Portal] | Web-based management interface | 24×7 |
| [API Gateway] | REST API access for integrations | 24×7 |
| [Data Processing Pipeline] | Near-real-time data ingestion and processing | 24×7 |
| [Reporting & Analytics] | Historical reporting and dashboards | 24×7 |
| [Technical Support] | Incident response and problem management | Per Section 6 |

### 4.2 Services Excluded

The following are explicitly **not** covered by this SLA:

- Third-party services or APIs not under Provider control (e.g., public cloud provider outages)
- Customer's own network infrastructure, end-user devices, or ISP connectivity
- Issues caused by Customer's configuration changes made without Provider approval
- Services in development, beta, or trial status
- Scheduled maintenance windows (communicated per Section 7.3)
- Force majeure events (see Section 10.2)

---

## 5. Service Assumptions

1. Customer will maintain network connectivity meeting the specifications in Appendix C
2. Customer will notify Provider of any planned changes to their environment that may impact service
3. Customer's technical contact will be reachable within [2 business hours] for critical incidents
4. Provider's access to required systems will not be restricted during active incident response
5. All maintenance windows will be approved per the change management process in Section 7.3

---

## 6. Service Levels & Performance Metrics

### 6.1 Availability (Uptime)

| Service Component | SLA Target | Measurement Period | Exclusions |
|---|---|---|---|
| [Application Portal] | **99.99%** | Calendar month | Scheduled maintenance |
| [API Gateway] | **99.99%** | Calendar month | Scheduled maintenance |
| [Data Pipeline] | **99.95%** | Calendar month | Scheduled maintenance |
| [Reporting] | **99.9%** | Calendar month | Scheduled maintenance |

**Uptime Downtime Allowance Reference:**

| SLA | Monthly Allowance |
|---|---|
| 99.9% | 43.8 minutes |
| 99.95% | 21.9 minutes |
| 99.99% | 4.38 minutes |

**Availability Formula:**
```
Uptime % = ((Total Minutes in Month − Unplanned Downtime Minutes) / Total Minutes in Month) × 100
```

### 6.2 Performance Targets

| Metric | Target | Measurement Method | Measurement Frequency |
|---|---|---|---|
| API P95 Response Time | < [500ms] | Synthetic monitoring | Continuous / reported monthly |
| Portal Page Load | < [3 seconds] | Synthetic browser test | Continuous / reported monthly |
| Data Ingestion Latency | < [60 seconds] end-to-end | Pipeline monitoring | Continuous / reported weekly |
| Report Generation | < [30 seconds] | Automated test | Monthly |

### 6.3 Incident Response Times

| Severity | Definition | Initial Response | Status Update | Target Resolution |
|---|---|---|---|---|
| **P1 — Critical** | Complete service outage; all users affected | **15 minutes** | Every 30 minutes | **2 hours** |
| **P2 — High** | Major feature unavailable; significant user impact | **30 minutes** | Every 60 minutes | **4 hours** |
| **P3 — Medium** | Partial degradation; workaround available | **2 hours** | Every 4 hours | **8 business hours** |
| **P4 — Low** | Cosmetic / minor issue; no business impact | **8 business hours** | Daily | **Next maintenance window** |

> **Response SLAs apply 24×7 for P1 and P2. P3 and P4 apply during Business Hours only.**

### 6.4 Change Management SLAs

| Change Type | Lead Time Required | Approval Required |
|---|---|---|
| Emergency Change (P1 fix) | Immediate; post-facto approval within 24 hours | Technical Lead |
| Standard Change | [5 business days] notice | Service Owner both sides |
| Major Change | [10 business days] notice | Business Sponsor approval |
| Scheduled Maintenance | [5 business days] advance notification to Customer | Service Owner confirmation |

### 6.5 Recovery Objectives

| Parameter | Target | Scope |
|---|---|---|
| **RTO** (Recovery Time Objective) | < [15 minutes] for P1 events | All Tier 1 services |
| **RPO** (Recovery Point Objective) | < [1 hour] data loss | Database and configuration data |

---

## 7. Responsibilities

### 7.1 Provider Responsibilities

- [ ] Maintain service availability per Section 6.1 targets
- [ ] Provide 24×7 monitoring of all Tier 1 service components
- [ ] Acknowledge and respond to incidents per severity guidelines in Section 6.3
- [ ] Proactively notify Customer of known issues impacting service before Customer escalates
- [ ] Schedule and communicate all maintenance windows per Section 7.3
- [ ] Deliver monthly service performance reports by the 10th of the following month
- [ ] Maintain documented runbooks for all P1/P2 incident scenarios
- [ ] Perform DR testing at least annually and share results

### 7.2 Customer Responsibilities

- [ ] Maintain network infrastructure meeting Appendix C specifications
- [ ] Ensure Customer technical contacts are reachable during incident response
- [ ] Report incidents via the agreed channel (portal / email / phone) — not through informal channels
- [ ] Notify Provider of any planned changes to Customer environment ≥ [5 business days] in advance
- [ ] Attend monthly and quarterly review meetings
- [ ] Provide timely sign-off on change requests to avoid SLA exclusion
- [ ] Maintain up-to-date contact information in the ticketing system

---

## 8. Incident & Escalation Management

### 8.1 Incident Reporting

**Report incidents via:**
- **Portal:** [https://support.provider.com]
- **Email:** [support@provider.com]
- **Phone (P1/P2 only):** [+1-800-XXX-XXXX]

**Information to provide when raising a ticket:**
1. Service affected
2. Description of the issue and impact
3. Approximate time of first occurrence
4. Number of users impacted
5. Any recent changes (system or network)

### 8.2 Escalation Matrix

| Level | Contact | Trigger | Response Time |
|---|---|---|---|
| **L1 — NOC/Service Desk** | [support@provider.com] | All incidents | 15–30 min (per severity) |
| **L2 — Technical Lead** | [techle@provider.com] | P1/P2 not resolved within 1 hour | Immediate escalation |
| **L3 — Service Owner** | [serviceowner@provider.com] | P1 not resolved within 2 hours | Executive bridge call |
| **L4 — Executive** | [exec@provider.com] | Major P1 > 4 hours / contractual breach | Within 30 minutes of L4 trigger |

### 8.3 Incident Notification Requirements

| Severity | Initial Notification | Ongoing Updates | Resolution Notification |
|---|---|---|---|
| P1 | Within 15 minutes | Every 30 minutes | Immediately on resolution |
| P2 | Within 30 minutes | Every 60 minutes | Immediately on resolution |
| P3 | Within 2 hours | Every 4 hours | By end of business day |
| P4 | Within 8 business hours | On significant change | On resolution |

### 8.4 Root Cause Analysis (RCA)

| Severity | RCA Requirement | Delivery Timeline |
|---|---|---|
| P1 | Full written RCA required | Within [5 business days] of resolution |
| P2 | Summary RCA required | Within [5 business days] of resolution |
| P3 | Contributing factor summary | Within [10 business days] if pattern detected |
| P4 | Not required | — |

---

## 9. Reporting & Review

### 9.1 Service Performance Reports

| Report | Frequency | Content | Delivered By |
|---|---|---|---|
| **Monthly Service Report** | Monthly (by 10th of following month) | Uptime, incident summary, SLA scorecard, trend analysis | Provider → Customer |
| **Incident Post-Mortem** | Per P1/P2 incident | RCA, timeline, root cause, remediation steps | Provider → Customer |
| **Quarterly Business Review (QBR)** | Quarterly | 3-month trend, roadmap, satisfaction survey, SLA health | Joint meeting |
| **Annual SLA Review** | Annually | Year-in-review, SLA renegotiation | Joint meeting |

### 9.2 Monthly SLA Scorecard

| Metric | Target | Actual | Status |
|---|---|---|---|
| Portal Availability | 99.99% | [X.XX%] | 🟢/🟡/🔴 |
| API Availability | 99.99% | [X.XX%] | 🟢/🟡/🔴 |
| P1 Response Time | 15 min | [avg] | 🟢/🟡/🔴 |
| P1 Resolution Time | 2 hours | [avg] | 🟢/🟡/🔴 |
| P2 Response Time | 30 min | [avg] | 🟢/🟡/🔴 |
| Total P1 Incidents | — | [count] | — |
| Total P2 Incidents | — | [count] | — |
| Service Credits Issued | — | $[amount] | — |

---

## 10. Breach & Remedies

### 10.1 Service Credits

When service levels are missed, Customer is eligible for service credits applied against the next invoice:

| Monthly Uptime Achieved | Service Credit |
|---|---|
| 99.95% – 99.99% (below SLA) | 5% of monthly fee |
| 99.9% – 99.95% | 10% of monthly fee |
| 99.5% – 99.9% | 20% of monthly fee |
| < 99.5% | 30% of monthly fee |

**Service Credit Conditions:**
- Credits must be requested within [30 days] of the breach
- Credits apply to the specific service component that failed, not the total contract
- Maximum credit per month: [30%] of monthly service fee
- Credits are the sole remedy for service level failures; no cash reimbursement

### 10.2 Exclusions (Not Counted Against SLA)

The following events do not count toward downtime for SLA measurement:

- Scheduled maintenance windows (communicated ≥ 5 business days in advance)
- Customer-caused outages (actions by Customer that break the service)
- Force majeure events (natural disasters, war, widespread internet outages, pandemic)
- Third-party service failures outside Provider's control
- Outages occurring during a breach of Customer's responsibilities (Section 7.2)
- Outages where Customer blocks Provider from performing remediation

---

## 11. Agreement Duration & Termination

| Scenario | Notice Period | Effect |
|---|---|---|
| Normal expiry | 60 days written notice | Agreement ends at term expiry |
| Customer termination for cause (Provider breach) | 30 days written notice after SLA breach not remedied | Immediate termination; credit for unused service |
| Provider right to terminate | 90 days written notice | Provider obligations continue through notice period |
| Emergency termination (criminal activity, non-payment) | Immediate | Per contractual terms |

---

## 12. Signatures & Approvals

By signing below, both parties agree to the terms of this Service Level Agreement.

**Provider:**

| Name | Title | Signature | Date |
|---|---|---|---|
| [Name] | [Title] | ___________________ | [YYYY-MM-DD] |

**Customer:**

| Name | Title | Signature | Date |
|---|---|---|---|
| [Name] | [Title] | ___________________ | [YYYY-MM-DD] |

---

## Appendix A: Severity Classification Quick Reference

| Severity | Example Scenarios |
|---|---|
| **P1 — Critical** | Complete portal outage; API returning 5xx for all requests; data pipeline fully stopped; authentication system down |
| **P2 — High** | Reporting module unavailable; >50% API failure rate; major data processing delay >4 hours |
| **P3 — Medium** | Slow performance; non-critical feature intermittently failing; <10% API errors; single user/group affected |
| **P4 — Low** | UI cosmetic defect; minor documentation error; feature request; non-impacting informational alert |

## Appendix B: Scheduled Maintenance Windows

| Window | Day | Time (Local) | Frequency |
|---|---|---|---|
| Standard Maintenance | Sunday | 02:00 – 06:00 | Monthly |
| Emergency Patch Window | Any | Coordinated with Customer | As needed |
| Annual Major Upgrade | [Agreed month] | [Agreed window] | Annually |

## Appendix C: Customer Network Requirements

| Requirement | Specification |
|---|---|
| Minimum bandwidth (per user) | [2 Mbps] |
| Firewall — outbound HTTPS | Permitted to [provider IP ranges] |
| DNS Resolution | Access to [provider domains] |
| Latency (user to service) | < [150ms] round-trip recommended |
