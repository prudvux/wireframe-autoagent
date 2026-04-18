# Design.md

## 1. Overview

### Product Description
Mobile App Wireframing UI Kit — a community design system library providing reusable wireframe-fidelity components for mobile app prototyping. The kit covers navigation, content views, form controls, system elements, and layout primitives for iOS and Android mobile platforms.

Source: **Figma file** (fully extracted). All sections are based on components, styles, and values found in the Figma library.

### Design Fidelity
**Wireframe (grayscale).** All color values are grayscale. Token names are preserved — replace grayscale values with brand colors for high-fidelity production.

### Persona Summary
- Mobile app designers creating low-fidelity prototypes and wireframes
- UX teams needing a consistent component kit for rapid screen assembly
- Product managers reviewing early-stage flows before visual design begins
- Experience level: intermediate to advanced Figma users

### Platform
- **Mobile** (iOS and Android)
- Primary viewport: 375px width (iPhone standard)

---

## 2. Colors

### Primary Palette
| Token              | Value   | Usage                                      |
|--------------------|---------|--------------------------------------------|
| color-primary-900  | #1C1B1F | Primary text, active icons, button fills    |
| color-primary-500  | #A09CAB | Secondary text, inactive icons, placeholders|
| color-primary-50   | #EFF1F5 | Input fills, secondary button fills, borders|

### Neutral Palette
| Token              | Value   | Usage                    |
|--------------------|---------|--------------------------|
| color-neutral-0    | #FFFFFF | Page background, card background |
| color-neutral-50   | #EFF1F5 | Subtle backgrounds, input fills  |
| color-neutral-500  | #A09CAB | Placeholder text, inactive states|
| color-neutral-900  | #1C1B1F | Primary text, headings           |

### Semantic Colors
| Token              | Value   | Usage                 |
|--------------------|---------|----------------------|
| color-success      |         | Positive feedback     |
| color-warning      |         | Caution states        |
| color-error        |         | Error states          |
| color-info         |         | Informational states  |

> Semantic colors are not defined in the wireframe kit. Leave blank — define during high-fidelity phase.

### Accent Colors
| Token              | Value   | Usage                         |
|--------------------|---------|-------------------------------|
| color-accent-1     |         | Secondary call-to-action      |
| color-accent-2     |         | Highlights, badges, tags      |

> Accent colors are not present in the wireframe kit. Define during high-fidelity phase.

