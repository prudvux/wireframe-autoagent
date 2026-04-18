# Design.md

## 1. Overview

### Product Description
Web Application Wireframing Design System — a design system reference for building wireframe-fidelity web application prototypes. Covers navigation, layout shells, form controls, data display, feedback/overlays, content blocks, and specialized web patterns for responsive desktop-first applications.

Source: **High-level chat input** + token values carried forward from the **Mobile Wireframe Design.md**. Component inventory is based on the comprehensive web component list. Token values without a Figma source are left blank.

### Design Fidelity
**Wireframe (grayscale).** All color values are grayscale. Token names are preserved — replace grayscale values with brand colors for high-fidelity production.

### Persona Summary
- Web application designers building low-fidelity wireframes for SaaS, enterprise, or internal tools
- UX teams assembling screen flows for stakeholder review before visual design
- Product managers validating page structure, information hierarchy, and interaction flows
- Experience level: intermediate to advanced, familiar with responsive web conventions

### Platform
- **Web** (desktop-first, responsive)
- Primary viewport: 1440px (desktop), responsive down to 375px (mobile)

---

## 2. Colors

### Primary Palette
| Token              | Value   | Usage                                      |
|--------------------|---------|--------------------------------------------|
| color-primary-900  | #1C1B1F | Primary text, active icons, button fills    |
| color-primary-700  | #3A393D | Hover states for primary buttons            |
| color-primary-500  | #A09CAB | Secondary text, inactive icons, placeholders|
| color-primary-300  | #C8C5CE | Disabled text, muted borders                |
| color-primary-50   | #EFF1F5 | Input fills, secondary button fills, borders|

### Neutral Palette
| Token              | Value   | Usage                          |
|--------------------|---------|--------------------------------|
| color-neutral-0    | #FFFFFF | Page background, card background|
| color-neutral-50   | #EFF1F5 | Subtle backgrounds, input fills |
| color-neutral-100  | #E2E4E9 | Dividers, table borders         |
| color-neutral-200  | #D0D2D8 | Stronger dividers, disabled bg  |
| color-neutral-500  | #A09CAB | Placeholder text, inactive states|
| color-neutral-700  | #5A5960 | Secondary body text             |
| color-neutral-900  | #1C1B1F | Primary text, headings          |

### Semantic Colors
| Token              | Value   | Usage                 |
|--------------------|---------|----------------------|
| color-success      |         | Positive feedback     |
| color-warning      |         | Caution states        |
| color-error        |         | Error states          |
| color-info         |         | Informational states  |

> Semantic colors are not defined in wireframe mode. Leave blank — define during high-fidelity phase.

### Accent Colors
| Token              | Value   | Usage                         |
|--------------------|---------|-------------------------------|
| color-accent-1     |         | Secondary call-to-action      |
| color-accent-2     |         | Highlights, badges, tags      |

> Accent colors are not present in wireframe mode. Define during high-fidelity phase.

