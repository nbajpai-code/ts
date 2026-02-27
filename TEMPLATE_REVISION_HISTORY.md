# Document Revision History Template

> Copy this table to **Page 2** of every technical document (after the cover page, before the Table of Contents).

---

## Standard Revision History Table

| Version | Date | Author | Role | Description of Changes | Status |
|---|---|---|---|---|---|
| 0.1 | [YYYY-MM-DD] | [Name] | [Role] | Initial draft created — sections [X–Y] complete | DRAFT |
| 0.2 | [YYYY-MM-DD] | [Name] | [Role] | [Specific changes: e.g., "Added Sections 5–7; incorporated architecture diagram"] | DRAFT |
| 0.3 | [YYYY-MM-DD] | [Name] | [Role] | [e.g., "Incorporated review feedback from [Reviewer Name] — revised NFR thresholds in Section 5"] | REVIEW |
| 0.9 | [YYYY-MM-DD] | [Name] | [Role] | Final review draft submitted for approval | UNDER REVIEW |
| 1.0 | [YYYY-MM-DD] | [Name] | [Role] | Approved version — published | APPROVED |
| 1.1 | [YYYY-MM-DD] | [Name] | [Role] | [e.g., "Minor update: corrected RTO in Section 6.2 from 4h to 2h per ops review"] | APPROVED |
| 2.0 | [YYYY-MM-DD] | [Name] | [Role] | [Major revision: restructured Sections 3–6 to align with updated architecture] | APPROVED |

---

## Version Status Lifecycle

```
0.1 → 0.2 → … → 0.9 →  1.0  → 1.1 → 1.x … →  2.0
 DRAFT    DRAFT    DRAFT  REVIEW  APPR  APPR       APPR
                          ↑                         ↑
                   Submit for review          Major revision
                   (lock content)           supersedes 1.x
```

---

## Version Numbering Guide

| Version Format | When to Use | Example |
|---|---|---|
| `0.x` | Working drafts — not yet submitted for review | `0.1`, `0.5`, `0.9` |
| `1.0` | First formally approved, published version | `1.0` |
| `1.x` | Approved minor updates (new sections, clarifications) | `1.1`, `1.2`, `1.9` |
| `2.0` | Major restructure, new scope, supersedes prior major version | `2.0` |
| `x.x.x` (optional patch) | Typo-only fixes, no content change | `1.1.1` |

---

## Change Description Quality Guide

Write change descriptions that tell **what specifically changed**, not just **that something changed**.

| ❌ Avoid (Too Vague) | ✅ Use Instead (Specific) |
|---|---|
| "Updated document" | "Added Section 7 — DR failover procedures; revised Figure 3" |
| "Minor changes" | "Corrected RTO from 4h to 2h in Section 6.1 per SLA review" |
| "Fixed errors" | "Fixed broken cross-reference in Section 4.3; corrected Table 2 column headers" |
| "Added content" | "Added Appendix B — Kafka cluster configuration parameters" |
| "Reviewer feedback" | "Incorporated 12 of 15 comments from J. Smith review; Section 5 rewritten" |
| "Version 2" | "Major revision: restructured to align with IEEE 29148:2018; new data model in Section 6" |

---

## Status Definitions

| Status | Meaning | Who Can Edit |
|---|---|---|
| `DRAFT` | Work in progress; not ready for formal review | Author(s) |
| `UNDER REVIEW` | Submitted for reviewer & stakeholder feedback | Reviewers add comments; Authors do not edit |
| `APPROVED` | Formally signed off; locked | Changes require a new version increment |
| `SUPERSEDED` | Replaced by a newer major version | Read-only archival |
| `WITHDRAWN` | Cancelled; not to be used | No edits; clearly marked |

---

## Document Header Block Template

Place this block on the **cover page** of every document:

```
Document Title:    [Full Document Title]
Document ID:       [PROJ]-[TYPE]-[NNN]
Version:           v[X.Y]
Status:            DRAFT | UNDER REVIEW | APPROVED
Date:              [YYYY-MM-DD]
Author:            [Name], [Role], [Email]
Reviewer:          [Name], [Role]
Approver:          [Name], [Title]
Classification:    Internal Use Only | Confidential | Public
Project / System:  [Project or System Name]
```

---

## File Naming Convention

```
Format:
  [ProjectCode]_[DocType]_[ShortTitle]_v[MAJOR.MINOR]_[YYYYMMDD].docx

Examples:
  DXNET_DD_HA_Architecture_v1.0_20260227.docx
  PROJ_SRS_System_Requirements_v2.1_20260115.docx
  CLIENT_SLA_ManagedServices_v1.3_20260301.docx
  INFRA_RTM_Requirements_Traceability_v1.0_20260210.docx
  PROJ_DD_DataModel_v0.3_20260120.docx     ← Draft (0.x)

Key Rules:
  ✅ Always include version in filename
  ✅ Always include date in YYYYMMDD format (sorts correctly)
  ❌ Never use: "final", "FINAL", "final_v2", "approved_REAL"
  ❌ Never use spaces in filenames (use underscores)
```

---

## Word-Specific Tips for Revision History

### Quick Table Setup in Word

1. Create a table with columns: Version | Date | Author | Role | Description | Status
2. Format header row: **Bold**, dark blue fill, white text
3. Set column widths: Version(1") | Date(1.2") | Author(1.2") | Role(1.2") | Description(auto) | Status(1.1")
4. Apply `Table Grid` style — **not** manually-formatted borders
5. Turn off "AutoFit to Contents" — use fixed column widths

### Using Word Version History (OneDrive/SharePoint)

When documents are saved to OneDrive or SharePoint, Word automatically tracks every save:

```
To view: File → Info → Version History
To restore: Open version → Restore
To compare: Review → Compare → Compare Documents (select two versions)
```

> **Best practice:** Use both the in-document revision table (for human-readable changelog) AND OneDrive version history (for automatic full backup of every save).

### Track Changes Workflow

```
During Review Phase:
  1. Review → Track Changes → ON  (reviewers must do this)
  2. Review → New Comment        (for discussion items)
  3. Author accepts/rejects: Review → Accept/Reject All Changes
  4. Author clears all comments after decisions made
  5. Save as NEW version (increment version number in filename AND revision table)
  6. Change status from "UNDER REVIEW" to "APPROVED"
```

---

## Minimum Required Revision History (Compliance Checklist)

Use this checklist to ensure every technical document meets minimum documentation standards:

- [ ] Revision history table present on Page 2 (after cover, before TOC)
- [ ] Every version entry has a specific, non-vague description
- [ ] Version uses correct semantic numbering (0.x for drafts, 1.0+ for approved)
- [ ] Status column populated and accurate
- [ ] Author and Role columns populated (not just initials)
- [ ] Date in ISO 8601 format (YYYY-MM-DD)
- [ ] Document header block (version, status, date) matches revision table latest entry
- [ ] File saved with version number in filename
