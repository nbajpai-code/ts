# Microsoft Word Styles — Quick Reference for Technical Documents

> A practical guide to using Word Styles correctly for professional technical documentation.

---

## Why Use Styles? (Not Manual Formatting)

| ✅ With Styles | ❌ Without Styles (Manual Formatting) |
|---|---|
| Auto Table of Contents | TOC must be built manually |
| Navigation Pane outline view | No outline navigation |
| Change all headings in one click | Must reformat every heading individually |
| Consistent heading numbers (1.1, 1.2…) | Numbers break when sections move |
| Live cross-references | Page numbers go stale |
| Document Map / Outline view | Not available |
| Accessibility (screen readers) | Poor accessibility |

**Rule:** If you are clicking Bold + changing font size on a heading, you are doing it wrong. Apply a **Style**.

---

## Core Styles for Technical Documents

### Heading Styles

| Style | Level | Default Format | Use For |
|---|---|---|---|
| `Heading 1` | Level 1 | 16pt Blue Bold | Major sections: 1, 2, 3 |
| `Heading 2` | Level 2 | 14pt Blue Bold | Sub-sections: 1.1, 1.2 |
| `Heading 3` | Level 3 | 12pt Blue Bold Italic | Subsub-sections: 1.1.1 |
| `Heading 4` | Level 4 | 11pt Italic | Deep nesting (use sparingly) |

### Body Styles

| Style | Use For |
|---|---|
| `Normal` | Standard body text |
| `Body Text` | First paragraph after a heading |
| `List Paragraph` | All bulleted and numbered lists |
| `Caption` | Figure captions and table titles |
| `Table Grid` / `Table Normal` | All tables (apply via Table Design) |
| `Intense Quote` | Important callouts / notes / warnings |
| `Footnote Text` | Footnotes (auto-applied) |
| `TOC 1` / `TOC 2` / `TOC 3` | Auto-applied by Word to TOC entries |

---

## Keyboard Shortcuts

| Action | Shortcut (Windows) | Shortcut (Mac) |
|---|---|---|
| Apply Heading 1 | `Ctrl + Alt + 1` | `Cmd + Opt + 1` |
| Apply Heading 2 | `Ctrl + Alt + 2` | `Cmd + Opt + 2` |
| Apply Heading 3 | `Ctrl + Alt + 3` | `Cmd + Opt + 3` |
| Apply Normal style | `Ctrl + Shift + N` | `Cmd + Shift + N` |
| Open Styles Pane | `Ctrl + Alt + Shift + S` | `Cmd + Opt + Shift + S` |
| Clear formatting | `Ctrl + Space` (char) / `Ctrl + Q` (para) | `Cmd + Space` / `Cmd + Q` |
| Update field (TOC, cross-ref) | `F9` | `F9` |
| Update all fields | `Ctrl + A` then `F9` | `Cmd + A` then `F9` |
| Toggle Track Changes | `Ctrl + Shift + E` | `Cmd + Shift + E` |

---

## Setting Up Multi-Level Numbered Headings

**Goal:** Automatic 1 / 1.1 / 1.1.1 numbering linked to Heading styles.

### Step-by-Step

```
1. Apply Heading 1 style to your first section title

2. Home tab → Paragraph group → Multilevel List button (¶ icon)
   Select the list format that shows "1 Heading 1 / 1.1 Heading 2" in the preview
   (This links numbering to Word's built-in heading styles)

3. Check result: Section titles should now show:
   1.     [Heading 1 text]
   1.1    [Heading 2 text]
   1.1.1  [Heading 3 text]

4. If numbering breaks:
   - Click inside the broken heading
   - Home → Multilevel List → reselect the same list format
   - Press F9 to update

5. To restart numbering at a specific point:
   Right-click the heading → Numbering → Set Numbering Value
```

### Troubleshooting Numbered Headings

