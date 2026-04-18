# Wireframe Web Design System
# Adapted for: Calls & Inquiry Management — 5 screens
# Base: Web_Wireframes_Design.md + enterprise SaaS research patterns
# Product: WellSky Human Services Application

---

## 1. Overview

### Product Description
WellSky Human Services Application — healthcare call centre inquiry management platform. This design system file is adapted for the Calls & Inquiry Management flow: a 5-screen workflow covering the calls list, call record detail, topic search (fullscreen modal, 2-step stepper), topic confirmation, and topic addition error state.

### Design Fidelity
Wireframe (grayscale). All color values are grayscale. Token names are preserved — replace with WellSky brand tokens during high-fidelity phase.

### Platform
- **Web** (desktop-first, responsive)
- Primary viewport: **1440px**

---

## 2. Colors
*(Carried from base Web_Wireframes_Design.md — no changes)*

| Token              | Value   | Usage                                       |
|--------------------|---------|---------------------------------------------|
| color-primary-900  | #1C1B1F | Primary text, active icons, button fills     |
| color-primary-700  | #3A393D | Hover states for primary buttons             |
| color-primary-500  | #A09CAB | Secondary text, inactive icons, placeholders |
| color-primary-300  | #C8C5CE | Disabled text, muted borders                 |
| color-primary-50   | #EFF1F5 | Input fills, secondary button fills, borders |

| Token              | Value   | Usage                           |
|--------------------|---------|---------------------------------|
| color-neutral-0    | #FFFFFF | Page background, card background|
| color-neutral-50   | #EFF1F5 | Subtle backgrounds, input fills |
| color-neutral-100  | #E2E4E9 | Dividers, table borders         |
| color-neutral-200  | #D0D2D8 | Stronger dividers, disabled bg  |
| color-neutral-500  | #A09CAB | Placeholder text, inactive states|
| color-neutral-700  | #5A5960 | Secondary body text             |
| color-neutral-900  | #1C1B1F | Primary text, headings          |

---

## 3. Typography
*(Carried from base — no changes)*

Font: **Inter** · system-ui fallback

| Token    | Size | Weight Options                         |
|----------|------|----------------------------------------|
| text-xs  | 11px | regular-400, semibold-600              |
| text-sm  | 14px | regular-400, medium-500, semibold-600  |
| text-md  | 16px | regular-400, medium-500, semibold-600  |
| text-lg  | 20px | regular-400, semibold-600              |
| text-xl  | 24px | semibold-600                           |
| text-2xl | 30px | semibold-600                           |
| text-3xl | 36px | semibold-600                           |

Semantic roles: Page Title (H1) → text-3xl / Body → text-md regular-400 / Table Header → text-sm semibold-600 / Label → text-sm medium-500 / Caption → text-xs regular-400.

---

## 4. Spacing
*(Carried from base — no changes)*

| Token    | Value | Token    | Value |
|----------|-------|----------|-------|
| space-1  | 4px   | space-8  | 32px  |
| space-2  | 8px   | space-10 | 40px  |
| space-3  | 12px  | space-12 | 48px  |
| space-4  | 16px  | space-16 | 64px  |
| space-6  | 24px  | space-20 | 80px  |

---

## 5. Border
*(Carried from base — no changes)*

| Token                | Value             | Usage                        |
|----------------------|-------------------|------------------------------|
| border-color-default | color-neutral-100 | Card outlines, table borders |
| border-color-strong  | color-neutral-200 | Emphasized boundaries        |
| border-color-input   | color-neutral-50  | Input outlines               |
| border-color-divider | color-neutral-100 | Divider lines                |

---

## 6. Border Radius
*(Carried from base — no changes)*

| Token       | Value  | Token         | Value  |
|-------------|--------|---------------|--------|
| radius-none | 0px    | radius-xl     | 16px   |
| radius-sm   | 4px    | radius-full   | 9999px |
| radius-md   | 8px    | radius-button | 8px    |
| radius-lg   | 12px   | radius-card   | 12px   |

---

## 7. Shadows / Elevation
*(Carried from base — no changes)*

