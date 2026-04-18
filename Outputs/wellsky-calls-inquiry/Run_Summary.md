# Run Summary — WellSky Calls & Inquiry Management Wireframes

## Overview

| Field | Value |
|---|---|
| **Product** | WellSky Human Services Application |
| **Domain** | Healthcare |
| **Flow** | Calls & Inquiry Management |
| **Platform** | Web (1440px desktop-first) |
| **Primary User** | System Administrator |
| **Screens Designed** | 5 base screens + 7 DP variation frames = 12 total frames |
| **Run Date** | Apr 18, 2026 |
| **Figma File** | https://www.figma.com/design/7AfH1i6bObhSbemp7X26DU |
| **Refero MCP** | Not connected — patterns sourced from general enterprise SaaS knowledge |
| **DP Variations** | Yes (user opted in) |
| **Sample Data** | Yes |
| **Navigation Context** | Yes |

---

## Figma File

**URL:** https://www.figma.com/design/7AfH1i6bObhSbemp7X26DU

---

## Screens Produced

### Base Screens

| Frame | Name | Node ID | Description |
|---|---|---|---|
| 1. | Calls & Inquiries List | 7:2 | Full-width data table with filter bar, attention indicators (filled dot), pagination. 10 sample rows with realistic inquiry data across 5 inquiry types and 5 status values. |
| 2. | Call / Inquiry Record | 10:2 | Two-zone layout (70/30). Pinned record header + quick-jump tabs. Caller info cards, call metadata, summary/notes, topics section with badge, activity log timeline. |
| 5. | Topic Search & Results (Modal Step 1) | 14:2 | Fullscreen modal with scrim backdrop. 2-step stepper. Large search input. Category filter chips. Recently used topics row. Results table with 5 rows, "Billing" filter active, "Refund Request" showing Already Added state. |
| 4. | Topic Added Confirmation (Modal Step 2) | 17:2 | Modal Step 2 with checkmark on Step 1. Topic summary card with description + metadata. Optional notes field (500 char). Confirmation checklist. "Confirm — Add to Inquiry" CTA. Success toast with 9s Undo action shown below. |
| Er.1 | Topic Addition Error | 18:2 | Same modal as Step 2 but with persistent error banner at top. Left-border accent. Error title, message, Retry (primary) + Select Different (secondary) inline actions. Error code strip. "If error persists" recovery note. |

### DP Variation Frames

| Frame | Name | Node ID | DP Addressed |
|---|---|---|---|
| 1-VarA | Calls List — Var A (Quick Locate) | 8:2 | DP1: Pinned "Currently Active & Needs Attention" section surfaces 3 highest-priority calls above the standard table. Each pinned row shows a truncated note for immediate context. |
| 1-VarB | Calls List — Var B (Distinguish at a Glance) | 9:2 | DP2: Expandable row preview — hover any row to expand a 2-line call note preview inline. Hovered/expanded row shown for Robert Chen with full note visible. |
| 2-VarA | Call Record — Var A (Quick Nav to Topics) | 12:2 | DP1: Persistent dark quick-jump bar pinned below the quick-jump tabs. Labeled jump buttons (Summary, Topics (2), Follow-up, Attachments, History). Topics chip highlighted white. Always visible during scroll. |
| 2-VarB | Call Record — Var B (Topics Prominence) | 13:2 | DP2: Topics section elevated to the top of the record (above Caller Information). Dark header bar with prominent "+ Add Topic" button. Topics section is the first content a user sees. |
| 5-VarA | Topic Search — Var A (Fuzzy/Synonym) | 15:2 | DP1: Typing "medication refil" returns corrected results with banner: "Showing results for 'Medication Refill' — matched spelling corrected." Synonym note shown below results. |
| 5-VarB | Topic Search — Var B (No Results / Partial Match) | 16:2 | DP3: Searching "resp prob" yields no exact match. Shows "Did you mean?" banner + 4 fuzzy-matched suggestions with Select buttons. Browse by category row below. Supervisor escalation note. |

---

## Inputs Used

| Input | Value |
|---|---|
| Product Name | WellSky Human Services Application |
| Domain | Healthcare |
| Platform | Web |
| Primary User | System Administrator |
| Visual Style | Data-dense enterprise SaaS (Salesforce/Zendesk family) |
| Persona Detail | Prefers fullscreen modal for topic search with 2-step stepper |
| Ecosystem Map | Not provided (defaults used) |
| Target Tool | Tool-agnostic |
| Refero MCP | Not connected |
| DP Variations | Yes |
| Sample Data | Yes |
| Navigation Context | Yes |

---

## Sample Data Used (Consistent Across All Screens)

- **Inquiry ID Format:** INQ-2025-XXXXX
- **Featured Record:** INQ-2025-00342 · Jane Martinez · Apr 17, 2025 10:23 AM · Billing · Open · Casey Thompson
- **Agents:** Casey Thompson, Maria Santos, Tom Bradley
- **Inquiry Types:** Billing, Clinical, Benefits, Referral, General
- **Topics on Record:** Billing Dispute (TOPIC-0234), Refund Request (TOPIC-0156)
- **Total Records in List:** 75 (showing 10 per page)

---

## Local Artifacts

| File | Path |
|---|---|
| Adapted Design System | `Outputs/wellsky-calls-inquiry/Wireframe_Web_Design.md` |
| This Run Summary | `Outputs/wellsky-calls-inquiry/Run_Summary.md` |

---

## Follow-up Options

1. **Re-do a specific screen** — share the screen name and what to change
2. **Add DP variations for Er.1** (currently base only — no DPs in the original workflow)
3. **Tweak visual style** — e.g., switch to a lighter/more airy enterprise style vs. current data-dense approach
4. **Adjust the adapted design file** and regenerate specific screens
5. **Add a Connection Guide diagram** in FigJam showing the full screen-to-screen flow