| Problem | Cause | Fix |
|---|---|---|
| Numbering skips a number | Paragraph styled as `Normal` between headings | Remove blank paragraphs or apply `Body Text` style |
| Numbering restarts unexpectedly | Mixed list styles applied | Right-click → Numbering → Continue Numbering |
| Level mismatch | Wrong heading level applied | Check Styles Pane — reapply correct heading level |
| Numbers disappeared | Style modified and broke list link | Relink: Home → Multilevel List → reselect format |

---

## Automatic Table of Contents

### Insert a TOC

```
1. Place cursor where TOC should appear (typically page 3, after Revision History)
2. References tab → Table of Contents → Automatic Table 1 (or 2)
3. Word generates TOC based on Heading 1/2/3 styles

Recommended TOC settings:
  Levels: 3 (H1, H2, H3)
  Tab leader: ........(dots)
  Page numbers: right-aligned
  Style: References → TOC → Custom TOC → Formats: Classic or Formal
```

### Update the TOC

```
Click anywhere inside the TOC
→ F9 (or right-click → Update Field)
→ Choose: "Update entire table" (always choose this, not just page numbers)
```

### Customizing TOC Depth

```
References → Table of Contents → Custom Table of Contents
→ Show levels: 2 (for a compact TOC) or 3 (standard) or 4 (deep documents)
```

---

## Modifying Built-In Styles

### Change a Style (Applies Instantly Document-Wide)

```
Method 1 (right-click):
  Home → Styles Gallery → Right-click Heading 1 → Modify
  → Change font, size, color, spacing
  → Check "Add to template" if you want it for future docs
  → OK → All Heading 1 text updates instantly

Method 2 (from formatted text):
  Format text manually → Right-click style in Styles Gallery
  → "Update [Style] to Match Selection"
```

### Recommended Custom Style Settings for Technical Documents