| Token      | Value                          | Usage                    |
|------------|--------------------------------|--------------------------|
| shadow-xs  | 0 1px 2px rgba(0,0,0,0.05)     | Cards (resting)          |
| shadow-sm  | 0 2px 4px rgba(0,0,0,0.08)     | Cards (hover)            |
| shadow-md  | 0 4px 8px rgba(0,0,0,0.12)     | Dropdowns, popovers      |
| shadow-lg  | 0 8px 16px rgba(0,0,0,0.16)    | Drawers, side panels     |
| shadow-xl  | 0 16px 32px rgba(0,0,0,0.20)   | Modals, fullscreen overlays |

---

## 8. Layout System
*(Base carried — extended below for workflow-specific patterns)*

**Grid:** 12-column · 24px gutter · 32px margin · 1280px max content width  
**Primary viewport:** 1440px desktop  
**App shell:** Fixed top bar (56px) + Fixed left sidebar (240px expanded / 64px collapsed) + Scrollable content area

### 8-Extended: Workflow Layout Patterns

| Screen | Layout Pattern |
|--------|---------------|
| **1.0 Calls/Inquiries List** | Full-width data table. Filter bar pinned directly below page header (search left, filter dropdowns right, active chips below inline). Table fills content width. Pagination docked at table footer. Attention row indicators (leading dot) for unresolved/pending records. |
| **2.0 Call/Inquiry Record** | Two-zone layout: Main content area (left, ~70%) + Activity timeline sidebar (right, ~30%). Record header pinned at top with caller ID, name, status badge, and assigned agent. Quick-jump tab bar (Summary · Topics · Follow-up · Attachments · History) pinned directly below the header at all times. Tabs alert dot when Topics count = 0. |
| **5.0 Topic Search & Results (Modal Step 1)** | Fullscreen modal overlay (100vw × 100vh, backdrop scrim). 2-step horizontal stepper at top. Large search input centered below stepper. Category filter chips in single horizontal row below search. Recently Used topics section (3-5 chips) above results table. Results table fills remaining modal height with sticky header. |
| **4.0 Topic Added Confirmation (Modal Step 2)** | Fullscreen modal continues (same overlay). Stepper advances to Step 2. Selected topic summary card at top. Editable notes field below. "Add to Inquiry" confirm button primary, full-width at bottom. After confirmation: modal closes, returns to record, inline success toast bottom-right, Topics tab count increments. |
| **Er.1 Topic Addition Error** | Error banner inserted at top of modal content area (does not close modal). Banner: left-side 4px border, error icon, message, inline Retry and Select Different actions. Rest of modal content remains visible and accessible. |

---

## 9A. Workflow Component Inventory

### Components Required per Screen

| Screen | Components Needed | Pattern Source |
|--------|-------------------|----------------|
| 1.0 Calls List | Data table, filter bar, search input, status badges, attention row indicators, pagination, date range picker | Zendesk ticket list / Salesforce case list |
| 2.0 Call Record | Record header card, quick-jump tabs (with badge dot), info cards (2-col grid), activity timeline, notes text area, linked records list, status dropdown, CTA buttons | Intercom contact detail / Salesforce case detail |
| 5.0 Topic Search | Fullscreen modal, stepper (2-step), large search input, category chips, recently-used chip row, data table (results), result row with Select button, empty state, result count label | Linear Cmd+K / Zendesk topic search |
| 4.0 Topic Confirm | Fullscreen modal (step 2), topic summary card, notes text area, confirm CTA button, undo toast | Freshdesk inline confirmation |
| Er.1 Error | Error banner with inline actions (Retry, Select Different), persistent (not auto-dismissing) | Intercom contextual error banner |

### Component Specifications (Workflow-Specific)

**Attention Row Indicator (Calls List)**
- States: default (no indicator), attention (leading dot + subtle bg tint)
- Anatomy: 8px filled circle, color-neutral-900, 12px from left edge, vertically centered in row
- Trigger: Status = "Unresolved" or "Pending"
- Pattern: Inbox-style unread indicator (Intercom, Superhuman)