### Usage Rules
- `color-neutral-900` (#1C1B1F) is the single dark value for all primary text, active icons, and button fills.
- `color-neutral-500` (#A09CAB) is for all placeholder text, inactive labels, and muted icons.
- `color-neutral-50` (#EFF1F5) is for input fills, secondary button fills, card hover states, and table header backgrounds.
- `color-neutral-0` (#FFFFFF) is the universal page/component background.
- `color-neutral-100` (#E2E4E9) is for table row borders, dividers, and card outlines.
- In wireframe mode, no chromatic colors exist — the entire palette is grayscale.

---

## 3. Typography

### Font Families
| Role       | Family   | Fallback Stack          | Source       |
|------------|----------|-------------------------|--------------|
| Primary    | Inter    | system-ui, sans-serif   | Google Fonts |

### Base Scale
| Token    | Size   | Weight Options                           |
|----------|--------|------------------------------------------|
| text-xs  | 11px   | regular-400, semibold-600                |
| text-sm  | 14px   | regular-400, medium-500, semibold-600    |
| text-md  | 16px   | regular-400, medium-500, semibold-600    |
| text-lg  | 20px   | regular-400, semibold-600                |
| text-xl  | 24px   | semibold-600                             |
| text-2xl | 30px   | semibold-600                             |
| text-3xl | 36px   | semibold-600                             |

### Semantic Roles
| Role               | Token    | Weight       | Line Height | Letter Spacing |
|--------------------|----------|--------------|-------------|----------------|
| Page Title (H1)    | text-3xl | semibold-600 | 44px        | -0.2px         |
| Section Title (H2) | text-2xl | semibold-600 | 38px        | 0              |
| Sub-section (H3)   | text-xl  | semibold-600 | 32px        | 0              |
| Card Title (H4)    | text-lg  | semibold-600 | 28px        | 0              |
| Body               | text-md  | regular-400  | 24px        | 0              |
| Body Small         | text-sm  | regular-400  | 20px        | 0              |
| Label              | text-sm  | medium-500   | 20px        | 0              |
| Button Label       | text-sm  | semibold-600 | 20px        | 0.2px          |
| Caption            | text-xs  | regular-400  | 16px        | 0              |
| Overline           | text-xs  | semibold-600 | 16px        | 1px            |
| Table Header       | text-sm  | semibold-600 | 20px        | 0              |
| Input Text         | text-md  | regular-400  | 24px        | 0              |
| Placeholder        | text-md  | regular-400  | 24px        | 0              |

### Line Height
| Token              | Value   | Use Case                              |
|--------------------|---------|---------------------------------------|
| leading-tight      | 16px    | Captions, overlines                   |
| leading-compact    | 20px    | Labels, button text, small body       |
| leading-normal     | 24px    | Body text, inputs, placeholders       |
| leading-loose      | 28–32px | Card titles, sub-section headings     |
| leading-relaxed    | 38–44px | Page titles, section titles           |

### Usage Rules
- Inter is the only font in the wireframe system — used for all text roles.
- Body text uses text-md / regular-400 / 24px line-height.
- Labels use text-sm / medium-500 / 20px line-height.
- Table headers use text-sm / semibold-600.
- Overline uses text-xs / semibold-600 / 1px letter-spacing / uppercase transform.
- Page titles use text-3xl with negative letter-spacing for tighter display.

---

## 4. Spacing

### Base Scale
| Token    | Value  |
|----------|--------|
| space-0  | 0px    |
| space-1  | 4px    |
| space-2  | 8px    |
| space-3  | 12px   |
| space-4  | 16px   |
| space-5  | 20px   |
| space-6  | 24px   |
| space-8  | 32px   |
| space-10 | 40px   |
| space-12 | 48px   |
| space-16 | 64px   |
| space-20 | 80px   |

### Semantic Tokens
| Token                  | Maps To  | Usage                                     |
|------------------------|----------|-------------------------------------------|
| spacing-inline-xs      | space-1  | Gap between icon and badge count           |
| spacing-inline-sm      | space-2  | Gap between icon and label in buttons      |
| spacing-inline-md      | space-3  | Gap between form label and input           |
| spacing-inline-lg      | space-4  | Gap between nav items, filter chips        |
| spacing-stack-sm       | space-2  | Tight vertical stacking (label to input)   |
| spacing-stack-md       | space-4  | Default vertical stacking between fields   |
| spacing-stack-lg       | space-6  | Gap between form sections                  |
| spacing-stack-xl       | space-8  | Gap between page sections                  |
| spacing-inset-sm       | space-2  | Compact component padding (chips, badges)  |
| spacing-inset-md       | space-4  | Default component padding (cards, inputs)  |
| spacing-inset-lg       | space-6  | Large component padding (modals, panels)   |
| spacing-section        | space-12 | Between major page sections                |
| spacing-page-gutter    | space-8  | Page-edge horizontal padding (desktop)     |
| spacing-page-gutter-sm | space-4  | Page-edge horizontal padding (mobile)      |

### Usage Rules
- All spacing must use tokens — no hard-coded pixel values.
- Use `inline` tokens for horizontal gaps, `stack` for vertical, `inset` for padding.
- Desktop page gutter is 32px; collapses to 16px below `md` breakpoint.

---

## 5. Border

### Base Tokens
| Token           | Value  |
|-----------------|--------|
| border-width-0  | 0px    |
| border-width-1  | 1px    |
| border-width-2  | 2px    |

### Border Color Tokens
| Token                  | Value              | Usage                          |
|------------------------|--------------------|--------------------------------|
| border-color-default   | color-neutral-100  | Card outlines, table borders   |
| border-color-strong    | color-neutral-200  | Emphasized boundaries          |
| border-color-input     | color-neutral-50   | Input outlines, select borders |
| border-color-divider   | color-neutral-100  | Divider lines, separators      |
| border-color-focus     |                    | Focus rings (define in hi-fi)  |
| border-color-error     |                    | Error input states (define in hi-fi) |

### Semantic Tokens
| Token                  | Width  | Color              | Usage                          |
|------------------------|--------|--------------------|--------------------------------|
| border-input           | 1px    | border-color-input | Text inputs, selects, textareas|
| border-card            | 1px    | border-color-default | Card outlines                |
| border-table           | 1px    | border-color-default | Table row/column borders     |
| border-divider         | 1px    | border-color-divider | Horizontal/vertical separators|
| border-focus-ring      | 2px    | border-color-focus   | Keyboard focus indicator     |

### Usage Rules
- Cards and tables use 1px `border-color-default` (#E2E4E9) for subtle structure.
- Inputs use 1px `border-color-input` (#EFF1F5) — lighter than card borders.
- Focus ring style is undefined in wireframe — define during high-fidelity phase.

---

## 6. Border Radius

### Base Tokens
| Token       | Value  |
|-------------|--------|
| radius-none | 0px    |
| radius-sm   | 4px    |
| radius-md   | 8px    |
| radius-lg   | 12px   |
| radius-xl   | 16px   |
| radius-full | 9999px |

### Semantic Tokens
| Token             | Maps To     | Usage                              |
|-------------------|-------------|------------------------------------|
| radius-button     | radius-md   | Buttons (8px)                      |
| radius-input      | radius-md   | Text inputs, selects, textareas    |
| radius-card       | radius-lg   | Cards, modals, dialogs (12px)      |
| radius-badge      | radius-full | Pills, badges, status dots         |
| radius-avatar     | radius-full | User avatars                       |
| radius-tooltip    | radius-sm   | Tooltips, popovers (4px)           |
| radius-chip       | radius-full | Filter chips, tag chips            |
| radius-drawer     | radius-lg   | Side panels, drawers (12px)        |

### Usage Rules
- Buttons and inputs share radius-md (8px) for consistency.
- Cards, modals, and drawers share radius-lg (12px).
- Only pills, badges, avatars, and chips use radius-full.
- Nested elements reduce radius: card (12px) → inner elements (8px or smaller).

---

## 7. Shadows / Elevation

### Base Tokens
| Token       | Value                                     | Elevation |
|-------------|-------------------------------------------|-----------|
| shadow-none | none                                      | 0         |
| shadow-xs   | 0 1px 2px rgba(0,0,0,0.05)                | 1         |
| shadow-sm   | 0 2px 4px rgba(0,0,0,0.08)                | 2         |
| shadow-md   | 0 4px 8px rgba(0,0,0,0.12)                | 3         |
| shadow-lg   | 0 8px 16px rgba(0,0,0,0.16)               | 4         |
| shadow-xl   | 0 16px 32px rgba(0,0,0,0.20)              | 5         |

### Semantic Tokens
| Token              | Maps To   | Usage                         |
|--------------------|-----------|-------------------------------|
| shadow-card        | shadow-xs | Default card resting state     |
| shadow-card-hover  | shadow-sm | Card hover / lift              |
| shadow-dropdown    | shadow-md | Dropdowns, popovers, menus     |
| shadow-drawer      | shadow-lg | Side drawers, slide-in panels  |
| shadow-modal       | shadow-xl | Modals, dialogs, overlays      |
| shadow-input-focus | shadow-xs | Subtle glow on focused inputs  |

### Usage Rules
- Elevation implies interactivity: higher shadow = closer to user.
- Cards use shadow-xs at rest, shadow-sm on hover.
- Modals and drawers always sit at shadow-lg/xl with a backdrop scrim (color-neutral-900 at 40% opacity).
- In wireframe mode, shadows are optional — flat borders can replace them where clarity is sufficient.

---

## 8. Layout System

### Grid
| Property          | Value                             |
|-------------------|-----------------------------------|
| Type              | 12-column responsive              |
| Gutter            | space-6 (24px)                    |
| Margin            | space-8 (32px) desktop, space-4 (16px) mobile |
| Max content width | 1280px                            |

### Breakpoints
| Token  | Min Width | Target                    |
|--------|-----------|---------------------------|
| xs     | 0px       | Mobile portrait            |
| sm     | 640px     | Mobile landscape / small tablet |
| md     | 768px     | Tablet portrait            |
| lg     | 1024px    | Tablet landscape / small desktop |
| xl     | 1280px    | Desktop                    |
| 2xl    | 1536px    | Large desktop              |

### Layout Patterns (Manual User Input)
> No layout patterns were provided by the user. Describe the page layout patterns your product uses and when each is used.

### Usage Rules
- Desktop-first for web apps, but ensure responsive behavior at all breakpoints.
- Content never exceeds 1280px; center with auto margins.
- Sidebar collapses to a hamburger drawer below `lg` breakpoint.
- Full-width patterns (data tables, dashboards) may bypass max-width within the app shell.

---

## 9. Component Inventory

---

### **NAVIGATION**

---

### Top Navigation Bar
**Anatomy:** logo, global-search-input, notification-bell, user-avatar
**Variants:** single (persistent header)
**States:** default
**Usage:** Present on every page. Fixed to top. Contains global search, notifications, and account access.

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Border: 1px bottom border-color-default (#E2E4E9)
Height: 56px
Logo: left-aligned, 32px height
Search Input: centered, 320–480px width, color-neutral-50 bg, radius-md (8px), 36px height
Notification Bell: 24px icon, color-neutral-900, right-aligned
User Avatar: 32px circle, color-neutral-50 bg, radius-full, right-aligned
Gap: 16px between right-side items
Padding: 0 32px horizontal
Width: 100% (full viewport)
```

---

### Sidebar Navigation
**Anatomy:** nav-items (icon + label), section-dividers, collapse-toggle
**Variants:** expanded (icon + label), collapsed (icon only)
**States:** default, active (filled bg), hover (tint bg)
**Usage:** Primary navigation for app shells. Persistent on desktop, collapses to drawer on mobile.

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Border: 1px right border-color-default (#E2E4E9)
Width: 240px (expanded), 64px (collapsed)
Nav Item Height: 40px
Nav Item Padding: 8px vertical, 12px horizontal
Nav Item Icon: 20px, color-neutral-500 (inactive) / color-neutral-900 (active)
Nav Item Label: text-sm (14px), medium-500, color-neutral-500 (inactive) / color-neutral-900 (active)
Active Item: color-neutral-50 (#EFF1F5) fill, radius-md (8px)
Hover Item: color-neutral-50 (#EFF1F5) at 50% opacity
Gap: 4px between nav items
Section Divider: 1px border-color-divider, 8px vertical margin
Padding: 12px top, 12px horizontal
```

---

### Breadcrumbs
**Anatomy:** page-links separated by chevrons, current-page (non-clickable)
**Variants:** single
**States:** default, hover (underline)

Component UI Specs:
```
Text: text-sm (14px), regular-400, color-neutral-500 (links) / color-neutral-900 (current)
Separator: chevron icon 16px, color-neutral-500
Gap: 8px between items
Height: 20px
```

---

### Tabs
**Anatomy:** tab-labels, active-indicator
**Variants:** underline tabs, pill/segmented tabs
**States:** active (underline + bold or filled pill), inactive, hover, disabled

Component UI Specs:
```
Underline:
  Tab Label: text-sm (14px), semibold-600 (active) / regular-400 (inactive)
  Active Indicator: 2px bottom border, color-neutral-900
  Tab Padding: 8px vertical, 16px horizontal
  Tab Height: 40px

Pill/Segmented:
  Container: color-neutral-50 (#EFF1F5), radius-md (8px), 4px padding
  Active Pill: color-neutral-0 (#FFFFFF), radius-md (8px), shadow-xs
  Tab Label: text-sm (14px), semibold-600 (active) / regular-400 (inactive)
  Tab Height: 36px
```

---

### Pagination
**Anatomy:** prev-button, page-numbers, next-button, items-per-page selector (optional)
**Variants:** numbered, simple (prev/next only)
**States:** active (filled), default, disabled (first/last)

Component UI Specs:
```
Page Button: 32px square, radius-md (8px), text-sm (14px), medium-500
Active: color-neutral-900 bg, color-neutral-0 text
Default: transparent bg, color-neutral-700 text
Disabled: color-neutral-300 text, cursor not-allowed
Gap: 4px between page buttons
Prev/Next: 32px square, 20px chevron icon
```

---

### Stepper / Wizard Progress Bar
**Anatomy:** step-circles, step-labels, connecting-lines
**Variants:** horizontal, vertical
**States:** complete (checkmark), active (filled circle), pending (outlined circle)

Component UI Specs:
```
Step Circle: 32px, radius-full
  Complete: color-neutral-900 fill, checkmark icon 16px color-neutral-0
  Active: color-neutral-900 fill, step number color-neutral-0
  Pending: 2px border color-neutral-200, color-neutral-500 number
Step Label: text-sm (14px), medium-500 (active) / regular-400 (pending)
Connecting Line: 2px, color-neutral-900 (complete) / color-neutral-200 (pending)
Gap: 8px between circle and label
```

---

### Command Palette / Global Search
**Anatomy:** overlay-backdrop, search-input, results-list grouped by category
**Variants:** single (overlay modal)
**States:** open, closed

Component UI Specs:
```
Backdrop: color-neutral-900 at 40% opacity
Container: color-neutral-0, radius-lg (12px), shadow-modal, max-width 640px, centered
Search Input: 48px height, text-lg (20px), no border, full width
Results Group: category label (text-xs, semibold-600, overline) + list items
Result Item: 40px height, text-sm, 12px horizontal padding, hover bg color-neutral-50
Keyboard Shortcut Badge: text-xs, color-neutral-500, right-aligned
```

---

### **BUTTONS & ACTIONS**

---

### Button
**Anatomy:** icon-left (optional), label, icon-right (optional)
**Variants:** primary, secondary, ghost/tertiary, danger, link-style
**States:** default, hover, active, focus, disabled, loading
**Properties:** size: sm (32px) / md (40px) / lg (48px), fullWidth: boolean

Component UI Specs:
```
Primary:
  Background: color-neutral-900 (default), color-primary-700 (hover), color-neutral-700 (active), color-neutral-200 (disabled)
  Text: color-neutral-0, text-sm (14px), semibold-600, leading 20px, 0.2px letter-spacing
  Border: none
  Border Radius: radius-button (8px)
  Padding: 10px vertical, 16px horizontal (md)
  Height: 40px (md)
  Cursor: pointer (default), not-allowed (disabled)

Secondary:
  Background: color-neutral-50 (default), color-neutral-100 (hover), color-neutral-200 (active), color-neutral-50 at 50% (disabled)
  Text: color-neutral-900
  Border: none
  Border Radius: radius-button (8px)

Ghost/Tertiary:
  Background: transparent (default), color-neutral-50 (hover)
  Text: color-neutral-900 (default), color-neutral-500 (disabled)
  Border: none

Danger:
  Background: color-neutral-700 (default — grayscale stand-in for red)
  Text: color-neutral-0
  Note: replace with color-error in high-fidelity

Link-style:
  Background: transparent
  Text: color-neutral-900, underline on hover
  Padding: 0

Loading: spinner replaces label, button disabled, same bg as default.
Icon: 16px (sm), 20px (md), 24px (lg), same color as text. Gap: 8px to label.
```

---

### Icon Button
**Anatomy:** icon (standalone, no label)
**Variants:** primary, secondary, ghost
**States:** default, hover, active, focus, disabled
**Properties:** size: sm (32px) / md (40px) / lg (48px)

Component UI Specs:
```
Icon: 20px (md), centered
Background: same rules as Button per variant
Border Radius: radius-md (8px) or radius-full for circular
Dimensions: square (32/40/48px)
aria-label: required (icon-only)
```

---

### Button Group
**Anatomy:** 2–4 buttons in horizontal row
**Variants:** attached (shared border), detached (gap between)

Component UI Specs:
```
Attached: shared border-color-default, first has left radius, last has right radius, middle has radius-none
Detached: 8px gap between buttons
```

---

### Split Button
**Anatomy:** primary-action-button + dropdown-trigger
**Variants:** single

Component UI Specs:
```
Primary Section: same as Button primary
Dropdown Trigger: 40px wide, border-left 1px color-neutral-0 at 20% opacity, 20px chevron-down icon
Border Radius: left section has left radius, right section has right radius
```

---

### **FORM CONTROLS**

---

### Text Input
**Anatomy:** label, input-field, helper-text (optional), error-text (optional), icon-left (optional), icon-right (optional)
**Variants:** default, with-icon, with-addon
**States:** default, focus, filled, error, disabled

Component UI Specs:
```
Label: text-sm (14px), medium-500, color-neutral-900, margin-bottom 6px
Input Field: 40px height, text-md (16px), regular-400, color-neutral-900
  Background: color-neutral-0
  Border: 1px solid color-neutral-50 (#EFF1F5)
  Border Radius: radius-input (8px)
  Padding: 10px vertical, 12px horizontal
  Placeholder: color-neutral-500 (#A09CAB)
  Focus: border color changes (define in hi-fi)
  Error: border color changes (define in hi-fi), error text below in color-error + text-sm
  Disabled: bg color-neutral-50, text color-neutral-300, cursor not-allowed
Helper Text: text-sm (14px), regular-400, color-neutral-500
Icon: 20px, 12px from edge, color-neutral-500
Width: 100% of container
```

---

### Text Area
**Anatomy:** label, textarea-field, character-count (optional)
**Variants:** default, auto-grow
**States:** default, focus, filled, error, disabled

Component UI Specs:
```
Same as Text Input except:
  Min Height: 80px (3 rows)
  Resize: vertical
  Character Count: text-xs, color-neutral-500, bottom-right aligned
```

---

### Password Input
**Anatomy:** label, input-field, visibility-toggle-icon
**Variants:** single
**States:** default, focus, filled, error, disabled

Component UI Specs:
```
Same as Text Input plus:
  Visibility Icon: 20px (eye/eye-off), right-aligned, 12px from edge, color-neutral-500
  Gap: 8px between text and icon
```

---

### Search Input
**Anatomy:** search-icon, input-field, clear-button (when filled)
**Variants:** inline (in page), global (in top nav)
**States:** default, focus, filled

Component UI Specs:
```
Search Icon: 20px, left-aligned, color-neutral-500
Clear Button: 16px × icon, right-aligned, appears when input has value
Input: text-md (16px), regular-400
Background: color-neutral-50 (#EFF1F5)
Border: none (inline) or 1px color-neutral-100 (global)
Border Radius: radius-md (8px) or radius-full (pill for global)
Height: 36px (inline), 40px (global)
Padding: 10px vertical, 36px left (icon space), 12px right
```

---

### Select / Dropdown
**Anatomy:** label, trigger-button, dropdown-list, selected-value, chevron-icon
**Variants:** single-select
**States:** default, open, filled, error, disabled

Component UI Specs:
```
Trigger: same dimensions as Text Input (40px height, radius-md)
Chevron: 20px, right-aligned, color-neutral-500
Dropdown List: color-neutral-0, border 1px color-neutral-100, radius-md (8px), shadow-dropdown
  Option: 36px height, text-sm (14px), 12px horizontal padding
  Option Hover: bg color-neutral-50
  Selected Option: text semibold-600, checkmark icon 16px right
Max Height: 240px (scrollable)
```

---

### Multi-Select / Combobox
**Anatomy:** label, input with selected-chips, dropdown-list, search-within
**Variants:** single
**States:** default, open, filled, error, disabled

Component UI Specs:
```
Container: min-height 40px, auto-grows with chips
Selected Chips: radius-full, bg color-neutral-50, text-sm, 4px padding, 16px × remove icon
Chip Gap: 4px
Dropdown: same as Select
```

---

### Checkbox
**Anatomy:** check-box, label
**Variants:** single, group (vertical list)
**States:** unchecked, checked (checkmark), indeterminate (dash), disabled

Component UI Specs:
```
Box: 16px square, radius-sm (4px), border 1px color-neutral-200
  Checked: bg color-neutral-900, checkmark 12px color-neutral-0
  Indeterminate: bg color-neutral-900, dash 10px color-neutral-0
Label: text-sm (14px), regular-400, color-neutral-900, 8px left gap
Group Gap: 8px vertical
Disabled: opacity 50%
```

---

### Radio Button
**Anatomy:** radio-circle, label
**Variants:** single, group (vertical list)
**States:** unselected, selected (inner dot), disabled

Component UI Specs:
```
Circle: 16px, radius-full, border 2px color-neutral-200
  Selected: border color-neutral-900, inner dot 8px color-neutral-900
Label: text-sm (14px), regular-400, color-neutral-900, 8px left gap
Group Gap: 8px vertical
Disabled: opacity 50%
```

---

### Toggle Switch
**Anatomy:** track, thumb, label (optional)
**Variants:** with-label, standalone
**States:** off, on, disabled

Component UI Specs:
```
Track: 44px wide × 24px tall, radius-full
  Off: bg color-neutral-200
  On: bg color-neutral-900
Thumb: 20px circle, color-neutral-0, 2px inset
Label: text-sm (14px), medium-500, 12px gap from track
Disabled: opacity 50%
```

---

### Slider
**Anatomy:** track, thumb, value-label (optional)
**Variants:** single-value, range (two thumbs)
**States:** default, active (dragging), disabled

Component UI Specs:
```
Track (filled): color-neutral-900, 4px height
Track (remaining): color-neutral-50, 4px height
Thumb: 20px circle, color-neutral-500, border 2px color-neutral-900
  Active: scale 1.2
Value Label: text-xs, color-neutral-900, above thumb (optional)
Range: two thumbs, track between them is filled
Height: 40px (touch target)
Disabled: opacity 50%
```

---

### Date Picker
**Anatomy:** trigger-input, calendar-dropdown
**Variants:** single-date, date-range
**States:** default, open, selected, error, disabled

Component UI Specs:
```
Trigger: same as Text Input, calendar icon 20px right-aligned
Calendar Dropdown: 300px wide, color-neutral-0, radius-lg (12px), shadow-dropdown
  Month/Year Nav: 32px arrows, text-sm semibold-600 center
  Day Grid: 7 columns, 36px cells, text-sm regular-400
  Today: bold underline
  Selected: bg color-neutral-900, text color-neutral-0, radius-full
  Range: bg color-neutral-50 between selected dates
```

---

### Time Picker
**Anatomy:** trigger-input, time-dropdown or scroll-columns
**Variants:** single
**States:** default, open, selected

Component UI Specs:
```
Trigger: same as Text Input, clock icon 20px right-aligned
Dropdown: 200px wide, radius-lg (12px), shadow-dropdown
  Hour/Minute columns: scrollable, 36px per option, text-md
```

---

### File Upload
**Anatomy:** drag-and-drop-zone, file-list
**Variants:** single-file, multi-file
**States:** default, drag-hover, uploading, complete, error

Component UI Specs:
```
Drop Zone: dashed 2px border color-neutral-200, radius-lg (12px), 120px min-height
  Icon: 40px upload icon, centered, color-neutral-500
  Text: "Drag and drop or click to browse" text-sm, color-neutral-500
  Drag Hover: border color-neutral-900, bg color-neutral-50
File List Item: 48px height, file-icon 20px + filename + size + remove-button 16px
  Progress Bar: 4px height, color-neutral-900 fill below filename
```

---

### Form Field Wrapper
**Anatomy:** label + input + helper/error-text as a unit
**Variants:** single

Component UI Specs:
```
Label: text-sm, medium-500, margin-bottom 6px
Input: any form control
Helper/Error: text-sm, regular-400, color-neutral-500 (helper) / color-error (error), margin-top 4px
Stack Gap: 6px total (label → input → helper)
Required Indicator: "*" after label, color-error (define in hi-fi)
```

---

### **DATA DISPLAY**

---

### Data Table
**Anatomy:** header-row, body-rows, row-checkbox (optional), sort-indicators, pagination, bulk-action-bar
**Variants:** default, selectable, compact
**States:** default, row-hover, row-selected, loading (skeleton)

Component UI Specs:
```
Header Row: 44px height, bg color-neutral-50, text-sm semibold-600, color-neutral-700
  Sort Icon: 16px, color-neutral-500, rotates on sort direction
Body Row: 52px height (default), 40px (compact), bg color-neutral-0
  Hover: bg color-neutral-50
  Selected: bg color-neutral-50, left 2px border color-neutral-900
Cell Padding: 12px horizontal
Border: 1px bottom border-color-default per row
Checkbox: 16px, leftmost column, 16px padding
Bulk Action Bar: 48px height, fixed bottom, bg color-neutral-900, text color-neutral-0, action buttons
Pagination: below table, right-aligned
```

---

### Card
**Anatomy:** image (optional), title, description, actions (optional), badge (optional)
**Variants:** default, horizontal (image left), stat-card
**States:** default, hover (shadow lift)

Component UI Specs:
```
Background: color-neutral-0
Border: 1px border-color-default
Border Radius: radius-card (12px)
Shadow: shadow-card (resting), shadow-card-hover (hover)
Padding: spacing-inset-md (16px)
Image: top, full-width within card, radius-lg top corners only, aspect-ratio 16:9
Title: text-md (16px), semibold-600, color-neutral-900
Description: text-sm (14px), regular-400, color-neutral-700, 2-line clamp
Actions: bottom, right-aligned, 8px gap between buttons
```

---

### List / List Item
**Anatomy:** leading-element (icon/avatar), title, subtitle (optional), trailing-element (badge/chevron/action)
**Variants:** single-line, two-line, three-line
**States:** default, hover, active, selected

Component UI Specs:
```
Single-line: 40px height, text-sm, leading icon 20px
Two-line: 56px height, title text-sm semibold + subtitle text-sm regular color-neutral-500
Three-line: 72px height, + description line text-sm regular, 2-line clamp
Leading: 20px icon or 32px avatar, 12px right gap
Trailing: 20px icon or badge, 12px left gap
Hover: bg color-neutral-50
Padding: 8px vertical, 12px horizontal
Divider: 1px bottom border-color-divider (optional)
```

---

### Stat / Metric Card
**Anatomy:** label, value, trend-indicator (optional), sparkline (optional)
**Variants:** single

Component UI Specs:
```
Background: color-neutral-0
Border: 1px border-color-default
Border Radius: radius-card (12px)
Padding: spacing-inset-md (16px)
Label: text-sm (14px), regular-400, color-neutral-500
Value: text-2xl (30px), semibold-600, color-neutral-900
Trend: text-sm, arrow-up/down icon 16px, color-neutral-700 (grayscale stand-in)
Min Width: 200px
```

---

### Badge / Tag / Chip
**Anatomy:** label, remove-button (chip only), dot-indicator (badge only)
**Variants:** badge (count), tag (status label), chip (removable filter)
**States:** default, hover (chip), active (chip)

Component UI Specs:
```
Badge: min-width 20px, height 20px, radius-full, bg color-neutral-900, text-xs color-neutral-0, centered
Tag: height 24px, radius-sm (4px), bg color-neutral-50, text-xs semibold-600, 8px horizontal padding
Chip: height 28px, radius-full, bg color-neutral-50, text-sm regular-400, 12px left / 8px right padding
  Remove Icon: 16px ×, color-neutral-500, right side
  Hover: bg color-neutral-100
```

---

### Avatar
**Anatomy:** image or initials-fallback
**Variants:** image, initials, icon-fallback
**Properties:** size: xs (24px) / sm (32px) / md (40px) / lg (48px) / xl (64px)

Component UI Specs:
```
Shape: radius-full (circle)
Background (fallback): color-neutral-50
Text (initials): semibold-600, color-neutral-900, size = avatar size / 2.5
Border: 2px color-neutral-0 (when stacked in groups)
```

---

### Tooltip
**Anatomy:** content-text, arrow
**Variants:** top, bottom, left, right
**States:** visible, hidden

Component UI Specs:
```
Background: color-neutral-900
Text: text-xs (11px), regular-400, color-neutral-0
Border Radius: radius-tooltip (4px)
Padding: 4px 8px
Arrow: 6px triangle, same color as bg
Max Width: 240px
Shadow: shadow-xs
Delay: 300ms show, 100ms hide
```

---

### Key-Value Pair / Description List
**Anatomy:** key-label, value-text

Component UI Specs:
```
Key: text-sm (14px), regular-400, color-neutral-500
Value: text-sm (14px), medium-500, color-neutral-900
Layout: horizontal (key left, value right) or stacked (key above value)
Gap: 4px (stacked), 16px (horizontal)
Row Gap: 12px between pairs
```

---

### **FEEDBACK & OVERLAYS**

---

### Toast / Snackbar
**Anatomy:** icon (optional), message-text, action-link (optional), dismiss-button
**Variants:** success, error, warning, info
**States:** entering, visible, exiting

Component UI Specs:
```
Background: color-neutral-900 (all variants in wireframe — differentiate in hi-fi)
Text: text-sm (14px), regular-400, color-neutral-0
Icon: 20px, left-aligned, color-neutral-0
Action Link: text-sm, semibold-600, color-neutral-0, underline
Dismiss: 16px × icon, right-aligned
Border Radius: radius-md (8px)
Padding: 12px 16px
Max Width: 400px
Position: bottom-right, 24px from edges
Auto-dismiss: 4s (success/info), persistent (error/warning)
Shadow: shadow-md
```

---

### Banner / Alert
**Anatomy:** icon, message-text, action-button (optional), dismiss-button (optional)
**Variants:** success, error, warning, info
**States:** visible, dismissed

Component UI Specs:
```
Background: color-neutral-50 (all variants in wireframe)
Text: text-sm (14px), regular-400, color-neutral-900
Icon: 20px, left-aligned, color-neutral-900
Border-left: 4px, color-neutral-900 (differentiate color per variant in hi-fi)
Border Radius: radius-sm (4px)
Padding: 12px 16px
Width: 100% of container
Dismiss: 16px × icon, right-aligned
```

---

### Modal / Dialog
**Anatomy:** backdrop, container, header (title + close), body, footer (actions)
**Variants:** confirmation, form, informational
**States:** open, closed

Component UI Specs:
```
Backdrop: color-neutral-900 at 40% opacity
Container: color-neutral-0, radius-card (12px), shadow-modal
  Max Width: 480px (sm), 640px (md), 800px (lg)
  Max Height: 80vh, scrollable body
Header: title text-lg semibold-600, close button 24px × icon, 20px padding
Body: 20px padding, text-md regular-400
Footer: 16px padding, right-aligned buttons, 8px gap
```

---

### Drawer / Side Panel
**Anatomy:** backdrop (optional), panel, header (title + close), body, footer (optional)
**Variants:** right-slide, left-slide
**States:** open, closed

Component UI Specs:
```
Backdrop: color-neutral-900 at 40% opacity (optional)
Panel: color-neutral-0, shadow-drawer
  Width: 400px (sm), 560px (md), 720px (lg)
  Height: 100vh
  Border Radius: radius-drawer (12px) on inner edge only
Header: title text-lg semibold-600, close 24px ×, 20px padding, bottom border 1px
Body: 20px padding, scrollable
Footer: 16px padding, top border 1px, right-aligned actions
Transition: slide-in 200ms ease-out
```

---

### Popover
**Anatomy:** trigger, content-container, arrow
**Variants:** top, bottom, left, right
**States:** open, closed

Component UI Specs:
```
Container: color-neutral-0, radius-md (8px), shadow-dropdown, border 1px color-neutral-100
Padding: 12px
Arrow: 8px, color-neutral-0, border matches container
Max Width: 320px
```

---

### Progress Bar
**Anatomy:** track, filled-bar, label (optional)
**Variants:** determinate, indeterminate
**States:** in-progress, complete

Component UI Specs:
```
Track: full-width, 4px height, bg color-neutral-50, radius-full
Filled: bg color-neutral-900, radius-full, width = % complete
  Indeterminate: animated sliding bar
Label: text-xs, color-neutral-700, right-aligned or above
Height: 4px (bar only), 20px (with label)
```

---

### Spinner / Loading Indicator
**Anatomy:** circular spinning arc
**Variants:** inline (16px), default (24px), page (48px)
**States:** spinning

Component UI Specs:
```
Arc: 2px stroke, color-neutral-900 (75% arc), color-neutral-100 (25% bg arc)
Size: 16px (inline) / 24px (default) / 48px (page)
Animation: rotate 360° in 800ms linear infinite
```

---

### Skeleton Loader
**Anatomy:** placeholder shapes mimicking content
**Variants:** text-line, avatar, card, table-row
**States:** loading (animated shimmer)

Component UI Specs:
```
Shape Background: color-neutral-50
Shimmer: linear gradient animation, color-neutral-100 → color-neutral-50, 1.5s loop
Text Line: 16px height, radius-sm (4px), 60–100% random widths
Avatar: circle, same size as real avatar
Card: matches card dimensions
Border Radius: matches target component
```

---

### **LAYOUT & STRUCTURE**

---

### Page Shell / App Shell
**Anatomy:** top-nav-bar (fixed top), sidebar (fixed left), content-area (scrollable center)
**Variants:** sidebar + top bar, top bar only

Component UI Specs:
```
Top Bar: 56px height, fixed, full-width, z-index 50
Sidebar: 240px width (expanded) / 64px (collapsed), fixed, height calc(100vh - 56px), z-index 40
Content Area: margin-left 240px (expanded) / 64px (collapsed), margin-top 56px, padding 32px
  Max Width: 1280px within content area (optional)
Mobile (< lg): sidebar becomes drawer overlay, content is full-width
```

---

### Divider / Separator
**Anatomy:** horizontal or vertical line
**Variants:** horizontal (full-width), horizontal (inset), vertical

Component UI Specs:
```
Horizontal: 1px height, border-color-divider (#E2E4E9), full-width or inset with 16px padding
Vertical: 1px width, border-color-divider, full-height of parent
Margin: 8px vertical (horizontal), 8px horizontal (vertical)
```

---

### Accordion / Collapsible Section
**Anatomy:** header (title + chevron), collapsible-body
**Variants:** single-expand, multi-expand
**States:** expanded (chevron rotated), collapsed

Component UI Specs:
```
Header: 48px height, text-sm semibold-600, color-neutral-900, full-width clickable
Chevron: 20px, right-aligned, rotates 180° on expand
Body: padding 16px, text-md regular-400
Border: 1px bottom border-color-divider per item
Transition: height 200ms ease
```

---

### Empty State
**Anatomy:** illustration/icon, headline, description, primary-action-button
**Variants:** single

Component UI Specs:
```
Icon: 64px, color-neutral-300, centered
Headline: text-lg (20px), semibold-600, color-neutral-900, margin-top 16px
Description: text-md (16px), regular-400, color-neutral-500, margin-top 8px, max-width 400px
CTA: primary button, margin-top 24px
Layout: centered vertically and horizontally in container
```

---

### Error State Page
**Anatomy:** error-code, message, description, action-buttons
**Variants:** 404, 500, offline

Component UI Specs:
```
Error Code: text-3xl (36px), semibold-600, color-neutral-300
Message: text-xl (24px), semibold-600, color-neutral-900, margin-top 8px
Description: text-md (16px), regular-400, color-neutral-500, margin-top 8px
Actions: primary button ("Go home") + secondary ("Try again"), margin-top 24px, 8px gap
Layout: centered in content area
```

---

### **CONTENT & MEDIA**

---

### Image
**Anatomy:** image-element, placeholder, loading-state
**Variants:** default, rounded, circular (avatar)
**States:** loaded, loading (skeleton), error (broken-image icon)

Component UI Specs:
```
Placeholder: bg color-neutral-50, image icon 24px centered, color-neutral-300
Border Radius: per variant (none / radius-md / radius-full)
Aspect Ratio: 16:9 (default), 1:1 (square/avatar), or auto
Loading: skeleton shimmer matching dimensions
Error: broken-image icon 24px, "Image not found" text-xs color-neutral-500
```

---

### Carousel / Content Slider
**Anatomy:** slide-container, slides, prev/next-arrows, dot-indicators
**Variants:** single

Component UI Specs:
```
Container: full-width within parent, overflow hidden
Prev/Next: 40px circular buttons, bg color-neutral-0, shadow-sm, 20px chevron icon
  Position: vertically centered, 16px from edges
Dots: 8px circles, color-neutral-200 (inactive) / color-neutral-900 (active), 8px gap
  Position: centered below, 16px margin-top
Transition: slide 300ms ease
```

---

### Map Embed
**Anatomy:** map-container, placeholder

Component UI Specs:
```
Container: bg color-neutral-50, radius-lg (12px), overflow hidden
Placeholder: map-pin icon 32px centered, "Map loading" text-sm color-neutral-500
Min Height: 240px
```

---

### **SPECIALIZED WEB COMPONENTS**

---

### Notification Panel / Dropdown
**Anatomy:** trigger (bell icon + badge), dropdown-list of notification items
**Variants:** single

Component UI Specs:
```
Trigger: bell icon 24px, badge count (if > 0) top-right
Dropdown: 360px wide, max-height 480px, scrollable, radius-lg (12px), shadow-dropdown
Header: "Notifications" text-sm semibold-600, "Mark all read" link right-aligned, 16px padding
Item: 64px height, avatar 32px + title text-sm + timestamp text-xs color-neutral-500
  Unread: left 3px border color-neutral-900 + bg color-neutral-50
  Read: no border, bg color-neutral-0
Divider: 1px between items
Footer: "View all" link, centered, 12px padding
```

---

### User Menu / Account Dropdown
**Anatomy:** trigger (avatar), dropdown (user info + menu items + logout)
**Variants:** single

Component UI Specs:
```
Trigger: avatar 32px, hover ring 2px color-neutral-200
Dropdown: 240px wide, radius-lg (12px), shadow-dropdown
User Info: avatar 40px + name text-sm semibold + email text-xs color-neutral-500, 16px padding
Divider: 1px
Menu Items: 36px height, text-sm, 20px icon left, 12px padding, hover bg color-neutral-50
Logout: text color-neutral-700 (grayscale stand-in for danger in wireframe)
```

---

### Inline Editing
**Anatomy:** display-text (default), edit-input (active), save/cancel actions
**Variants:** single

Component UI Specs:
```
Display: text-md, regular-400, hover shows edit icon 16px, cursor pointer
  Hover: dotted underline color-neutral-200
Edit: Text Input appears in-place, same width, auto-focus
  Actions: checkmark (save) + × (cancel) icons 20px, right-aligned, 4px gap
Transition: instant (no animation)
```

---

### Filter Bar
**Anatomy:** search-input, filter-dropdowns, active-filter-chips, clear-all-button
**Variants:** single

Component UI Specs:
```
Layout: horizontal row, flex-wrap
Search: 240px width, Search Input component
Filter Dropdowns: Select components, 160px min-width
Active Chips: Chip components, removable, 8px gap
Clear All: ghost button, "Clear all" text, right-aligned
Gap: 8px between all elements
Padding: 12px vertical
Border: 1px bottom border-color-divider (optional)
```

---

### Bulk Action Bar
**Anatomy:** selection-count, action-buttons, deselect-button
**Variants:** single (appears when rows selected in table)

Component UI Specs:
```
Background: color-neutral-900
Text: text-sm, color-neutral-0
Buttons: ghost buttons, text color-neutral-0, 8px gap
Deselect: × icon 20px + "Deselect all" link, left-aligned
Position: fixed bottom or sticky above table footer
Height: 48px
Padding: 12px 24px
Border Radius: radius-md (8px) top corners (if floating)
Shadow: shadow-md
```

---

### Context Menu
**Anatomy:** menu-items, dividers, keyboard-shortcuts
**Variants:** single (right-click triggered)

Component UI Specs:
```
Container: color-neutral-0, radius-md (8px), shadow-dropdown, border 1px color-neutral-100
Min Width: 180px
Item: 36px height, text-sm regular-400, 20px icon left (optional), 12px padding
  Shortcut: text-xs, color-neutral-500, right-aligned
  Hover: bg color-neutral-50
  Danger: text color-neutral-700 (grayscale stand-in)
Divider: 1px border-color-divider, 4px vertical margin
```

---

### Drag-and-Drop Sortable List
**Anatomy:** list-items with drag-handle, drop-zone-indicator
**Variants:** single

Component UI Specs:
```
Drag Handle: 6-dot grip icon 16px, left-aligned, color-neutral-300, cursor grab
  Dragging: cursor grabbing, item shadow-md, opacity 90%
Drop Zone: 2px dashed border color-neutral-900, 4px height, bg color-neutral-50 at 50%
Item: same as List Item specs + drag handle
```

---

### Timeline / Activity Log
**Anatomy:** timeline-line, event-dots, event-content
**Variants:** vertical

Component UI Specs:
```
Timeline Line: 2px, color-neutral-100, left-aligned
Event Dot: 8px circle, color-neutral-900 (completed) / color-neutral-200 (pending)
  Position: centered on timeline line
Content: right of dot, 16px left gap
  Title: text-sm, semibold-600, color-neutral-900
  Description: text-sm, regular-400, color-neutral-700
  Timestamp: text-xs, color-neutral-500
Gap: 24px between events
```

---

## 10. Interaction Patterns

### Interaction Principles
- Every action must have visible feedback within 100ms.
- Destructive actions always require explicit confirmation.
- Progressive disclosure: show essential content first, reveal detail on demand.
- Keyboard-first: every action reachable without a mouse.

### Global Interaction Rules
- Click targets: minimum 32×32px on desktop, 44×44px on touch.
- Debounce rapid-fire actions (submit buttons, save) by 300ms.
- Double-click is never the only way to trigger an action.

### Form Interactions
- Validate on blur for individual fields; validate on submit for the full form.
- Inline error messages appear directly below the field, using color-error + text-sm.
- Tab order follows visual reading order (top-to-bottom, left-to-right).

### Validation & Error Handling
- Required fields show error only after first interaction (not on page load).
- Error messages use the pattern: "[Field name] [what went wrong]." (e.g., "Email address is not valid.")

### Submission & Feedback States
- Submit button enters loading state on click — spinner replaces label, button is disabled.
- On success: show inline success toast (auto-dismiss 4s) or redirect.
- On failure: show inline error banner above the form with a retry action.

### Loading States
- Skeleton screens for initial page/section loads.
- Spinner overlays for actions that take >1s.
- Progress bars for multi-step or upload flows.

### Empty States
- Every list/table/card-grid must have an empty state with: an icon, a headline, a description, and a primary action (e.g., "Create your first project").

### Error States (System-level)
- 404: friendly message + search + link to home.
- 500: apologetic message + auto-retry option + support link.
- Offline: banner at top, disable destructive actions, queue non-destructive actions.

### Feedback Patterns
| Type    | Component | Duration   | Dismissible |
|---------|-----------|------------|-------------|
| Success | Toast     | 4s auto    | Yes         |
| Warning | Banner    | Persistent | Yes         |
| Info    | Toast     | 6s auto    | Yes         |
| Error   | Banner    | Persistent | Yes (with action) |

### Confirmation Flows
- Destructive actions (delete, remove, revoke) require a confirmation dialog.
- Dialog states the consequence explicitly (e.g., "This will permanently delete 12 files.").
- Confirm button uses danger variant; cancel is secondary.

### Navigation Interactions
- Page transitions: fade-in (150ms ease-out).
- Anchor scrolls: smooth-scroll (300ms).

### Search & Filtering Patterns
- Search debounce: 300ms after last keystroke.
- Active filters shown as removable chips above results.
- "Clear all filters" action always visible when filters are active.

### Data Interaction Patterns
- Tables: sortable columns with sort-direction indicator, row hover highlight.
- Lists: click to expand or navigate.
- Cards: click-to-detail; hover lifts card (shadow-card-hover).

### Inline Editing Patterns
- Click to activate edit mode (not double-click).
- Save on blur or explicit save button; Escape cancels.
- Show a subtle edit icon on hover to signal editability.

### Hover, Focus & Active States
- Hover: background tint (color-neutral-50) or underline for links.
- Focus: border-focus-ring (2px, define color in hi-fi, 2px offset) — never remove outline.
- Active: darken background by one shade or scale down 98% (50ms).

### Selection Patterns
- Single-select: radio buttons or highlight row/card.
- Multi-select: checkboxes; show count ("3 selected") + bulk action bar.

### Unsaved Changes Handling
- Dirty form triggers a "You have unsaved changes" dialog on navigation away.
- Dialog offers: Save, Discard, Cancel.

### Progressive Disclosure
- Show essential content first; reveal details via expand/collapse, tabs, or stepped flows.
- Never hide primary actions behind progressive disclosure.

---

## 11. Navigation Patterns

### Primary Navigation
- **Sidebar** — persistent on desktop (240px expanded, 64px collapsed). Contains 5–9 top-level items with icons.
- Collapses to hamburger drawer below `lg` breakpoint.

### Secondary Navigation
- **Tabs** (horizontal, within content area) for sub-sections.
- Visually subordinate to sidebar (smaller text, no icons or smaller icons).

### Navigation Behaviour
- Current location is always highlighted (active bg fill in sidebar, underline in tabs).
- Transitions between pages: route-based, no full reloads (SPA).
- URL reflects current state for shareability and browser back/forward.

### Contextual Navigation
- Breadcrumbs on all pages deeper than 2 levels.
- In-page nav (sticky sidebar TOC) for long-scroll content pages.

### Search as Navigation
- Command palette accessible via `Cmd+K` / `Ctrl+K`.
- Results grouped by category (pages, records, actions).
- Top nav search for simpler filtering within current context.

### Navigation Feedback
| State    | Style                                                   |
|----------|---------------------------------------------------------|
| Active   | Filled bg color-neutral-50 + bold label + color-neutral-900 icon |
| Hover    | Background tint color-neutral-50 at 50% opacity        |
| Focus    | border-focus-ring visible                                |

### Navigation Rules
- Never open internal links in new tabs unless the user will lose in-progress work.
- Sidebar active state persists across child pages within the same section.
- Mobile: sidebar becomes a full-height drawer overlay with backdrop.

---

## 12. Accessibility Standards

### Contrast Rules
- Normal text (< 18px): minimum 4.5:1 against background (WCAG AA).
- Large text (≥ 18px bold or ≥ 24px): minimum 3:1.
- UI components and graphical objects: minimum 3:1.
- Primary text (#1C1B1F) on white (#FFFFFF): ~15.4:1 — exceeds AAA.
- Placeholder text (#A09CAB) on white (#FFFFFF): ~3.0:1 — meets AA for large text only. Review in high-fidelity.
- Placeholder text (#A09CAB) on light fill (#EFF1F5): ~2.3:1 — **fails AA**. Must be addressed in high-fidelity.

### Keyboard Navigation
- All interactive elements reachable via Tab in logical DOM order.
- Enter / Space activates buttons and links.
- Arrow keys navigate within composite widgets (tabs, menus, date pickers, table rows).
- Escape closes modals, dropdowns, drawers, popovers, command palette.
- `Cmd+K` / `Ctrl+K` opens command palette from anywhere.

### Focus States
- border-focus-ring (2px, define color in high-fidelity, 2px offset) on every focusable element.
- Never use `outline: none` without providing a visible alternative.
- Focus order matches visual reading order (left-to-right, top-to-bottom).
- Focus trap inside modals and drawers when open.

### Screen Reader Considerations
- All images have descriptive `alt` text; decorative images use `alt=""` + `aria-hidden="true"`.
- Dynamic content changes announced with `aria-live` regions (polite for non-urgent, assertive for errors).
- Form fields have associated `<label>` elements or `aria-label`.
- Modals trap focus and are announced with `role="dialog"` + `aria-modal="true"`.
- Icon-only buttons have `aria-label` describing the action.
- Data tables use proper `<th>` with `scope` attributes, and `aria-sort` for sortable columns.
- Toast notifications use `role="status"` for auto-dismiss, `role="alert"` for persistent errors.
- Sidebar navigation uses `<nav>` landmark with `aria-label="Main navigation"`.