| Style | Font | Size | Color | Space Before | Space After | Bold? |
|---|---|---|---|---|---|---|
| Heading 1 | Aptos Display / Calibri | 16pt | Dark Blue (#1F3864) | 18pt | 6pt | ✅ |
| Heading 2 | Aptos / Calibri | 14pt | Medium Blue (#2E74B5) | 12pt | 4pt | ✅ |
| Heading 3 | Aptos / Calibri | 12pt | Dark Gray (#404040) | 8pt | 4pt | ✅ Italic |
| Normal | Aptos / Calibri | 11pt | Black | 0pt | 8pt | ❌ |
| Caption | Aptos / Calibri | 9pt | Dark Gray | 4pt | 8pt | ❌ Italic |

---

## Figures and Tables — Best Practices

### Auto-Numbered Captions

```
Insert → Caption
→ Label: "Figure" or "Table"
→ Position: Below (for figures), Above (for tables)
→ Numbering: Include chapter number ✅ (links to Heading 1 numbers)

Result: "Figure 3-1: Architecture Diagram"
       "Table 5-2: NFR Requirements Summary"
```

### Cross-References to Figures and Tables

```
Insert → Cross-Reference
→ Reference type: Figure (or Table)
→ Insert reference to: Entire caption (or label and number)
→ Click Insert

Result: "see Figure 3-1" — updates automatically if figures are renumbered
```

---

## Page Layout for Technical Documents

### Best Practice Settings

```
Layout → Margins: Normal (1" all sides) or Narrow (0.75" for dense content)
Layout → Page Size: Letter (8.5" × 11") for US, A4 for international

Headers per section:
  Insert → Header → Edit Header
  Left: [Company Logo or Name]
  Center: [Document Title]
  Right: [Document ID] | [Version]

Footers per section:
  Left: [Classification: INTERNAL / CONFIDENTIAL]
  Center: Page [X] of [Y]  → Insert → Page Number → Current Position
  Right: [Date]

Different first page header: ✅ (cover page has no header)
Different odd/even pages: Optional (for bound documents)
```

### Section Breaks for Different Headers/Footers

```
When you need different headers per section (e.g., cover page vs body):
Layout → Breaks → Next Page (Section Break)
Then: In the new section's header, click "Link to Previous" to UNLINK
→ Now format independently
```

---

## Document Properties (Metadata)

Set these for every document — they auto-populate in some headers/footers:

```
File → Info → Properties (right panel)
  Title: [Document Title]
  Subject: [Project Name]
  Author: [Your Name]
  Keywords: [relevant terms]
  Category: [TDD / SRS / SLA / RTM]
  Status: [Draft / Approved]
  Company: [Organization Name]
```

---

## Templates (.dotx) — Creating Reusable Corporate Templates

### Save a Document as a Word Template

```
File → Save As → Browse
Format: Word Template (.dotx)
Location: %AppData%\Microsoft\Templates\  (personal)
         or shared network drive          (team)
```

### Apply a Template to an Existing Document

```
Developer tab → Document Template → Attach
→ Browse to .dotx file
→ Check "Automatically update document styles"
→ OK
```

### Must-Include in Every Corporate Template

- [ ] Cover page layout (no header/footer)
- [ ] Revision history table (page 2)
- [ ] TOC placeholder (page 3)
- [ ] All Heading styles (1–4) pre-configured
- [ ] Normal, Body Text, Caption, List Paragraph styles defined
- [ ] Header/footer with Company name, Doc ID, Page X of Y
- [ ] Classified document watermark style (optional)
- [ ] Table styles (Table Grid, accent colors)
- [ ] Theme colors aligned to corporate branding

---

## Common Mistakes — What Not To Do

| ❌ Common Mistake | ✅ Correct Approach |
|---|---|
| Bold + large font for headings | Apply `Heading 1` style |
| Tab characters to align text in tables | Use table cells |
| Pressing Enter multiple times to create space | Set `Space Before/After` in paragraph style |
| Hardcoding page numbers in cross-references | Use `Insert → Cross-Reference` |
| Using text boxes for body content | Use in-line content with `Intense Quote` style |
| Saving snapshots as "Document_FINAL_v2.docx" | Use version numbers in filename |
| Using VM snapshots for version control | Use OneDrive/SharePoint version history |
| Mixing manual and style-based formatting | Pick one — always prefer Styles |
| Using Table of Contents without Heading styles | Apply Heading styles first, then insert TOC |

---

## Resources

| Topic | Microsoft Learn URL |
|---|---|
| Introduction to Styles | [support.microsoft.com — Apply styles](https://support.microsoft.com/en-us/office/apply-styles-f8b96097-4d25-4fac-8200-6139c8093109) |
| Create and modify styles | [support.microsoft.com — Customize styles](https://support.microsoft.com/en-us/office/customize-or-create-new-styles-d38d6e47-f6fc-48eb-a607-1eb120dec563) |
| Multilevel numbered headings | [support.microsoft.com — Number headings](https://support.microsoft.com/en-us/office/number-your-headings-ce24e028-4cb4-4d4a-bf25-fb2c61fc6585) |
| Insert & update a TOC | [support.microsoft.com — Insert TOC](https://support.microsoft.com/en-us/office/insert-a-table-of-contents-882e9da0-a537-4db9-8746-99bf0de1aa04) |
| Insert captions | [support.microsoft.com — Captions](https://support.microsoft.com/en-us/office/add-format-or-delete-captions-in-word-82fa82a4-f0f3-438f-a422-34bb5cef9c81) |
| Track Changes | [support.microsoft.com — Track Changes](https://support.microsoft.com/en-us/office/track-changes-in-word-197ba630-0f5f-4a8e-9a77-3712475e806a) |
| Version History (OneDrive) | [support.microsoft.com — Version History](https://support.microsoft.com/en-us/office/view-the-version-history-of-an-item-or-file-in-a-sharepoint-list-or-library-53262060-5092-424d-a50b-c798b0ec32b1) |
| Create a Word template (.dotx) | [support.microsoft.com — Create Template](https://support.microsoft.com/en-us/office/save-a-word-document-as-a-template-cb17846d-ecec-49d4-82ea-a6f5e3e8b9ae) |