**Quick-Jump Tabs Bar (Call Record)**
- States: tab-default, tab-active (underline), tab-alert (badge dot on Topics when count = 0)
- Anatomy: Underline tab variant, pinned below record header, full-width
- Alert dot: 8px filled circle, top-right of Topics tab label, color-neutral-900
- Scroll behavior: tabs bar stays fixed during content scroll (position: sticky)
- Pattern: Pinned section navigation (Intercom detail page)

**Record Header Card (Call Record)**
- Anatomy: Inquiry ID (overline) + Caller Name (H2) + Status badge + Assigned Agent label + [Update Status] dropdown + [+ Add Topic] ghost button — all in single horizontal header bar
- Height: 72px, full content width, bottom border divider
- Pinned: sticky top (below app top bar)

**2-Step Stepper (Topic Modal)**
- Step 1 label: "Select Topic" · Step 2 label: "Review & Confirm"
- States per step: active (filled circle + bold label), complete (checkmark circle), pending (outlined circle + regular label)
- Connecting line: 2px, color-neutral-200 (pending) / color-neutral-900 (complete)
- Position: top of modal content, centered, 32px top padding

**Recently Used Chips Row (Topic Search)**
- Anatomy: "Recently used:" overline label + 3–5 chip buttons showing topic names
- Chips: Chip component (radius-full, color-neutral-50, text-sm)
- Click: instantly selects topic and advances to Step 2
- Position: below category filter row, above results table
- Hidden when search query is active (> 0 characters typed)

**Topic Result Row (Topic Search Table)**
- Columns: Topic Name · Category badge · Last Updated · Status · [Select] button
- Row height: 52px
- Already-added topics: "Added" tag replaces Select button, row bg color-neutral-50, text color-neutral-500
- Hover: bg color-neutral-50
- Select button: secondary sm button, right-aligned

**Topic Summary Card (Confirmation Step 2)**
- Anatomy: Topic name (H4) + Category badge + Description (body-sm, 2-line clamp) + metadata row (Last updated · Status)
- Border: 1px border-color-default, radius-card (12px), padding 16px
- Width: full modal content width

---

## 10A. Workflow Interaction Patterns

### Screen-Specific Interactions

**Keyword Search (Screen 1.0 — Calls List)**
- Trigger: user types in search input
- Behavior: debounced 300ms, filters table rows live
- Scope: searches across Inquiry ID, Caller Name, Inquiry Type, Notes
- Clear button: appears when input has value, clears and resets results

**Column Sorting (Screen 1.0 — Calls List)**
- Trigger: click on any column header
- Behavior: ascending on first click, descending on second, neutral on third
- Indicator: 16px sort arrow icon in header, color-neutral-900 when active

**Filter Application (Screen 1.0 — Calls List)**
- Trigger: change any filter dropdown (Date Range, Status, Inquiry Type, Agent)
- Behavior: instant filter, active filters show as removable chips below filter bar
- Clear all: ghost button, right-aligned, removes all active chips and resets filters

**Quick-Jump Navigation (Screen 2.0 — Call Record)**
- Trigger: click any tab in the pinned tab bar
- Behavior: smooth-scroll to that section within the content area OR switch content panel
- Active tab underline updates to reflect current section
- Topics tab: alert dot disappears once topic count > 0

**Topic Search Typeahead (Screen 5.0)**
- Trigger: user types 2+ characters in search input
- Behavior: real-time filtering of results table, debounced 200ms
- Recently Used row: hidden when input has value, restored when input cleared
- Result count label updates: "Showing N results for '[query]'"
- No results state: shows empty state with "Try a broader term or browse by category" + category chips remain active

**Category Chip Filter (Screen 5.0)**
- Trigger: click a category chip
- Behavior: filters results table to matching category, chip enters active state (color-neutral-900 bg, color-neutral-0 text)
- Combines with search: applies on top of any active search query
- "All" chip: clears category filter

**Topic Selection → Step 2 Advance (Screen 5.0 → 4.0)**
- Trigger: click [Select] button on a result row, OR click a Recently Used chip
- Behavior: stepper advances to Step 2, topic summary card populates, notes field empty and focused
- Animation: stepper connecting line fills from Step 1 to Step 2 (200ms)