### Usage Rules
- `color-neutral-900` (#1C1B1F) is the single dark value used for all primary text, active icons, button fills, and slider thumbs.
- `color-neutral-500` (#A09CAB) is used for all placeholder text, inactive tab labels, and inactive icons.
- `color-neutral-50` (#EFF1F5) is used for input field backgrounds, secondary button fills, bordered input outlines, and pill-shaped back buttons.
- `color-neutral-0` (#FFFFFF) is the universal page/component background.
- In wireframe mode, no chromatic colors exist — the entire palette is grayscale.

---

## 3. Typography

### Font Families
| Role       | Family   | Fallback Stack          | Source       |
|------------|----------|-------------------------|--------------|
| Primary    | Inter    | system-ui, sans-serif   | Google Fonts |

### Base Scale
| Token    | Size   | Weight Options                    |
|----------|--------|-----------------------------------|
| text-xs  | 11px   | semibold-600                      |
| text-sm  | 14px   | regular-400                       |
| text-md  | 16px   | regular-400, medium-500, semibold-600 |
| text-lg  | 20px   | regular-400, semibold-600         |
| text-xl  | 24px   | semibold-600                      |
| text-2xl | 27px   | semibold-600                      |
| text-3xl | 32px   | semibold-600                      |

### Semantic Roles
| Role               | Token    | Weight       | Line Height | Letter Spacing |
|--------------------|----------|--------------|-------------|----------------|
| Large Title        | text-3xl | semibold-600 | 40px        | 0              |
| Medium Title       | text-lg  | semibold-600 | 32px        | 0              |
| Small Title        | text-md  | semibold-600 | 24px        | 0              |
| Page Title (Nav)   | text-md  | semibold-600 | 24px        | 0              |
| Body               | text-md  | regular-400  | 24px        | 0              |
| Body Small (Text)  | text-sm  | regular-400  | 20px        | 0              |
| Button Label       | text-md  | semibold-600 | 22px        | 0.2px          |
| Placeholder        | text-md  | regular-400  | 20px        | 0              |
| Tab Label (Active) | text-xs  | semibold-600 | normal      | 0.2px          |
| Caption / Detail   | text-sm  | regular-400  | 17px        | 0              |
| Collapsable "More" | text-md  | semibold-600 | 24px        | 0              |

### Line Height
| Token              | Value   | Use Case                              |
|--------------------|---------|---------------------------------------|
| leading-tight      | 17px    | Captions, detail text                 |
| leading-compact    | 20px    | Small text, placeholder text          |
| leading-normal     | 22–24px | Body text, button labels, small title |
| leading-loose      | 32px    | Medium titles                         |
| leading-relaxed    | 40px    | Large titles                          |

### Usage Rules
- Inter is the only font in the wireframe kit — used for all text roles.
- Body text uses text-md / regular-400 / 24px line-height.
- Small body text uses text-sm (14px) / regular-400 / 20px line-height / color-neutral-500 (#A09CAB).
- Button labels use text-md / semibold-600 / 22px line-height / 0.2px letter-spacing.
- Tab labels at the bottom bar use text-xs (11px) / semibold-600.
- Large titles use text-3xl (32px) / semibold-600 / 40px line-height.
- Medium titles use text-lg (20px) / semibold-600 / 32px line-height.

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
| space-9  | 36px   |
| space-12 | 48px   |

### Semantic Tokens
| Token                  | Maps To  | Usage                                     |
|------------------------|----------|-------------------------------------------|
| spacing-inline-sm      | space-2  | Gap between icon and label in search bar   |
| spacing-inline-md      | space-4  | Gap between nav bar action icons           |
| spacing-stack-sm       | space-1  | Gap between title and subtitle             |
| spacing-stack-md       | space-2  | Vertical gap between tab icon and label    |
| spacing-inset-sm       | space-2  | Component vertical padding (buttons)       |
| spacing-inset-md       | space-4  | Default page horizontal padding (16px)     |
| spacing-inset-lg       | space-6  | Component horizontal padding (buttons)     |
| spacing-page-gutter    | space-4  | Page-edge horizontal padding (16px)        |

### Spacer Component
The kit includes a dedicated `View / Space` component with 4 sizes:
| Size | Value |
|------|-------|
| XS   | 4px   |
| S    | 8px   |
| M    | 16px  |
| L    | 24px  |

### Usage Rules
- All components use 16px horizontal page padding (`spacing-page-gutter`).
- The Space component is the primary mechanism for vertical spacing between content blocks.
- Button internal padding: 14px vertical, 24px horizontal for primary; 14px vertical, 20px left / 48px right for secondary.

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
| border-color-default   | color-neutral-50   | Input outlines, search borders |
| border-color-strong    | color-neutral-50   | Bottom-line input underline    |
| border-color-divider   | color-neutral-500  | Divider lines (#A09CAB)        |
| border-color-focus     |                    | (Not defined in wireframe kit) |
| border-color-error     |                    | (Not defined in wireframe kit) |

### Semantic Tokens
| Token                  | Width  | Color              | Usage                          |
|------------------------|--------|--------------------|--------------------------------|
| border-input-outlined  | 2px    | border-color-default | Style 2 text fields, search   |
| border-input-underline | 2px    | border-color-default | Style 3 text fields (bottom)  |
| border-tag-outlined    | 1px    | border-color-divider | Tag chip outlines (Style 1)   |

### Usage Rules
- Text fields have three border styles: filled (no border, bg fill), outlined (2px border, no fill), and underline (2px bottom border only).
- Search bars follow the same three-style pattern: pill-shaped filled, rounded outlined, and rounded filled.
- Focus and error border states are not defined in the wireframe kit — define during high-fidelity phase.

---

## 6. Border Radius

### Base Tokens
| Token       | Value  |
|-------------|--------|
| radius-none | 0px    |
| radius-md   | 12px   |
| radius-lg   | 24px   |
| radius-full | 32px   |

### Semantic Tokens
| Token             | Maps To     | Usage                                    |
|-------------------|-------------|------------------------------------------|
| radius-button     | radius-md   | Primary and secondary buttons (12px)     |
| radius-input      | radius-md   | Text fields style 1 and 2 (12px)        |
| radius-search-pill| radius-full | Search bar style 1 (32px, pill-shaped)   |
| radius-search     | radius-md   | Search bar styles 2 and 3 (12px)        |
| radius-tag-pill   | 27px        | Tag chip Style 1 (outlined pill)         |
| radius-tag-filled | radius-md   | Tag chip Style 2 (filled, 12px)          |
| radius-carousel   | 16px        | Carousel image cards (16px)              |
| radius-back-button| radius-lg   | Pill-shaped back button in top nav (24px)|
| radius-slider     | radius-lg   | Slider thumb (24px)                      |

### Usage Rules
- 12px is the dominant radius — used for buttons, inputs, cards, and non-pill search bars.
- 32px (pill / full-round) is only used for the pill-shaped search bar style.
- 24px is used for the back-button pill in the top navigation bar and slider thumbs.

---

## 7. Shadows / Elevation

### Base Tokens
| Token       | Value | Elevation |
|-------------|-------|-----------|
| shadow-none | none  | 0         |

> The wireframe kit uses no shadow/elevation on any component. All depth is communicated through background color contrast (white vs #EFF1F5). Define shadows during high-fidelity phase.

### Usage Rules
- No shadows in wireframe mode. All components are flat.
- Elevation hierarchy is established through fill color only: white foreground on #EFF1F5 background, or vice versa.

---

## 8. Layout System

### Grid
| Property          | Value       |
|-------------------|-------------|
| Type              | Single column, full-width |
| Gutter            | space-4 (16px) |
| Margin            | space-4 (16px) left and right |
| Max content width | 375px       |

### Breakpoints
| Token  | Width  | Target           |
|--------|--------|------------------|
| mobile | 375px  | iPhone standard  |

> This is a mobile-only wireframe kit. No tablet or desktop breakpoints are defined.

### Layout Patterns (Manual User Input)
> No layout patterns were provided by the user. Describe the page layout patterns your product uses and when each is used.

### Usage Rules
- All components are 375px width, designed for mobile-first.
- Content flows in a single column with 16px horizontal padding.
- Fixed elements: status bar at top (54px iOS / 48px Android), home indicator at bottom (21px iOS / 24px Android), bottom tab bar (56px), top navigation bar (48–56px).

---

## 9. Component Inventory

### Navigation / Top Navigation Bar
**Anatomy:** back-icon, page-title (optional), action-icons (share, bookmark, more)
**Variants:** Style 1 (back + action icons), Style 2 (pill back + action icons), Style 3 (back + centered title + action icon)
**States:** default
**Properties:** style: 1/2/3
**Usage:** Use Style 3 for pages with a clear title. Style 1 for detail pages with multiple actions. Style 2 for overlay/modal contexts.

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Text: color-neutral-900 (#1C1B1F), text-md (16px), semibold-600, leading 24px, center-aligned (Style 3)
Padding: 12px vertical, 16px horizontal
Icons: 24px, color-neutral-900
Border Radius: radius-lg (24px) on pill back button (Style 2), bg color-neutral-50
Height: 48px (Style 1, 3), 56px (Style 2)
Overflow: clip
```

---

### Navigation / Bottom Tab Bar View
**Anatomy:** tab-icon, tab-label (optional), active-dot (optional)
**Variants:** Style 1 (icon + label), Style 2 (icon + active dot), Style 3 (icon only)
**States:** active (color-neutral-900), inactive (color-neutral-500)
**Properties:** style: 1/2/3; tabs: 4 default (Home, Search, Saved, Profile)
**Usage:** Use Style 1 when label clarity is needed. Style 2 for minimal indication. Style 3 for maximum content space.

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Tab Label: color-neutral-900 (active) / color-neutral-500 (inactive), text-xs (11px), semibold-600, 0.2px letter-spacing
Padding: 8px vertical, 36px horizontal (between tabs)
Icons: 24px, color-neutral-900 (active) / color-neutral-500 (inactive)
Active Dot (Style 2): 4px circle, color-neutral-900, radius-full (8px)
Tab Size: 48px wide, 40px tall
Height: 56px total
```

---

### Navigation / Top Tabs Bar
**Anatomy:** tab-labels with underline indicator
**Variants:** Style 1 (underline tabs), Style 2 (underline tabs with subtitle)
**States:** active (underline + bold), inactive (plain)
**Properties:** style: 1/2

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Height: 52px (Style 1), 60px (Style 2)
Width: 375px
```

---

### Navigation / Segmented Tabs Bar
**Anatomy:** segmented-pill with active segment highlighted
**Variants:** Style 1, Style 2
**States:** active (filled segment), inactive (plain)
**Properties:** style: 1/2

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Height: 64px per style
Width: 375px
```

---

### Navigation / Tool Bar
**Anatomy:** action icons in horizontal row
**Variants:** Style 1, Style 2, Style 3
**Properties:** style: 1/2/3

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Height: 56px per style
Icons: 24px
Width: 375px
```

---

### View / Button Primary
**Anatomy:** label
**Variants:** single (dark fill)
**States:** default
**Properties:** label text

Component UI Specs:
```
Background: color-neutral-900 (#1C1B1F)
Text: color-neutral-0 (#FFFFFF), text-md (16px), semibold-600, leading 22px, 0.2px letter-spacing
Border: border-width-0
Border Radius: radius-button (12px)
Padding: 14px vertical, 24px horizontal
Height: 50px (approx)
Width: fluid (fills container minus 16px page gutter each side)
Cursor: pointer
```

---

### View / Button Secondary
**Anatomy:** label
**Variants:** single (light fill)
**States:** default
**Properties:** label text

Component UI Specs:
```
Background: color-neutral-50 (#EFF1F5)
Text: color-neutral-900 (#1C1B1F), text-md (16px), semibold-600, leading 22px, 0.2px letter-spacing
Border: border-width-0
Border Radius: radius-button (12px)
Padding: 14px vertical, 20px left, 48px right
Height: 50px (approx)
Width: fluid
Cursor: pointer
```

---

### View / Button Group Horizontal
**Anatomy:** 3–4 action buttons in horizontal row, each with icon + label
**Variants:** Style 1 (filled rounded rect per button, bg color-neutral-50), Style 2 (circle icon button in color-neutral-900 + label below), Style 3 (icon + label inline, no container)
**Properties:** style: 1/2/3; actions: Save, Share, Message, More

Component UI Specs:
```
Style 1 — Filled rect buttons:
  Button Background: color-neutral-50 (#EFF1F5), radius-lg (16px)
  Button Size: 92px wide, auto height
  Button Padding: 16px vertical, 18px horizontal
  Icon: 24px, color-neutral-900 (#1C1B1F)
  Label: color-neutral-900 (#1C1B1F), 13px, semibold-600, 0.2px letter-spacing
  Gap (icon to label): 4px
  Buttons Gap: 8px
  Container Padding: 12px vertical, 16px horizontal
  Height: 100px

Style 2 — Circle icon buttons:
  Button Background: color-neutral-900 (#1C1B1F), radius-full (32px)
  Button Size: 56px circle (16px padding around 24px icon)
  Icon: 24px, color-neutral-0 (#FFFFFF)
  Label: color-neutral-900 (#1C1B1F), 13px, semibold-600, 0.2px letter-spacing
  Gap (button to label): 8px
  Button Column Width: 68px
  Layout: justify-between, 20px horizontal padding
  Container Padding: 12px vertical
  Height: 104px

Style 3 — Inline icon + label:
  Button Background: none
  Icon: 24px, color-neutral-900 (#1C1B1F)
  Label: color-neutral-900 (#1C1B1F), 13px, semibold-600, 0.2px letter-spacing
  Gap (icon to label): 8px
  Button Column Width: 68px
  Layout: justify-between, 28px horizontal padding
  Container Padding: 12px vertical
  Height: 72px

All Styles:
  Background: color-neutral-0 (#FFFFFF)
  Width: 375px
  Overflow: clip
```

---

### View / Button Group Vertical
**Anatomy:** vertically stacked primary + secondary buttons
**Variants:** Style 1
**Properties:** style: 1

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Primary Button: color-neutral-900 (#1C1B1F) fill, text color-neutral-0 (#FFFFFF), radius-md (12px), 14px vertical / 20px horizontal padding, 343px width
Secondary Button: color-neutral-50 (#EFF1F5) fill, text color-neutral-900 (#1C1B1F), radius-md (12px), 14px vertical / 20px horizontal padding, 343px width
Button Text: text-md (16px), semibold-600, leading 22px, 0.2px letter-spacing
Gap: 8px between buttons
Container Padding: 12px vertical, 16px horizontal
Height: 132px (Style 1)
Width: 375px
```

---

### View / Button Group Bottom Sticky
**Anatomy:** 1–2 buttons fixed to bottom of screen
**Variants:** Style 1 (single primary), Style 2 (primary + ghost), Style 3 (primary + secondary)
**Properties:** style: 1/2/3

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Height: 66–82px per style
Width: 375px
```

---

### Control / Text Field
**Anatomy:** placeholder-text, container
**Variants:** Style 1 (filled bg), Style 2 (outlined border), Style 3 (underline bottom border)
**States:** default (placeholder visible)
**Properties:** style: 1/2/3; placeholder text

Component UI Specs:
```
Style 1 — Filled:
  Background: color-neutral-50 (#EFF1F5)
  Text: color-neutral-500 (#A09CAB), text-md (16px), regular-400, leading 20px
  Border: none
  Border Radius: radius-input (12px)
  Padding: 12px vertical, 16px horizontal

Style 2 — Outlined:
  Background: color-neutral-0 (#FFFFFF)
  Text: color-neutral-500 (#A09CAB), text-md (16px), regular-400, leading 20px
  Border: 2px solid color-neutral-50 (#EFF1F5)
  Border Radius: radius-input (12px)
  Padding: 12px vertical, 16px horizontal

Style 3 — Underline:
  Background: color-neutral-0 (#FFFFFF)
  Text: color-neutral-500 (#A09CAB), text-md (16px), regular-400, leading 20px
  Border: 2px bottom border, color-neutral-50 (#EFF1F5)
  Border Radius: none
  Padding: 12px vertical

Outer Padding: 6px vertical, 16px horizontal (all styles)
Height: 56px (input), 68px (with outer padding)
Width: 375px
Overflow: clip, text-overflow ellipsis (Styles 2, 3)
```

---

### Control / Text Field Big
**Anatomy:** multiline placeholder-text, container
**Variants:** Style 1 (filled), Style 2 (outlined)
**Properties:** style: 1/2

Component UI Specs:
```
Height: 148px per style
Width: 375px
```

---

### Control / Text Input Password
**Anatomy:** placeholder-text, visibility-toggle icon (eye), container
**Variants:** Style 1 (filled bg), Style 2 (outlined border)
**Properties:** style: 1/2

Component UI Specs:
```
Style 1 — Filled:
  Background: color-neutral-50 (#EFF1F5)
  Border: none
  Border Radius: radius-md (12px)
  Padding: 10px vertical, 16px horizontal

Style 2 — Outlined:
  Background: color-neutral-0 (#FFFFFF)
  Border: 2px solid color-neutral-50 (#EFF1F5)
  Border Radius: radius-md (12px)
  Padding: 10px vertical, 16px horizontal

All Styles:
  Background (outer): color-neutral-0 (#FFFFFF)
  Placeholder Text: color-neutral-500 (#A09CAB), text-md (16px), regular-400, leading 20px
  Visibility Icon: 24px (visibility icon), right-aligned
  Gap: 8px between text and icon
  Outer Padding: 6px vertical, 16px horizontal
  Height: 56px (input), 68px (with outer padding)
  Width: 375px
  Overflow: clip
```

---

### Control / Text Field Code
**Anatomy:** 6 individual code-entry cells in horizontal row
**Variants:** Style 1 (filled cells), Style 2 (outlined cells)
**Properties:** style: 1/2

Component UI Specs:
```
Style 1 — Filled:
  Cell Background: color-neutral-50 (#EFF1F5)
  Cell Border: none
  Cell Border Radius: radius-md (12px)
  Cell Height: 44px
  Cell Width: fluid (equal distribution)

Style 2 — Outlined:
  Cell Background: color-neutral-0 (#FFFFFF)
  Cell Border: 2px solid color-neutral-50 (#EFF1F5)
  Cell Border Radius: radius-md (12px)
  Cell Height: 44px
  Cell Width: fluid (equal distribution)

All Styles:
  Background: color-neutral-0 (#FFFFFF)
  Cells: 6 cells per row
  Gap: 8px between cells
  Padding: 6px vertical, 16px horizontal
  Height: 56px
  Width: 375px
  Overflow: clip
```

---

### Control / Text Field Phone
**Anatomy:** country-code selector (left) + phone number input (right)
**Variants:** Style 1 (filled), Style 2 (outlined)
**Properties:** style: 1/2

Component UI Specs:
```
Style 1 — Filled:
  Country Code Container: color-neutral-50 (#EFF1F5), radius-md (12px), 80px width, 16px left padding, 12px right padding, 10px vertical padding
  Phone Input: color-neutral-50 (#EFF1F5), radius-md (12px), fluid width, 16px horizontal padding, 12px vertical padding

Style 2 — Outlined:
  Country Code Container: color-neutral-0 (#FFFFFF), 2px border color-neutral-50, radius-md (12px), 80px width
  Phone Input: color-neutral-0 (#FFFFFF), 2px border color-neutral-50, radius-md (12px), fluid width

All Styles:
  Background: color-neutral-0 (#FFFFFF)
  Country Code Text: color-neutral-500 (#A09CAB), text-md (16px), semibold-600, leading 20px
  Dropdown Arrow: 24px icon, right side of country code
  Phone Placeholder: color-neutral-500 (#A09CAB), text-md (16px), regular-400, leading 20px
  Gap: 8px between code and phone input
  Padding: 6px vertical, 16px horizontal
  Height: 56px
  Width: 375px
  Overflow: clip
```

---

### Control / Text Field Date
**Anatomy:** 3 segmented date fields (Day, Month, Year) in horizontal row
**Variants:** Style 1 (filled), Style 2 (outlined)
**Properties:** style: 1/2

Component UI Specs:
```
Style 1 — Filled:
  Field Background: color-neutral-50 (#EFF1F5)
  Field Border: none
  Field Border Radius: radius-md (12px)

Style 2 — Outlined:
  Field Background: color-neutral-0 (#FFFFFF)
  Field Border: 2px solid color-neutral-50 (#EFF1F5)
  Field Border Radius: radius-md (12px)

All Styles:
  Background: color-neutral-0 (#FFFFFF)
  Fields: 3 equal-width segments (Day, Month, Year)
  Placeholder Text: color-neutral-500 (#A09CAB), text-md (16px), regular-400, leading 20px
  Field Padding: 16px horizontal, 12px vertical
  Gap: 8px between fields
  Outer Padding: 6px vertical, 16px horizontal
  Height: 56px
  Width: 375px
  Overflow: clip
```

---

### Control / Credit Card Fields View
**Anatomy:** card-number, expiry, CVV fields grouped
**Variants:** Style 1, Style 2
**Properties:** style: 1/2

Component UI Specs:
```
Height: 160px per style
Width: 375px
```

---

### Control / Drop Down Selector
**Anatomy:** placeholder-text, dropdown-arrow icon, container
**Variants:** Style 1 (filled bg), Style 2 (outlined border)
**Properties:** style: 1/2

Component UI Specs:
```
Style 1 — Filled:
  Background: color-neutral-50 (#EFF1F5)
  Border: none
  Border Radius: radius-md (12px)
  Padding: 10px vertical, 16px horizontal

Style 2 — Outlined:
  Background: color-neutral-0 (#FFFFFF)
  Border: 2px solid color-neutral-50 (#EFF1F5)
  Border Radius: radius-md (12px)
  Padding: 12px vertical, 16px horizontal

All Styles:
  Background (outer): color-neutral-0 (#FFFFFF)
  Placeholder Text: color-neutral-500 (#A09CAB), text-md (16px), regular-400, leading 20px
  Arrow Icon: 24px (arrow_back_ios_new rotated), right-aligned
  Gap: 8px between text and icon
  Outer Padding: 6px vertical, 16px horizontal
  Style 1 Height: 56px
  Style 2 Height: 60px
  Width: 375px
  Overflow: clip
```

---

### Control / Date Range Picker Preview
**Anatomy:** start-date, end-date display
**Variants:** Style 1 (label + date side-by-side columns), Style 2 (calendar icon + stacked dates + "Change" action link with chevron)
**Properties:** style: 1/2

Component UI Specs:
```
Style 1 — Two-column:
  Background: color-neutral-0 (#FFFFFF)
  Label (Start/End): color-neutral-500 (#A09CAB), text-sm (14px), regular-400, leading 20px
  Date Value: color-neutral-900 (#1C1B1F), text-md (16px), semibold-600, leading 24px
  Gap (label to date): 2px vertical
  Layout: two equal columns, 16px horizontal padding each
  Padding: 12px vertical
  Height: 70px
  Width: 375px

Style 2 — Icon + stacked dates:
  Background: color-neutral-0 (#FFFFFF)
  Calendar Icon: 24px, color-neutral-900 (#1C1B1F), left-aligned (date_range icon)
  Date Text: color-neutral-900 (#1C1B1F), text-md (16px), semibold-600, leading 24px, stacked vertically
  "Change" Link: color-neutral-500 (#A09CAB), text-md (16px), semibold-600, leading 24px, right-aligned
  Chevron: 24px, right of "Change"
  Gap (icon to dates): 12px
  Gap (between stacked dates): 2px
  Layout: justify-between (icon+dates left, change+chevron right)
  Padding: 12px vertical, 16px horizontal
  Height: 74px
  Width: 375px

Overflow: clip (both styles)
```

---

### Control / Switch Toggle With Title
**Anatomy:** title-label + toggle switch
**Variants:** Style 1 (title left, toggle right), Style 2 (toggle left, title right)
**Properties:** style: 1/2

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Title: color-neutral-900 (#1C1B1F), text-md (16px), semibold-600, leading 24px
Toggle Track: color-neutral-500 (#A09CAB), 44px wide × 32px tall, radius-full (32px)
Toggle Thumb: color-neutral-0 (#FFFFFF), 24px circle, radius-full (32px), 4px inset from track edge
Layout: Style 1 = title (flex-1) left + toggle right; Style 2 = toggle left + title (flex-1) right
Gap (Style 2): 12px between toggle and title
Padding: 12px vertical, 16px horizontal
Height: 56px
Width: 375px
Overflow: clip
```

---

### Control / Slider
**Anatomy:** track-filled, thumb, track-remaining
**Variants:** single (continuous slider)
**States:** default
**Properties:** value position

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Track (filled): color-neutral-900 (#1C1B1F), 2.5px height
Track (remaining): color-neutral-50 (#EFF1F5), 2.5px height
Thumb: color-neutral-500 (#A09CAB), 28px circle, radius-lg (24px)
Padding: 12px vertical, 16px horizontal
Height: 68px
Width: 375px
```

---

### Control / Slider With Icons
**Anatomy:** left-icon (remove/minus), track-filled, thumb, track-remaining, right-icon (add/plus)
**Variants:** single
**Properties:** value position

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Left Icon: 24px (remove/minus icon), color-neutral-900 (#1C1B1F)
Right Icon: 24px (add/plus icon), color-neutral-900 (#1C1B1F)
Track (filled): color-neutral-900 (#1C1B1F), 2.5px height
Track (remaining): color-neutral-50 (#EFF1F5), 2.5px height
Thumb: color-neutral-500 (#A09CAB), 28px circle, radius-lg (24px)
Track Padding: 8px (inner track container)
Gap: 8px between icons and track
Padding: 12px vertical, 16px horizontal
Height: 68px
Width: 375px
Overflow: clip
```

---

### Control / Slider Range
**Anatomy:** title-label + value display (top row), track with two thumbs (bottom row)
**Variants:** single
**Properties:** min/max value positions

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Title Row:
  Title: color-neutral-900 (#1C1B1F), text-md (16px), semibold-600, leading 24px, left-aligned
  Value: color-neutral-900 (#1C1B1F), text-md (16px), semibold-600, leading 24px, right-aligned (e.g., "10-60")
  Layout: justify-between

Slider Track:
  Track (before min thumb): color-neutral-50 (#EFF1F5), 2.5px height
  Track (between thumbs): color-neutral-900 (#1C1B1F), 2.5px height
  Track (after max thumb): color-neutral-50 (#EFF1F5), 2.5px height
  Min Thumb: color-neutral-500 (#A09CAB), 28px circle, radius-lg (24px)
  Max Thumb: color-neutral-500 (#A09CAB), 28px circle, radius-lg (24px)
  Track Padding: 8px vertical

Container Padding: 12px vertical, 16px horizontal
Height: 92px
Width: 375px
Overflow: clip
```

---

### View / Search Bar
**Anatomy:** search-icon, placeholder-text, container
**Variants:** Style 1 (pill filled), Style 2 (rounded outlined), Style 3 (rounded filled)
**States:** default
**Properties:** style: 1/2/3; placeholder text

Component UI Specs:
```
Style 1 — Pill:
  Background: color-neutral-50 (#EFF1F5)
  Border Radius: radius-full (32px)
  Padding: 10px vertical, 16px left, 48px right

Style 2 — Outlined:
  Background: color-neutral-0 (#FFFFFF)
  Border: 2px solid color-neutral-50 (#EFF1F5)
  Border Radius: radius-md (12px)
  Padding: 10px vertical, 16px horizontal

Style 3 — Filled Rounded:
  Background: color-neutral-50 (#EFF1F5)
  Border Radius: radius-md (12px)
  Padding: 10px vertical, 16px horizontal

All Styles:
  Icon: search, 24px, color-neutral-500 (#A09CAB)
  Text: color-neutral-500 (#A09CAB), text-md (16px), regular-400, leading 20px
  Gap: 8px between icon and text
  Outer Padding: 12px vertical, 16px horizontal
  Height: 68px (with outer padding)
  Width: 375px
```

---

### View / Large Title
**Anatomy:** title-text
**Variants:** single

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Text: color-neutral-900 (#1C1B1F), text-3xl (32px), semibold-600, leading 40px
Padding: 8px vertical, 16px horizontal
Height: 56px
Width: 375px
```

---

### View / Large Title With Subtitle
**Anatomy:** title-text, subtitle-text

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Title: color-neutral-900 (#1C1B1F), text-3xl (32px), semibold-600, leading 40px
Subtitle: color-neutral-900 (#1C1B1F), text-md (16px), regular-400, leading 24px
Gap: 8px between title and subtitle
Padding: 16px all sides
Height: 128px
Width: 375px
```

---

### View / Medium Title
**Anatomy:** title-text
**Variants:** single

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Text: color-neutral-900 (#1C1B1F), text-lg (20px), semibold-600, leading 32px
Padding: 8px top, 4px bottom, 16px horizontal
Height: 44px
Width: 375px
```

---

### View / Medium Title With Subtitle
**Anatomy:** title-text, subtitle-text

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Title: color-neutral-900 (#1C1B1F), text-lg (20px), semibold-600, leading 32px
Subtitle: color-neutral-900 (#1C1B1F), text-md (16px), regular-400, leading 24px
Gap: 4px between title and subtitle
Padding: 16px all sides
Height: 116px
Width: 375px
```

---

### View / Small Title
**Anatomy:** title-text
**Variants:** single

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Text: color-neutral-900 (#1C1B1F), text-md (16px), semibold-600, leading 24px
Padding: 8px top, 4px bottom, 16px horizontal
Height: 36px
Width: 375px
```

---

### View / Small Text
**Anatomy:** description-text
**Variants:** single
**Usage:** Secondary descriptive text below titles or as standalone captions. Uses muted color.

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Text: color-neutral-500 (#A09CAB), text-sm (14px), regular-400, leading 20px
Padding: 8px vertical, 16px horizontal
Height: 56px
Width: 375px
```

---

### View / Regular Text
**Anatomy:** body-text
**Variants:** single

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Text: color-neutral-900 (#1C1B1F), text-md (16px), regular-400, leading 24px
Padding: 8px vertical, 16px horizontal
Height: 64px
Width: 375px
```

---

### View / Regular Text Collapsable
**Anatomy:** body-text (truncated), "More" link with fade gradient
**Variants:** single
**Usage:** Long text blocks that truncate to 3 lines with a white fade gradient and a "More" tap target to expand.

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Text: color-neutral-900 (#1C1B1F), text-md (16px), regular-400, leading 24px
"More" Link: color-neutral-900 (#1C1B1F), text-md (16px), semibold-600, leading 24px
Fade Gradient: linear-gradient from white (100% opacity) to white (0% opacity), 96px wide, bottom-right
Text Clamp: 3 lines (72px height), overflow hidden, text-overflow ellipsis
Gap: 4px between text and "More" row
Padding: 8px vertical, 16px horizontal
Height: 88px (collapsed)
Width: 375px
```

---

### View / Hero Image View
**Anatomy:** image-placeholder, overlay-content (optional)
**Variants:** Style 1 (large hero, 236px), Style 2 (medium hero with text overlay, 224px), Style 3 (medium hero with text overlay, 224px)
**Properties:** style: 1/2/3

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Image Placeholder: color-neutral-50 (#EFF1F5), rounded corners
Style 1 Height: 236px
Style 2 Height: 224px
Style 3 Height: 224px
Padding: 16px horizontal (image inset from edges)
Width: 375px
Total Heights: 236px / 224px / 224px per style
```

---

### View / Hero Video View
**Anatomy:** video-placeholder, play-indicator

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Video Placeholder: color-neutral-50 (#EFF1F5), rounded corners
Play Icon: centered, 24px
Height: 212px
Width: 375px
```

---

### View / Carousel View Horizontal Image
**Anatomy:** horizontally scrollable cards, each with image-placeholder + title label
**Variants:** Style 1 (image above, title below), Style 2 (image with title overlaid at bottom)
**Properties:** style: 1/2

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Card Width: 280px per card
Image Placeholder: color-neutral-50 (#EFF1F5), 188px height, radius-lg (16px)
Title: color-neutral-900 (#1C1B1F), text-md (16px), semibold-600, leading 24px
Card Gap: 12px between cards (left padding on second card)
Card Padding: 16px left (first card), 8px top, 12px bottom (Style 1) / 8px vertical (Style 2)
Gap (image to title): 8px (Style 1); overlaid at bottom (Style 2)
Overflow: clip (horizontal scroll)
Style 1 Height: 240px
Style 2 Height: 204px
Width: 375px
```

---

### View / Carousel View Square Image
**Anatomy:** horizontally scrollable square image cards
**Variants:** single

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Image Placeholder: color-neutral-50 (#EFF1F5), square aspect ratio
Height: 180px
Width: 375px
Overflow: clip (horizontal scroll)
```

---

### View / List View Title
**Anatomy:** rows with title text
**Variants:** single

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Title: color-neutral-900 (#1C1B1F), text-md (16px), semibold-600, leading 24px
Row Padding: 16px horizontal
Height: 240px (for ~5 rows)
Width: 375px
```

---

### View / List View Title Subtitle
**Anatomy:** rows with title + subtitle text
**Variants:** single

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Title: color-neutral-900 (#1C1B1F), text-md (16px), semibold-600, leading 24px
Subtitle: color-neutral-500 (#A09CAB), text-sm (14px), regular-400, leading 20px
Gap: 2px between title and subtitle
Row Padding: 16px horizontal
Height: 350px
Width: 375px
```

---

### View / List View Images
**Anatomy:** rows with thumbnail image + title + detail text
**Variants:** single (small thumbnail)

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Thumbnail: color-neutral-50 (#EFF1F5), rounded, left-aligned
Title: color-neutral-900 (#1C1B1F), text-md (16px), semibold-600
Detail: color-neutral-500 (#A09CAB), text-sm (14px), regular-400
Gap: 12px between thumbnail and text
Row Padding: 16px horizontal
Height: 280px
Width: 375px
```

---

### View / List View Images Large
**Anatomy:** rows with large thumbnail image + title + detail text
**Variants:** single (large thumbnail)

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Thumbnail: color-neutral-50 (#EFF1F5), larger rectangle, left-aligned
Height: 400px
Width: 375px
```

---

### View / List View Fill Width Images Title and Details
**Anatomy:** vertically stacked cards, each with full-width image + title + rating/distance/time detail row
**Variants:** single

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Image: color-neutral-50 (#EFF1F5), full container width (minus 16px padding each side), ~179px height, rounded
Title: color-neutral-900 (#1C1B1F), text-md (16px), semibold-600, leading 20px
Detail Row: rating (star icon 16px + score text) + dot separator (2.5px circle) + distance + dot + time
Detail Text: color-neutral-900 (#1C1B1F), text-sm (14px), regular-400, leading 17px
Dot Separator: color-neutral-900 (#1C1B1F), 2.5px circle
Padding: 16px horizontal
Height: 891px (for 2 cards stacked)
Width: 375px
```

---

### View / List View Radio Buttons
**Anatomy:** rows with radio button indicator + title text
**Variants:** Style 1 (outlined radio), Style 2 (filled radio)
**Properties:** style: 1/2

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Style 1 Height: 160px (per group)
Style 2 Height: 160px (per group)
Width: 375px
```

---

### View / List View Icons
**Anatomy:** rows with left icon + title + optional right chevron
**Variants:** Style 1 (single-line rows), Style 2 (rows with subtitle)
**Properties:** style: 1/2

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Icon: 24px, color-neutral-900 (#1C1B1F), left-aligned
Title: color-neutral-900 (#1C1B1F), text-md (16px), semibold-600
Subtitle: color-neutral-500 (#A09CAB), text-sm (14px), regular-400
Padding: 16px horizontal
Style 1 Height: 240px
Style 2 Height: 240px
Width: 375px
```

---

### View / Categories Tiles
**Anatomy:** grid of image/icon tiles with labels
**Variants:** Style 1 (2-column grid with images), Style 2 (2-column grid with images, alt layout)
**Properties:** style: 1/2

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Tile Image: color-neutral-50 (#EFF1F5), rounded
Tile Label: color-neutral-900 (#1C1B1F), text-md (16px), semibold-600
Style 1 Height: 184px
Style 2 Height: 184px
Width: 375px
```

---

### View / Categories Navigation Bar (Scrollable)
**Anatomy:** horizontal scrollable icon tiles with labels below
**Variants:** Style 1 (circle icons + labels, 112px), Style 2 (circle icons + labels, 108px), Style 3 (compact text-only pills, 78px)
**Properties:** style: 1/2/3

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Icon Container: color-neutral-50 (#EFF1F5), circular (Style 1/2) or pill (Style 3)
Icon: 24px, color-neutral-900 (#1C1B1F), centered
Label: color-neutral-900 (#1C1B1F), text-sm (13px), regular-400
Scroll: horizontal overflow, clip
Style 1 Height: 112px
Style 2 Height: 108px
Style 3 Height: 78px
Width: 375px
```

---

### View / Categories Navigation Bar (Standalone)
**Anatomy:** horizontal scrollable circle icon tiles with labels
**Variants:** single (matches scrollable category pattern)

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Height: 368px
Width: 375px
```

---

### View / Tiles View Icon Text
**Anatomy:** icon + text tiles in grid or list layout
**Variants:** Style 1 (2-column grid, icon above text, 144px), Style 2 (single-row icon + text, 72px), Style 3 (single-row icon + text + chevron, 80px), Style 4 (compact single-row, 48px)
**Properties:** style: 1/2/3/4

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Icon: 24px, color-neutral-900 (#1C1B1F)
Title: color-neutral-900 (#1C1B1F), text-md (16px), semibold-600
Subtitle: color-neutral-500 (#A09CAB), text-sm (14px), regular-400
Padding: 16px horizontal
Style 1 Height: 144px
Style 2 Height: 72px
Style 3 Height: 80px
Style 4 Height: 48px
Width: 375px
```

---

### View / Tags Group
**Anatomy:** wrapping row of tag chips
**Variants:** Style 1 (pill-shaped outlined tags, border color-neutral-500, radius-full 27px), Style 2 (rounded filled tags, bg color-neutral-50, radius-md 12px)
**Properties:** style: 1/2

Component UI Specs:
```
Style 1 — Outlined pills:
  Background (chip): transparent
  Border: 1px solid color-neutral-500 (#A09CAB)
  Border Radius: 27px (pill)
  Text: color-neutral-900 (#1C1B1F), text-md (16px), medium-500, leading 22px
  Chip Padding: 8px vertical, 16px horizontal

Style 2 — Filled rounded:
  Background (chip): color-neutral-50 (#EFF1F5)
  Border: none
  Border Radius: radius-md (12px)
  Text: color-neutral-900 (#1C1B1F), text-md (16px), medium-500, leading 22px
  Chip Padding: 8px vertical, 16px horizontal

All Styles:
  Background (container): color-neutral-0 (#FFFFFF)
  Layout: flex-wrap
  Gap: 8px between chips
  Padding: 12px vertical, 16px horizontal
  Height: 154px per style
  Width: 375px
```

---

### View / Rating View
**Anatomy:** star-icon(s) + rating value + review count text
**Variants:** Style 1 (single star + score + review text), Style 2 (5-star row + score + review text)
**Properties:** style: 1/2

Component UI Specs:
```
Style 1 — Single star:
  Star Icon: 24px, color-neutral-900 (#1C1B1F), single filled star
  Score: color-neutral-900 (#1C1B1F), text-md (16px), semibold-600, leading 24px
  Review Count: color-neutral-500 (#A09CAB), text-md (16px), regular-400, leading 24px
  Gap: 4px between star and score, 8px between score group and review text

Style 2 — Five stars:
  Star Icons: 20px each, 5 icons (filled + half), color-neutral-900 (#1C1B1F)
  Score: color-neutral-900 (#1C1B1F), text-md (16px), semibold-600, leading 24px
  Review Count: color-neutral-500 (#A09CAB), text-md (16px), regular-400, leading 24px
  Gap: 4px between stars, 4px to score, 8px to review text

All Styles:
  Background: color-neutral-0 (#FFFFFF)
  Padding: 4px vertical, 16px horizontal
  Height: 32px
  Width: 375px
  Overflow: clip
```

---

### View / Person
**Anatomy:** avatar (optional), name, subtitle, thumbnail (optional)
**Variants:** Style 1 (circular avatar + name + subtitle), Style 2 (name + subtitle + right thumbnail)
**Properties:** style: 1/2

Component UI Specs:
```
Style 1 — Avatar left:
  Avatar: 40px circle, color-neutral-50 (#EFF1F5), radius-full (40px)
  Name: color-neutral-900 (#1C1B1F), text-md (16px), semibold-600, leading 24px
  Subtitle: color-neutral-500 (#A09CAB), text-sm (14px), regular-400, leading 20px
  Gap (avatar to text): 12px
  Gap (name to subtitle): 2px
  Padding: 8px vertical, 16px horizontal
  Height: 62px
  Width: 375px

Style 2 — Thumbnail right:
  Thumbnail: 56px wide × 64px tall, color-neutral-50 (#EFF1F5), radius-md (12px), right-aligned
  Name: color-neutral-900 (#1C1B1F), text-md (16px), semibold-600, leading 24px
  Subtitle: color-neutral-500 (#A09CAB), text-sm (14px), regular-400, leading 20px
  Gap (text to thumbnail): 12px
  Gap (name to subtitle): 2px
  Padding: 12px vertical, 16px horizontal
  Height: 88px
  Width: 375px

All Styles:
  Background: color-neutral-0 (#FFFFFF)
  Overflow: clip
```

---

### View / Chat Bubble
**Anatomy:** message-text, timestamp, tail
**Variants:** Style 1 (sent — right-aligned, dark bg, 168px height), Style 2 (received — left-aligned, light bg, 100px height)
**Properties:** style: 1/2

Component UI Specs:
```
Style 1 — Sent:
  Background: color-neutral-900 (#1C1B1F)
  Text: color-neutral-0 (#FFFFFF), text-md (16px), regular-400
  Alignment: right-aligned
  Border Radius: radius-md (12px) with tail on bottom-right
  Height: 168px
  Width: 375px

Style 2 — Received:
  Background: color-neutral-50 (#EFF1F5)
  Text: color-neutral-900 (#1C1B1F), text-md (16px), regular-400
  Alignment: left-aligned
  Border Radius: radius-md (12px) with tail on bottom-left
  Height: 100px
  Width: 375px
```

---

### View / Chat Messages List View
**Anatomy:** vertical list of chat bubbles (mixed sent/received)
**Variants:** single

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Contains: multiple Chat Bubble instances stacked vertically
Height: 574px
Width: 375px
```

---

### View / Chat Messages List Group View
**Anatomy:** grouped chat thread with date separators and multiple bubbles
**Variants:** single

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Contains: date group headers + Chat Bubble instances
Height: 682px
Width: 375px
```

---

### Control / Chat Message Text Input
**Anatomy:** text-input field, send-button, attachment-button (optional)
**Variants:** Style 1, Style 2
**Properties:** style: 1/2

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Input Field: color-neutral-50 (#EFF1F5) fill, radius-md (12px)
Placeholder Text: color-neutral-500 (#A09CAB), text-md (16px), regular-400
Action Icons: 24px, color-neutral-900 (#1C1B1F)
Style 1 Height: 68px
Style 2 Height: 68px
Width: 375px
```

---

### View / Progress Indicator
**Anatomy:** multi-segment progress track with active/inactive segments
**Variants:** Style 1 (rounded segments with gaps), Style 2 (connected segments, overlapping)
**States:** active (color-neutral-900), inactive (color-neutral-50)
**Properties:** style: 1/2; segments: 4 default

Component UI Specs:
```
Style 1 — Segmented with gaps:
  Background: color-neutral-0 (#FFFFFF)
  Active Segment: color-neutral-900 (#1C1B1F), 4px height, rounded ends
  Inactive Segment: color-neutral-50 (#EFF1F5), 4px height, rounded ends
  Gap: 12px between segments
  Padding: 16px all sides
  Height: 32px
  Width: 375px

Style 2 — Connected segments:
  Background: color-neutral-0 (#FFFFFF)
  Active Segment: color-neutral-900 (#1C1B1F), 4px height, rounded ends
  Inactive Segment: color-neutral-50 (#EFF1F5), 4px height, rounded ends
  Overlap: -4px margin between segments (connected appearance)
  Padding: 16px vertical, 16px left, 20px right
  Height: 32px
  Width: 375px
```

---

### View / Divider
**Anatomy:** horizontal line separator
**Variants:** Style 1 (inset with 16px padding), Style 2 (full-width, no padding), Style 3 (inset with 16px padding, alternate style)
**Properties:** style: 1/2/3

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Line Color: color-neutral-500 (#A09CAB), 1px stroke
Style 1: line width 343px (375px - 32px padding), 16px horizontal padding
Style 2: line width 375px (full-width), 0px horizontal padding
Style 3: line width 343px, 16px horizontal padding
Padding: 8px vertical (all styles)
Height: 16px (all styles)
Width: 375px
```

---

### View / Map Inline
**Anatomy:** map image placeholder in rounded container

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Map Container: image fill, radius-md (12px), full width minus padding
Padding: 12px vertical, 16px horizontal
Map Height: 212px
Total Height: 236px
Width: 375px
Overflow: clip (rounded corners)
```

---

### View / Space
**Anatomy:** empty spacer block
**Variants:** XS (4px), S (8px), M (16px), L (24px)
**Usage:** Use between content blocks to control vertical rhythm. Prefer M (16px) as default separation.

Component UI Specs:
```
Background: color-neutral-0 (#FFFFFF)
Height: 4px (XS) / 8px (S) / 16px (M) / 24px (L)
Width: 375px
```

---

### System / iOS / Status Bar
**Anatomy:** time, signal, battery indicators
**Usage:** Always placed at the top of every iOS screen.

Component UI Specs:
```
Height: 54px
Width: 375px
```

---

### System / iOS / Home Indicator
**Anatomy:** swipe-up bar
**Usage:** Always placed at the bottom of every iOS screen.

Component UI Specs:
```
Height: 21px
Width: 375px
```

---

### System / Android / Status Bar
**Anatomy:** time, signal, battery indicators

Component UI Specs:
```
Height: 48px
Width: 375px
```

---

### System / Android / Navigation Bar
**Anatomy:** back, home, recents

Component UI Specs:
```
Height: 24px
Width: 400px
```

---

## 10. Interaction Patterns

### Interaction Principles
- Every tap target should be at least 44×44px for comfortable mobile touch.
- Feedback should be immediate — visual response within 100ms of touch.
- Progressive disclosure: show essential content first, reveal detail on tap.

### Global Interaction Rules
- Tap targets: minimum 44×44px (bottom tab bar tabs are 48×40px — meets threshold).
- Scrollable content areas sit between fixed top bar and bottom tab bar.

### Form Interactions
- Text fields support three input styles: filled (Style 1), outlined (Style 2), underline (Style 3).
- Placeholder text uses color-neutral-500 to distinguish from entered text.
- The wireframe kit does not define focus, error, or filled states — these need to be designed during high-fidelity phase.

### Validation & Error Handling
> Not defined in wireframe kit. Define error messaging patterns, inline validation, and field-level error states during high-fidelity phase.

### Submission & Feedback States
> Not defined in wireframe kit. Define loading, success, and failure states for buttons during high-fidelity phase.

### Loading States
> Not defined in wireframe kit. Define skeleton screens, spinners, and progress indicators during high-fidelity phase.

### Empty States
> Not defined in wireframe kit. Define empty state illustrations, headlines, and CTAs during high-fidelity phase.

### Error States (System-level)
> Not defined in wireframe kit.

### Feedback Patterns
> Not defined in wireframe kit.

### Confirmation Flows
> Not defined in wireframe kit.

### Navigation Interactions
- Bottom tab bar switches between primary sections (Home, Search, Saved, Profile).
- Top navigation bar back arrow returns to the previous screen.
- Carousel views support horizontal swipe for content browsing.

### Search & Filtering Patterns
- Search bar is available in three styles for different contexts (global search, in-section filter, minimal).
- Categories Navigation Bar provides horizontal scrollable category tiles for filtering content.

### Data Interaction Patterns
- List views: tap row to navigate to detail. Multiple density options (text-only, with images, with icons, with radio buttons).
- Cards in carousel: tap to navigate to detail; horizontal swipe to browse.
- Tiles: tap tile to filter or navigate.

### Inline Editing Patterns
> Not defined in wireframe kit.

### Hover, Focus & Active States
> Not applicable for mobile touch — no hover. Focus and active states are not defined in the wireframe kit.

### Selection Patterns
- Single-select: List View Radio Buttons (Style 1 and Style 2) for option lists.
- Multi-select: Tags Group for chip-based multi-selection.

### Unsaved Changes Handling
> Not defined in wireframe kit.

### Progressive Disclosure
- Regular Text Collapsable component supports expand/collapse for long text blocks.
- List views present summary; tapping navigates to detail.

---

## 11. Navigation Patterns

### Primary Navigation
- **Bottom Tab Bar** — persistent across all primary views. 4 tabs: Home, Search, Saved, Profile.
- Three visual styles available (icon + label, icon + dot, icon only).

### Secondary Navigation
- **Top Tabs Bar** — used within sections for sub-categories (2 styles: underline, underline with subtitle).
- **Segmented Tabs Bar** — used for toggling between 2–3 mutually exclusive views.

### Navigation Behaviour
- Active tab is indicated by color-neutral-900 icon + label (Style 1), or a 4px dot indicator (Style 2).
- Inactive tabs use color-neutral-500.
- Top navigation bar provides back navigation and contextual actions (share, bookmark, more).

### Contextual Navigation
- **Categories Navigation Bar** — horizontal scrollable category tiles/icons below search, acting as filters.
- **Breadcrumbs** — not defined in wireframe kit.

### Search as Navigation
- Global search bar available in 3 styles, always placed below the top navigation bar.
- Search icon is 24px, left-aligned within the search container.

### Navigation Feedback
| State    | Style                                                   |
|----------|---------------------------------------------------------|
| Active   | Icon + label in color-neutral-900 (#1C1B1F)            |
| Inactive | Icon + label in color-neutral-500 (#A09CAB)            |
| Dot      | 4px filled circle in color-neutral-900 (Style 2 only)  |

### Navigation Rules
- Bottom tab bar is always visible on primary screens — never hidden.
- Detail pages replace the bottom tab bar with contextual actions in the top bar.
- Tool Bar provides additional action icons for in-context operations (3 styles available).

---

## 12. Accessibility Standards

### Contrast Rules
- Primary text (#1C1B1F) on white (#FFFFFF) background: contrast ratio ~15.4:1 — exceeds WCAG AAA.
- Placeholder text (#A09CAB) on white (#FFFFFF) background: contrast ratio ~3.0:1 — meets WCAG AA for large text only. Needs review for small placeholder text in high-fidelity phase.
- Placeholder text (#A09CAB) on light fill (#EFF1F5) background: contrast ratio ~2.3:1 — **fails WCAG AA**. Must be addressed during high-fidelity phase with darker placeholder or stronger fill contrast.

### Keyboard Navigation
> Mobile-first kit — keyboard navigation is secondary. Ensure all interactive elements are accessible via assistive technology and screen readers.

### Focus States
> Not defined in the wireframe kit. Define visible focus indicators for all interactive elements during high-fidelity phase. Recommend 2px outline using the primary color with 2px offset.

### Screen Reader Considerations
- All icons should have descriptive labels (the kit uses Material icons with semantic names: home, search, favorite_border, person_2, share, bookmark_border, more_horiz).
- Tab bar items should announce their label + state (e.g., "Home, selected, tab 1 of 4").
- Form fields must have associated labels — the wireframe kit uses placeholder text only; add explicit labels or aria-labels during implementation.
- Image placeholders in hero views and carousels need descriptive alt text.