**Topic Confirmation (Screen 4.0)**
- Trigger: click "Add to Inquiry" button
- Loading state: button shows spinner, disabled
- Success: modal closes, record page Topics tab count increments, success toast appears (bottom-right, 4s auto-dismiss with Undo action)
- Undo: clicking Undo in toast reverses the addition, Topics tab count decrements

**Error Recovery (Er.1)**
- Trigger: topic addition API fails
- Behavior: modal stays open, error banner inserts at top of modal content
- Retry: re-attempts the same add action; shows spinner in Retry button during attempt
- Select Different: returns to Step 1 (search), stepper resets
- Banner: persistent (not auto-dismissing), dismissible with × icon

---

## 11A. Workflow Navigation Patterns

### Persistent Navigation
- Pattern: Fixed left sidebar (240px expanded) + fixed top bar (56px)
- Sidebar active section for this flow: **Calls / Inquiries** (or equivalent primary nav item)
- Top bar: WellSky logo left · Global search center · Notification bell + User avatar right

### Breadcrumb Pattern
- Format: `Calls & Inquiries / INQ-2025-00342`
- Shown on Call/Inquiry Record (Screen 2.0) and any child screens
- Back arrow (←) on left of breadcrumb returns to Calls List (Screen 1.0)
- Not shown on Calls List (top-level page) or inside modal overlay

### Record-Level Navigation
- Quick-jump tab bar: `Summary | Topics (N) | Follow-up | Attachments | History`
- Tabs pinned below record header, visible at all scroll positions
- Topics count badge: integer in parentheses, updates live after add/remove
- Alert dot on Topics tab when count = 0

### Modal Navigation
- Fullscreen modal opens over Screen 2.0 (Call/Inquiry Record)
- Modal header: close button (×) top-right — returns to record without adding
- Stepper in modal: Step 1 → Step 2 only (no back-step from Step 2; use "← Back to Search" text link instead)
- Escape key: closes modal, returns to record

### Screen Transition Map
| From | Action | To |
|------|--------|----|
| 1.0 Calls List | Click row | 2.0 Call Record |
| 2.0 Call Record | Click "+ Add Topic" | 5.0 Topic Search Modal (Step 1) |
| 2.0 Call Record | Click Topics tab | Scrolls/jumps to Topics section |
| 5.0 Topic Search (Step 1) | Click [Select] or Recently Used chip | 4.0 Confirmation (Step 2) |
| 5.0 Topic Search (Step 1) | Click × / Escape | 2.0 Call Record (modal closes, no change) |
| 4.0 Confirmation (Step 2) | Click "Add to Inquiry" (success) | 2.0 Call Record + success toast |
| 4.0 Confirmation (Step 2) | Click "Add to Inquiry" (error) | Er.1 Error banner in modal |
| 4.0 Confirmation (Step 2) | Click "← Back to Search" | 5.0 Topic Search (Step 1) |
| Er.1 Error | Click "Retry" | Retries add in modal |
| Er.1 Error | Click "Select Different" | 5.0 Topic Search (Step 1) |

---

## 12. Accessibility Standards
*(Carried from base Web_Wireframes_Design.md — no changes)*

- Normal text (< 18px): minimum 4.5:1 contrast (WCAG AA)
- Large text (≥ 18px bold or ≥ 24px): minimum 3:1
- UI components: minimum 3:1
- Primary text (#1C1B1F) on white (#FFFFFF): ~15.4:1 — exceeds AAA
- All interactive elements reachable via Tab in logical DOM order
- Escape closes modals, drawers, dropdowns
- Focus trap inside fullscreen modal when open
- Modals: `role="dialog"` + `aria-modal="true"`
- Data tables: `<th>` with `scope`, `aria-sort` for sortable columns
- Toast notifications: `role="status"` (success) / `role="alert"` (error)
- Icon-only buttons: `aria-label` required
- Quick-jump tabs: `role="tablist"` / `role="tab"` / `aria-selected`
- Sidebar: `<nav aria-label="Main navigation">`
