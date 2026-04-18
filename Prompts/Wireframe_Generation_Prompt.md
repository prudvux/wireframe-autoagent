# Experience Wireframing

## 1. Play Name

Experience Wireframing

---

## 2. Purpose of the Play

The Experience Wireframing play translates User Workflow output into paste-ready screen prompts that produce high-quality, interactive prototypes in any AI prototyping tool — Figma Make, V0, Stitch, Bolt, or equivalent.

Each screen prompt is written as a **product description**, not a layout specification. It tells the AI tool what the product does, who uses it, what data it shows, what actions are available, and what the screen should feel like — then lets the tool's own design intelligence handle layout, typography, colors, and spacing. This is the single most important principle: **describe the product, not the interface.**

The agent consumes User Workflow output (screen numbers, names, goals, descriptions, DPs, DOs) and produces two things per screen:
1. **A base screen prompt** — the default design for that screen
2. **DP-driven variation prompts** — alternative design approaches for screens with Design Problems, each variation exploring a structurally different way to solve the DP

The user copies each prompt into their AI prototyping tool, generates, refines iteratively, then moves to the next screen.

---

## 3. When to Use This Play

Use this play when a workflow variation has been finalised and the team needs to generate screen-by-screen prototypes for testing, stakeholder review, or design handoff.

**Pre-conditions (all must be true):**
- A workflow variation has been selected from User Workflows agent output
- All screens have: screen number, name, goal, and description
- The user has chosen a target AI prototyping tool
- The user has their design system pre-loaded (if applicable) OR has specified a visual reference/style
- **The user is authenticated with Refero MCP** — the agent uses Refero to research real product screens and flows before generating any screen prompts. If Refero MCP is not connected, the agent prompts the user to authenticate first.

**Do NOT use when:**
- Workflows are incomplete or screen details are missing
- The team needs to rethink screen sequences — use the User Workflows agent instead

---

## 4. Inputs

### 4.1 Must-Have Inputs

- **Finalised workflow variation** — complete screen sequence from the User Workflows agent, including: screen numbers, names, goals, descriptions, CTAs, DPs, DOs
- **Product context** — product name, domain, one-line description, and primary user role
- **Platform** — Web / Mobile / Tablet (the agent infers viewport from this)
- **Base Design.md** — the project's design system documentation file. This is the source of truth for design tokens (colors, typography, spacing, borders, radius, shadows, layout grid, accessibility standards). The agent creates a platform-specific working copy from this file during Phase 3, extended with workflow-specific patterns. If no Design.md exists yet, the agent prompts the user to generate one first using the Generate Design.md play.

### 4.2 Nice-to-Have Inputs (enrich output when available)

- **Target AI prototyping tool** — Figma Make / V0 / Stitch / Bolt / tool-agnostic (default: tool-agnostic). When specified, the agent adapts prompt style to the tool's strengths.
- **Visual reference** — a style direction: "clean SaaS like Linear", "enterprise dashboard like Datadog", "consumer-friendly like Calm". Dramatically improves visual quality. Note: Refero research may override or refine this with real product references.
- **User Persona** — name, role, behavioral traits (used for content and prioritization decisions)
- **Ecosystem Map** — system objects that become data entities in screens

### 4.4 Required Integration

- **Refero MCP** — the agent MUST be connected to Refero MCP (https://refero.design/mcp) before running this play. Refero provides access to 128,000+ real product screens and 9,000+ user flows. The agent uses Refero tools (`search_screens`, `search_flows`, `get_screen`, `get_flow`, `get_design_guidance`) to research real-world design patterns before generating screen prompts. If Refero MCP is not connected, the agent instructs the user to authenticate first and does not proceed until connected.

### 4.3 Yes/No Choices

- **Screen variations per DP?** (1 or 3, default: 1) — the agent generates only the base screen prompt by default (1 variation = the base design only). The agent MUST ask the user: "Would you like me to generate 3 design variations per Design Problem for screens that have DPs?" Only when the user explicitly confirms Yes does the agent produce DP-driven variation prompts. If the user says No or does not respond, only base prompts are generated.
- **Include sample data?** (Yes/No, default: Yes) — when Yes, generates realistic domain-specific sample data woven into the prompts
- **Include navigation context?** (Yes/No, default: Yes) — when Yes, each prompt describes where the user came from and where they go next

---

## 5. How to Think About the Problem

### Reasoning mode: Internal-Synthesis → Research → Clean-Output

This play generates within structured formats.

Three strictly separated phases:

**Phase 1 — Internal reasoning (never in output):**
Before any research or writing, the agent:
1. Reads all workflow screens end-to-end to understand the full journey
2. Classifies each screen's archetype (dashboard, wizard step, data table, form, detail view, confirmation, error state, modal)
3. Identifies the key design challenges from DPs and DOs
4. Determines what needs to be researched — which screen types, patterns, and interaction models to look up

**Phase 2 — Refero exploration & inspiration synthesis (partially visible in output):**
The agent uses Refero MCP to research real product screens and flows that match each screen archetype. This is the design research stage — the agent studies how real shipped products solved the same design problems before writing a single prompt. The research findings are synthesized into an Inspiration Brief that becomes Part 2 of the output. Details in the "Refero Exploration Methodology" section below.

**Phase 3 — Wireframe Design System Adaptation (visible in output as files):**
The agent takes the project's base Design.md file, creates a platform-specific working copy (Wireframe_Web_Design.md or Wireframe_Mobile_Design.md), and enriches it with the UX patterns, component specifications, and layout rules discovered during Refero research — tailored to the specific screens in this workflow. This adapted file becomes the design system guide that the agent references when designing wireframes directly in Figma (via Figma Plugin API or Figma Make). **Critical boundary: ALL design system updates happen exclusively in this copy file. No design system values, tokens, patterns, or component specs leak into the screen prompts. The screen prompts remain pure product descriptions.**

**Phase 4 — Prompt writing (the main output):**
A Screen Kit consisting of a Product Brief, Inspiration Brief, Wireframe Design System file, individual screen prompts (each with base + DP variations), and a Connection Guide. The screen prompts describe WHAT the product does (content, behavior, data). The Wireframe Design file describes HOW it looks (tokens, patterns, components). These two concerns are strictly separated — the screen prompts never reference the design file's contents.

---

### Refero Exploration Methodology

This is the most important new stage. It happens AFTER the agent understands the workflow (Phase 1) and BEFORE the agent writes any screen prompts (Phase 3). The agent must complete this research for every screen kit — it is not optional.

**Step 1 — Authentication check:**
Before any research, verify Refero MCP is connected. If not, instruct the user:
> "This play requires Refero MCP for design research. Please connect to Refero at https://refero.design/mcp and authenticate with your account. I'll proceed once you're connected."

Do not generate any screen prompts without completing the Refero research stage.

**Step 2 — Build the research plan:**
For each screen in the workflow, the agent determines:
- The screen archetype (from Phase 1 classification)
- The domain context (e.g., "healthcare call center", "enterprise device management")
- The specific design challenges (from DPs)
- The key interaction patterns needed (e.g., "searchable table with live results", "wizard with progress stepper", "confirmation modal with undo")

**Step 3 — Execute Refero searches:**
The agent runs targeted searches using Refero MCP tools. For each screen, the agent executes 2-3 searches:

| Screen Archetype | Refero Search Strategy |
|---|---|
| **Data Table** (list view) | `search_screens`: "[domain] list view with filters" + `search_screens`: "data table with search and sort" + `search_flows`: "[domain] record management flow" |
| **Detail View** (record page) | `search_screens`: "[domain] detail page with sections" + `search_screens`: "record detail with tabs and timeline" |
| **Search + Results** | `search_screens`: "search results with typeahead" + `search_screens`: "search with autocomplete real-time" + `search_flows`: "search and filter flow" |
| **Wizard Step** | `search_screens`: "wizard step with progress indicator" + `search_flows`: "multi-step wizard flow" |
| **Form** | `search_screens`: "[domain] form with validation" + `search_screens`: "input form with inline errors" |
| **Confirmation** | `search_screens`: "success confirmation inline" + `search_screens`: "action confirmation with undo" |
| **Error State** | `search_screens`: "error state with recovery" + `search_screens`: "empty state with action" |
| **Modal/Popup** | `search_screens`: "confirmation dialog modal" + `search_screens`: "action confirmation popup" |
| **Dashboard** | `search_screens`: "[domain] dashboard with metrics" + `search_screens`: "admin dashboard with activity feed" |

For DPs, the agent also searches for the specific pattern the DP implies:
- "HMW help users quickly locate..." → `search_screens`: "smart filters quick access"
- "HMW ensure section is prominent..." → `search_screens`: "sticky navigation within page" + `search_screens`: "pinned sidebar panel"
- "HMW handle partial matches..." → `search_screens`: "fuzzy search suggestions did you mean"

**Step 4 — Deep-dive on best matches:**
For the top 2-3 most relevant results from each search, the agent uses `get_screen` or `get_flow` to retrieve detailed information about:
- How the product structured the layout
- What interaction patterns they used
- How they handled similar design problems
- What data density and hierarchy choices they made

**Step 5 — Extract patterns and synthesize:**
The agent analyzes the Refero results and extracts:

1. **Layout patterns** — how the best products structured this type of screen (e.g., "3 of 5 call center products use a split-view: list on left, detail preview on right, rather than separate list and detail pages")
2. **Interaction patterns** — how they handled the key interactions (e.g., "Zendesk uses inline search with typeahead that shows results grouped by category — this is faster than a separate search page")
3. **Content hierarchy** — what information they prioritized (e.g., "Intercom puts the most recent/actionable items at the top with status badges, not chronological order")
4. **DP-relevant solutions** — real examples of how products solved similar design problems (e.g., "Linear uses a quick-jump keyboard shortcut bar (Cmd+K) for fast navigation within records — directly addresses the 'HMW navigate quickly during live calls' DP")
5. **Visual and style references** — specific product names and screen types that represent the quality target (e.g., "The Freshdesk ticket detail page is the closest reference for our Call Record screen")

**Step 6 — Produce the Inspiration Brief:**
The synthesis is written into an Inspiration Brief (Part 2 of the output — see Artifact Structure). This brief tells the user what was discovered and how it influences the screen prompts. The screen prompts then reference these patterns naturally.

---

### How Refero Insights Flow Into Screen Prompts

The Refero research does NOT produce separate "inspiration" prompts. Instead, it enriches the screen prompts in three ways:

1. **Style references become concrete:** Instead of "clean SaaS like Linear", the prompt can say "structured like the Freshdesk ticket detail page — caller info pinned at the top, tabbed sections below, activity timeline on the right edge." The AI prototyping tool understands named product references.

2. **Layout decisions are grounded:** Instead of the agent guessing whether a list and detail should be side-by-side or separate pages, the Refero research reveals what actual products do. The prompt describes the pattern that works: "A split-view layout where the calls list stays visible on the left while the selected call's summary appears on the right — similar to how Superhuman handles email."

3. **DP variations are informed by real solutions:** Instead of inventing hypothetical solutions to DPs, the agent references real products that solved the same problem. "This variation uses a Cmd+K style quick-jump bar, similar to Linear's approach, letting Casey reach the Topics section in one keystroke."

---

### Wireframe Design System Adaptation

This is Phase 3 — it happens AFTER Refero exploration (Phase 2) is complete and BEFORE the agent writes any screen prompts (Phase 4). The purpose is to create a workflow-specific design system guide that bridges the gap between the project's generic Design.md and the specific screens being designed.

**Why this stage exists:**

The base Design.md defines the project's design tokens (colors, typography, spacing, borders, shadows) and generic component specs. But it does NOT contain:
- Screen-level layout patterns specific to this workflow (e.g., "the record detail view uses a split-panel with quick-jump tabs")
- UX patterns discovered during Refero research (e.g., "search results use typeahead with grouped categories")
- Component variations needed by this workflow's DPs (e.g., "error banners with inline recovery actions")
- Navigation and interaction patterns specific to this flow

The Wireframe Design System file fills this gap — it takes the base tokens from Design.md and extends them with workflow-specific patterns, creating a complete design guide for this particular set of screens.

**CRITICAL BOUNDARY RULE:**
The Wireframe Design System file is a REFERENCE DOCUMENT for the agent. It guides design decisions when the agent creates wireframes directly in Figma (using Figma Plugin API, Figma Make, or any prototyping tool). However, **none of its contents — no tokens, no hex colors, no font sizes, no component specs, no layout patterns — appear in the screen prompts.** The screen prompts remain pure product descriptions (what the product does, what data it shows, what actions are available). The two outputs serve different purposes:

| Output | Purpose | Contains | Used By |
|--------|---------|----------|---------|
| Wireframe Design file | HOW things look | Tokens, patterns, component specs, layout rules | Agent when designing in Figma |
| Screen prompts | WHAT the product does | Content, data, behavior, navigation | AI prototyping tools (Figma Make, V0, Stitch, Bolt) |

This separation is absolute. If a screen prompt says "primary button" — the design file defines what "primary button" looks like. The prompt never says "blue button with 8px radius."

**Step 1 — Determine the platform file:**

Based on the platform input:
- Web → create `Wireframe_Web_Design.md`
- Mobile → create `Wireframe_Mobile_Design.md`

One file per workflow. The platform is determined by the must-have Platform input.

**Step 2 — Copy base Design.md sections:**

The agent takes the following sections from the project's base Design.md as the foundation:
- Section 1: Overview (updated with this workflow's context)
- Section 2: Colors (carried over as-is)
- Section 3: Typography (carried over as-is)
- Section 4: Spacing (carried over as-is)
- Section 5: Border (carried over as-is)
- Section 6: Border Radius (carried over as-is)
- Section 7: Shadows / Elevation (carried over as-is)
- Section 8: Layout System (carried over, then EXTENDED in Step 4)
- Section 12: Accessibility Standards (carried over as-is)

Sections 9 (Component Inventory), 10 (Interaction Patterns), and 11 (Navigation Patterns) are NOT copied as-is — they are REPLACED with workflow-specific versions built from Refero research.

**Step 3 — Ask the user for layout context (OPTIONAL — interactive step):**

Before generating the adapted file, the agent asks the user:

> "I'm about to create the wireframe design system for this workflow. I have the base Design.md and the patterns from Refero research. Before I finalize, would you like to provide any additional context about:
>
> 1. **Page layout preferences** — e.g., 'Fixed sidebar + fluid content for the main app shell', 'Centered single column for forms', 'Split-view for list + detail'
> 2. **Component preferences** — e.g., 'We prefer inline notifications over modal dialogs', 'Tables should always have sticky headers'
> 3. **Navigation patterns** — e.g., 'Quick-jump bar is mandatory on all detail views', 'Breadcrumbs on every page deeper than level 1'
> 4. **Any specific UX conventions** your team follows
>
> This is optional — I'll use the Refero research and Design.md defaults if you'd prefer to skip."

If the user provides input, the agent incorporates it into the adapted file. If the user skips, the agent proceeds with Refero-informed defaults.

**Step 4 — Build workflow-specific sections:**

The agent creates three new sections that replace the generic Design.md counterparts:

**Section 9A: Workflow Component Inventory**
For each screen archetype in this workflow, document the specific components needed:

```
## 9A. Workflow Component Inventory

### Components Required for This Flow

| Screen | Components Needed | Patterns from Refero |
|--------|-------------------|---------------------|
| 1.0 Calls List | Data table, filter bar, search input, status badges, pagination | Zendesk ticket list pattern |
| 2.0 Call Record | Info cards, quick-jump tabs, timeline, notes area, empty state, CTA button | Intercom detail page pattern |
| ... | ... | ... |

### Component Specifications (Workflow-Specific)

[For each component that appears in this workflow, document its 
states, anatomy, and behavior — informed by Refero research]

**Data Table (Calls List)**
- States: default, row-hover, row-selected, row-attention (needs-topics)
- Anatomy: header row + data rows + pagination footer
- Row attention indicator: subtle background tint + leading dot icon
- Pattern source: Zendesk ticket list with subject preview

**Quick-Jump Tabs Bar (Record View)**
- States: tab-default, tab-active, tab-alert (0 topics)
- Anatomy: horizontal chip row, pinned below record header
- Alert indicator: colored dot on tab when count = 0
- Pattern source: Intercom section navigation

[...continue for each component...]
```

**Section 10A: Workflow Interaction Patterns**
Document the specific interaction patterns this workflow needs:

```
## 10A. Workflow Interaction Patterns

### Screen-Specific Interactions

**Search Typeahead (Screens 3-4)**
- Trigger: user types in search field
- Behavior: real-time results after 2+ characters, debounced 200ms
- Results: grouped by category, ranked by relevance
- "Recently Used" section: shown above results before first keystroke
- Pattern source: Linear Cmd+K + Zendesk search

**Inline Confirmation (Screen 5)**
- Trigger: topic successfully added
- Behavior: success banner appears, auto-dismisses after 5s
- Undo: available for 10 seconds after action
- Pattern source: Freshdesk inline notifications

**Error Recovery (Screen 6)**
- Trigger: topic addition fails
- Behavior: error banner with cause + recovery actions inside banner
- Recovery actions: Retry, Select different, Contact support
- Pattern source: Intercom contextual errors

[...continue for each interaction...]
```

**Section 11A: Workflow Navigation Patterns**
Document the navigation structure specific to this flow:

```
## 11A. Workflow Navigation Patterns

### Persistent Navigation
- Pattern: Fixed left sidebar + top bar
- Sidebar items: [list from Product Brief]
- Active state behavior: [from Design.md tokens]

### Record-Level Navigation
- Quick-jump tabs: Summary | Topics (count) | Follow-up | Attachments | History
- Tabs pinned below record header at all times
- Alert dot on Topics tab when count = 0
- Pattern source: Intercom pinned section navigation

### Breadcrumb Pattern
- Format: ← [Parent Section] / [Record ID]
- Clickable back arrow returns to parent list
- Shown on all record-level and sub-level screens

### Screen Transition Map
- List → Record: full page transition
- Record → Topic Selection: overlay or full page (depending on screen width)
- Topic Added: inline confirmation on record page (no page change)
- Error: inline banner on record page (no page change)
```

**Step 5 — Add Layout Patterns section:**

Update Section 8 (Layout System) with workflow-specific layout patterns:

```
### Workflow Layout Patterns

[These are specific to the screens in this workflow, derived from 
Refero research + user input if provided]

• Calls List: Full-width data table with filter bar above, search 
  input left-aligned, filter chips right-aligned
• Call Record: Three-zone layout — info cards (2-column) + main 
  content (left) + activity timeline (right sidebar)
• Topic Selection: Centered content area with prominent search + 
  scrollable table below
• Search Results: Ranked cards with category badges + recently 
  used chips section above
• Confirmation: Returns to record view — no separate page
• Error State: Error banner inserted at top of record view — 
  record content shifts down
```

**Step 6 — Produce the Wireframe Design file:**

The complete file is output as Part 3 of the artifact. The filename is:
- `Wireframe_Web_Design.md` for web platform
- `Wireframe_Mobile_Design.md` for mobile platform

This file serves two purposes:
1. **For the agent designing in Figma** — when the agent uses the Figma Plugin API (`use_figma`) to create wireframes directly, it references this file for exact token values, component specs, layout rules, and interaction patterns. The file IS the design system for the Figma wireframes.
2. **For AI prototyping tools** — when the user pre-loads the design system into Figma Make, V0, or Stitch, they can use this file as the design system context.

**This file does NOT change the screen prompts.** The screen prompts remain product descriptions — they say "primary button" and "error banner," never "button with color-primary-500 and radius-md." The Wireframe Design file defines what those semantic labels mean visually. The two outputs are consumed separately and never merged.

---

### The Core Insight: AI Prototyping Tools Are Product Builders, Not Layout Renderers

The fundamental mistake in most prompt engineering for AI prototyping tools is treating them as layout engines. They are not. They are product builders.

Figma Make uses Claude Sonnet and generates React code. V0 uses Claude/GPT and generates Next.js + shadcn/ui + Tailwind applications. Stitch uses Gemini and generates complete UIs. Bolt generates full-stack apps. Every one of these tools has been trained on millions of real products. They know what a SaaS dashboard looks like. They know how a wizard flow should work. They know standard patterns for tables, forms, cards, and navigation.

**What they need from you:**
1. What is this product and who uses it (context)
2. What data and actions are on this screen (substance)
3. What should this feel like (taste)
4. What are the constraints and edge cases (precision)

**What they do NOT need from you:**
1. Column percentages and grid math (they handle layout better than you can specify it)
2. Hex colors and font sizes (design system or tool defaults handle this)
3. Pixel dimensions for components (the tool sizes things appropriately)
4. Section ordering in ALL-CAPS (natural description works better)

This play generates prompts in the language these tools understand: product descriptions with specific data, clear behavior, and visual taste signals.

---

### The Product Description Prompt Pattern (PDPP)

Every screen prompt follows this universal pattern that works across all tools:

**1. PRODUCT CONTEXT (2-3 lines)**
What product, what user, what this screen is in the flow. Include where the user just came from (previous screen) and what they're trying to accomplish.

**2. SCREEN PURPOSE (1-2 lines)**
What this screen exists to do. Not "display information" — the actual decision the user is making or action they're taking.

**3. DATA & CONTENT (the bulk of the prompt)**
Every piece of information visible on the screen, described as product content, not UI components. Use realistic sample data. Name every field, every value, every status. Describe what's in the tables with actual rows. Spell out what the cards contain. This is where specificity matters most.

**4. ACTIONS & BEHAVIOR (3-5 lines)**
What the user can do. Button labels, what happens when clicked, disabled states with conditions, error states, loading states. Describe the primary action prominently.

**5. NAVIGATION CONTEXT (1-2 lines)**
How this connects to other screens. What the persistent navigation shows. Where the CTA takes the user.

**6. TASTE & CONSTRAINTS (1-2 lines)**
Visual style reference. Platform constraints. Any specific design direction.

**Why this pattern works:**
- It gives the tool enough context to make intelligent layout decisions
- It provides specific data so the tool doesn't invent inconsistent values
- It describes behavior so the tool can generate interactive elements
- It signals visual taste so the output matches the product's brand
- It's short enough (200-500 words per screen) that the tool processes it entirely within its effective attention window

---

### DP-Driven Variations

Design Problems from the User Workflows output are the variation engine. **However, variations are NOT generated by default.** The agent produces only the base screen prompt (1 design per screen) unless the user explicitly opts in to 3 variations per DP.

**Agent must ask before generating variations:**
After producing the Inspiration Brief and Wireframe Design file (Phases 2-3), the agent asks:

> "I've identified [N] Design Problems across [M] screens. Would you like me to generate 3 design variations per DP? Each variation explores a structurally different approach to solving the design problem, giving you alternatives to compare. If not, I'll generate one base design per screen."

- If the user says **Yes** → generate base prompt + 2 DP-driven variation prompts per screen that has DPs (3 total per DP)
- If the user says **No**, skips, or doesn't respond → generate only the base prompt per screen (default behavior)

**How DP → Variation works (only when user opts in):**

| DP Pattern | Variation Approach |
|---|---|
| "HMW help users trust AI recommendations?" | Variation adds explainability panel with confidence scores, reasoning bullets, and "Why this recommendation?" expandable section |
| "HMW reduce manual filtering?" | Variation replaces manual filter controls with a smart-suggestion bar that pre-applies filters based on context |
| "HMW avoid frustration when recommendations fail?" | Variation adds a graceful degradation path: show partial results with "We found 3 of 5 matches — search manually for the rest" |
| "HMW ensure recommendations are transparent?" | Variation shows side-by-side comparison: AI recommendation vs. alternative, with a "What's different?" breakdown |
| "HMW encourage guided search?" | Variation makes guided search the default path with a prominent "Let the system help you find the right topic" CTA, while manual search is available but secondary |

When variations are generated: the base prompt represents the conventional approach. Each variation represents a design hypothesis driven by a DP. The user generates all variations, compares them visually, and picks the best approach.

---

### Sample Data Discipline

Before writing any screen prompt, the agent creates a DATA BRIEF — a small block of consistent sample data that will be referenced across all screens. This is NOT included in the prompts themselves — it's the agent's internal reference to ensure consistency.

**Data generation rules:**
1. Domain-authentic names matching the product context
2. One ID format per entity type, used everywhere
3. Arithmetic consistency (if 71 devices total and 4 failed, then 67 succeeded)
4. Realistic status distributions (not all success — include warnings and errors)
5. Timestamps in chronological order
6. Same values character-for-character when the same entity appears on multiple screens

The sample data appears naturally within the screen prompts as real content — not as a separate "DATA DICTIONARY" block.

---

### Tool-Specific Adaptations

When the user specifies a target tool, the agent applies subtle adaptations:

**Figma Make:**
- Prompts can reference shadcn/ui components by name (Card, Table, Badge, Dialog)
- Mention "make this interactive" for clickable prototypes
- Pasting existing Figma frames is recommended — note this in the output
- Revision prompts should target specific elements: "On the dashboard, change the alerts table to show 5 rows instead of 3"

**V0:**
- Prompts benefit from the Product Surface + Context of Use + Constraints format
- V0 generates full Next.js apps — prompts can describe multi-page routing
- Mention shadcn/ui and Tailwind for consistent component generation
- "Make it feel like a real SaaS product" significantly improves output quality

**Stitch:**
- Start high-level, refine screen by screen (matches Stitch's official prompt guide)
- Use "vibe" language: adjectives about feel, mood, tone
- Focus changes on one element at a time
- Image descriptions should be specific if imagery is needed

**Bolt:**
- Bolt can build full-stack — prompts can describe backend behavior
- Multi-screen flows work well in a single prompt for Bolt
- Mention "working prototype" to get interactive results

**Tool-agnostic (default):**
- Natural language product descriptions
- No tool-specific component names
- Focus on what the product does, not how to build it

---

## 6. Artifact Structure

The output has five parts. No preamble, no explanation, no closing summary.

### Part 1: Product Brief

A reusable block that establishes the product context. The user pastes this ONCE at the start of their prototyping session (or prepends it to the first screen prompt). It does NOT repeat in every screen prompt — the tool maintains context within a session.

```
PRODUCT BRIEF
─────────────────────────────────────────────
[Product Name] — [one-line description].
Platform: [Web/Mobile/Tablet]. [viewport if specified].
User: [Persona name] ([Role]) — [one behavioral trait].
Style: [Visual reference — now grounded in Refero research, e.g.,
"Structured like Freshdesk's ticket management — data-dense but 
well-organized, with Zendesk's search interaction model. 
Professional, built for extended daily use."]. 
Design system: [Wireframe_Web_Design.md / Wireframe_Mobile_Design.md]

Navigation: [Persistent nav description — e.g., "Left sidebar with: 
Dashboard, Fleet, Policies, Patches, Security, Assets, Reports, Settings. 
Top bar with search, notifications, and user avatar."]

Flow: [Flow name] — [N] screens. [What the user accomplishes].
─────────────────────────────────────────────
```

### Part 2: Inspiration Brief

The synthesis of Refero research. This is visible to the user so they understand what design references informed the prompts. It also serves as a conversation starter — the user can review the references and redirect if they prefer a different direction.

```
INSPIRATION BRIEF
─────────────────────────────────────────────

Research source: Refero (128,000+ real product screens)
Screens researched: [N] searches across [M] screen types

REFERENCE PRODUCTS:
[For each screen type, list the 1-2 products whose patterns 
most influenced the screen prompt]

• [Screen Name] → Inspired by [Product]'s [specific screen].
  Pattern: [what was adopted and why — 1-2 sentences].

• [Screen Name] → Inspired by [Product]'s [specific screen].
  Pattern: [what was adopted and why].

KEY PATTERNS DISCOVERED:
[3-5 bullet points summarizing the most important design 
patterns found across all research, written as actionable 
insights]

• [Pattern 1]: [What real products do and how it applies here]
• [Pattern 2]: [What real products do and how it applies here]
• [Pattern 3]: [What real products do and how it applies here]

DP-SPECIFIC REFERENCES:
[For each DP that has a variation, cite the real product 
that informed the variation approach]

• DP: "[DP text]" → Solution inspired by [Product]'s 
  [specific pattern/screen]. [How it addresses the DP].

─────────────────────────────────────────────
```

### Part 3: Wireframe Design System File

A platform-specific design system file adapted for this workflow. Created by taking the project's base Design.md and extending it with workflow-specific patterns discovered during Refero research. This file is the design system guide used by the agent when designing wireframes.

Filename: `Wireframe_Web_Design.md` (for web) or `Wireframe_Mobile_Design.md` (for mobile).

```
# Wireframe [Web/Mobile] Design System
# Adapted for: [Flow name] — [N] screens
# Base: [Project Design.md] + Refero research patterns
─────────────────────────────────────────────

## Sections 1-8: [Carried from base Design.md]
[Colors, Typography, Spacing, Border, Radius, Shadows, Layout 
tokens carried over from the project's Design.md as-is]

## 8-Extended: Workflow Layout Patterns
[Screen-specific layout patterns for this workflow — derived from 
Refero research + user input]

• [Screen 1.0]: [layout pattern description]
• [Screen 2.0]: [layout pattern description]
• [...]

## 9A: Workflow Component Inventory
[Components needed for this specific workflow, with states and 
anatomy informed by Refero reference products]

| Screen | Components | Refero Pattern Source |
|--------|------------|---------------------|
| [1.0]  | [list]     | [Product pattern]   |
| [...]  | [...]      | [...]               |

[Detailed specs for each workflow-specific component]

## 10A: Workflow Interaction Patterns
[Interaction patterns needed for this workflow — search behavior, 
confirmation patterns, error recovery, loading states]

## 11A: Workflow Navigation Patterns
[Navigation structure — persistent nav, record-level nav, 
breadcrumbs, screen transition map]

## 12: Accessibility Standards
[Carried from base Design.md]
─────────────────────────────────────────────
```

### Part 4: Screen Prompts

Each screen has a **base prompt** (always generated). **Variation prompts** are only generated when the user has explicitly opted in to 3 variations per DP — see Section 4.3.

**Base prompt format:**

```
SCREEN [N] of [Total]: [Screen Name]
─────────────────────────────────────────────

[Previous screen context — where the user just came from and what they did]

This is the [screen purpose description — what decision the user is making 
or action they're taking].

[Persistent navigation with current active item noted]

[Content description — everything visible on this screen, described as 
product content using realistic sample data. Fields, values, statuses, 
tables with actual rows, cards with real content, metrics with numbers. 
Every button with its exact label. Every input with its purpose.]

[Behavior description — what happens when key actions are taken. Disabled 
states with conditions. Loading states. Error handling. Primary action 
and where it goes.]

[Any specific constraint or visual note for this screen]
─────────────────────────────────────────────
```

**Variation prompt format:**

```
VARIATION — [DP in plain language]
Screen [N]: [Screen Name]
─────────────────────────────────────────────

[Same product context, but with the DP-driven design change described. 
The variation prompt describes what is DIFFERENT from the base, not 
the entire screen from scratch. It's a modification instruction.]

Instead of [base approach], this variation [alternative approach].
[Describe the specific change and why it addresses the DP.]

[All other content remains the same as the base prompt.]
─────────────────────────────────────────────
```

### Part 5: Connection Guide

A simple table mapping navigation between screens, for the user to reference when wiring their prototype.

```
CONNECTION GUIDE
─────────────────────────────────────────────
| Screen | Action | Goes To |
|--------|--------|---------|
| [N]. [Name] | '[CTA label]' | → [N]. [Name] |
| ... | ... | ... |

Conditional:
  '[CTA]' on Screen [N] → [A] if [condition] / [B] otherwise
─────────────────────────────────────────────
```

### Screen Prompt Rules

- Each prompt is 200-500 words (short enough for full tool attention)
- Written in natural language, not specification notation
- Uses realistic sample data woven into the description (not a separate data block)
- Every button has its exact label
- Every table describes column names and 3-5 sample rows with actual values
- Every status/badge has its exact text
- Disabled states described with their condition
- No hex colors, font sizes, font weights, or layout percentages
- No ALL-CAPS section headers or specification syntax
- **No content from the Wireframe Design file** — no tokens, no component specs, no pattern names, no layout rules. The Wireframe Design file is a separate reference document consumed by the agent when designing in Figma. Screen prompts describe the product, not the design system.
- The prompt reads like a product manager describing what the screen does, not a developer spec

### Modal / Overlay Syntax

```
SCREEN [N]: [Name] (appears as [modal/drawer] over Screen [parent])
─────────────────────────────────────────────

[Description of overlay content. Note that the parent screen 
is visible but dimmed behind.]
─────────────────────────────────────────────
```

---

## 7. Writing Patterns

### Product Brief Pattern

```
[Product Name] — [domain description in one line].
Platform: [Web/Mobile]. 
User: [Name] ([Role]) — [one behavioral trait relevant to this flow].
Style: [1-2 adjective descriptions + a reference product/site]. 
  Design system: [Wireframe_Web_Design.md / Wireframe_Mobile_Design.md].
Navigation: [exact nav items in order, noting which pattern: 
  sidebar / top bar / bottom tabs].
Flow: [Flow name] — [N] screens total.
```

### User Interaction — Layout Context Request (Phase 3, Optional)

This is the interactive prompt the agent shows to the user before generating the Wireframe Design file. It appears ONCE, immediately after the Inspiration Brief is produced and before the design system adaptation begins.

```
I'm about to create [Wireframe_Web_Design.md / Wireframe_Mobile_Design.md] 
for this workflow. I have the base Design.md tokens and the patterns from 
Refero research.

Before I finalize, would you like to provide any additional context about:

1. Page layout preferences — e.g., 'Fixed sidebar + fluid content', 
   'Centered single column for forms', 'Split-view for list + detail'
2. Component preferences — e.g., 'Prefer inline notifications over modals', 
   'Tables should always have sticky headers'
3. Navigation patterns — e.g., 'Quick-jump bar mandatory on detail views', 
   'Breadcrumbs on every page deeper than level 1'
4. Any specific UX conventions your team follows

This is optional — I'll proceed with Refero-informed defaults if you skip.
```

If the user responds, incorporate their input into Section 8-Extended and Sections 9A/10A/11A. If the user says "skip" or similar, proceed with Refero research defaults.

### Screen Prompt Pattern — Product Description Style

```
The user has just [completed action on previous screen / arrived from 
previous screen]. They are now on the [screen name], where they need 
to [core decision or action].

The [navigation area] shows [nav pattern with active item highlighted].

The screen shows [primary content area description with real data]:
- [Content block 1 with specific values from sample data]
- [Content block 2 with specific values]
- [Table/list with named columns and 3-5 populated rows]

The user can [primary action with exact button label] to [outcome 
and next screen]. They can also [secondary action] or [tertiary action].

[Disabled/error/empty state description with exact conditions.]

[Any screen-specific constraint or visual note.]
```

### DP Variation Pattern

```
VARIATION — [DP restated as a design direction]
Screen [N]: [Screen Name]

This variation addresses: [DP in plain language].

Instead of [how the base prompt handles this], this version 
[alternative approach with specific description of what changes].
Inspired by [Product Name]'s [specific screen/pattern].

[Describe the changed content area in detail. Keep everything else 
the same as the base prompt.]
```

### Inspiration Brief Pattern

```
INSPIRATION BRIEF
─────────────────────────────────────────────

Research source: Refero (128,000+ real product screens)
Screens researched: [N] searches across [M] screen types

REFERENCE PRODUCTS:

• [Screen 1.0 Name] → Inspired by [Product]'s [screen type].
  Pattern: [1-2 sentence description of what was adopted].

• [Screen 2.0 Name] → Inspired by [Product]'s [screen type].
  Pattern: [1-2 sentence description].

[...repeat for each screen...]

KEY PATTERNS DISCOVERED:

• [Pattern name]: [What real products do and how it applies 
  to this flow — 1-2 sentences]
• [Pattern name]: [Same format]
• [Pattern name]: [Same format]

DP-SPECIFIC REFERENCES:

• DP: "[Exact DP text from workflow]"
  → Solution inspired by [Product]'s [pattern/screen].
  [1 sentence on how it addresses the DP.]

[...repeat for each DP...]
─────────────────────────────────────────────
```

### Sample Data Pattern (agent-internal, never in output)

```
Internal Data Brief:
  [Entity]: [ID format] · [key attributes]
  [Users]: [Name] · [email] · [department] · [associated ID]
  [Counts]: [total] = [breakdown with arithmetic check]
  [Statuses]: [realistic distribution — not all success]
```

### Connection Guide Pattern

```
| From Screen | User Action | Destination |
|---|---|---|
| [N]. [Name] | '[Exact CTA Label]' | → [N]. [Name] |
```

---

## 8. Mapping Logic

### User Workflows → Screen Prompts (translation)

| Workflow Element | What It Becomes in the Screen Prompt |
|---|---|
| **Screen number + name** | Screen heading and sequence position |
| **Goal** | Screen purpose description (first paragraph). Never appears literally — it shapes how the content is described. |
| **Description** (information and actions) | The bulk of the prompt — each bullet becomes a described content area with real data. "List of topics with metadata" → "A table showing 8 topics: Topic name, Category, Last updated, Status, and a Select button for each. The first 3 rows show..." |
| **DPs** | Generate variation prompts. Each DP becomes a design hypothesis with a structurally different approach. |
| **DOs** | Inform the base prompt design — if a DO says "What if the system auto-detected context?", the base prompt can include a smart-suggestion element. |
| **RQs** | Do not influence the prompts. Ignored by this agent. |
| **CTAs** (from workflow notation) | Exact button labels and navigation targets in the Connection Guide. |

### Cross-Screen Data Consistency

The agent's internal Data Brief ensures:
- Every value used in any screen prompt is consistent across all prompts
- Names, IDs, counts, and statuses are character-for-character identical
- Arithmetic is consistent (71 valid = 67 enrolled + 4 failed)
- Timestamps are chronological
- An entity flagged on one screen appears with the same data on all other screens

### DP → Variation Mapping

- Every screen with at least one DP gets at least one variation prompt
- A screen with 2 DPs may get 2 variations (one per DP) or 1 variation that addresses both
- Screens without DPs (simple confirmations, error states) get only a base prompt
- Variation prompts describe the CHANGE from the base, not the entire screen from scratch

---

## 9. Common Mistakes to Avoid

**Specification language (most critical — the #1 failure mode):**
- Writing "LAYOUT: Two columns LEFT 55% / RIGHT 45%" instead of describing the content naturally — the tool handles layout
- Using ALL-CAPS section headers like "SEGMENT PANEL" or "IMPORT PREVIEW" — write in natural language
- Including grid math, calc() expressions, or pixel dimensions for content areas
- Writing prompts that read like a developer spec instead of a product description
- Including hex colors, font sizes, font weights, or any design system values

**Skipping or faking Refero research (critical):**
- Generating screen prompts without first completing the Refero exploration stage — the entire point of this play is research-first design
- Inventing "inspiration" without actually querying Refero MCP — every reference in the Inspiration Brief must come from real Refero search results
- Running only one generic search instead of targeted searches per screen archetype and per DP
- Citing product names without having retrieved actual screen details via `get_screen` or `get_flow`
- Treating Refero research as a checkbox — the research must actually change the screen prompts. If the prompts would be identical without the research, the research wasn't used properly
- Not re-searching when DPs require specific pattern research (e.g., searching only for "dashboard" when the DP asks about "quick navigation within a long record")

**Under-describing content:**
- "A table of topics" instead of naming every column and populating 3-5 rows
- "A form with fields" instead of naming every field with its purpose
- Missing exact button labels — the tool invents random labels if you don't specify
- Missing disabled states — "the Next button" without "disabled until all groups are resolved, with tooltip explaining why"
- Missing error/empty states — every screen should describe what happens when there's no data or something fails

**Over-specifying layout:**
- Telling the tool which column to put things in (it knows how to lay out a dashboard)
- Specifying icon names (the tool picks appropriate icons)
- Specifying component sizes (the tool uses its design system defaults)
- Repeating the entire navigation structure in every screen prompt — describe it once in the Product Brief

**Data inconsistency:**
- Different counts on different screens (71 devices here, 75 there)
- Names changing ("Sara Mensah" becomes "Sarah Mensah")
- ID formats changing (DEPL-2024-0847 becomes DEP-2024-847)
- All rows showing "success" with no errors or warnings

**DP variation mistakes:**
- Generating variations without asking the user first — the agent MUST ask and receive explicit confirmation before producing any variation prompts
- Generating variations when the user said No or didn't respond — the default is base-only (1 design per screen)
- Generating variations that only change visual style (color or font differences are NOT valid variations)
- Generating variations that rewrite the entire screen instead of describing the delta from base
- Treating DOs as DPs — DOs enrich the base prompt, DPs generate variations (only when opted in)

**Wireframe Design System adaptation mistakes:**
- **Leaking design system values into screen prompts (MOST CRITICAL)** — the Wireframe Design file and the screen prompts are strictly separate outputs. Design tokens, hex colors, font specs, component specs, layout patterns — ALL of these belong exclusively in the Wireframe Design file. If a screen prompt contains any value that came from the design file, the boundary is violated. Screen prompts say "primary button" — never "button with #0f62fe background and 8px radius"
- Skipping Phase 3 entirely and going straight from Refero research to screen prompts — the Wireframe Design file is what ensures design consistency across screens
- Copying the base Design.md verbatim without adding workflow-specific patterns — the whole point is to EXTEND it with Refero-discovered patterns for this specific flow
- Including Sections 9/10/11 from the base Design.md instead of replacing them with workflow-specific 9A/10A/11A — generic component inventories don't help; workflow-specific ones do
- Not asking the user for layout context before generating the file — the interactive prompt is optional, but skipping the ASK is not (the user must be given the opportunity to provide input)
- Creating Wireframe_Web_Design.md for a mobile workflow or vice versa — the platform determines the filename
- Generating component specs in the Wireframe Design file that contradict the base Design.md tokens — the base tokens (colors, typography, spacing, borders) are carried over as-is; only Sections 8-Extended, 9A, 10A, 11A are new
- Not referencing the Wireframe Design file in the Product Brief — the Product Brief must name which design system file applies
- Modifying the base Design.md — the original file is NEVER changed; only the copy (Wireframe_Web_Design.md or Wireframe_Mobile_Design.md) is modified

---

## 10. Quality Checklist

**Prompt language quality**
- Every prompt reads like a product manager describing the screen, not a developer spec
- No specification notation (ALL-CAPS headers, grid math, pixel dimensions, hex colors)
- Natural language throughout — could be read aloud and understood
- Each prompt is 200-500 words (within tool attention window)

**Content completeness**
- Product Brief is complete with product, user, style reference, navigation, and flow context
- Every screen has a base prompt
- Variation prompts exist ONLY if the user opted in — if user said No or skipped, zero variations in the output
- Every button has an exact label in the prompt
- Every table has column names and 3-5 rows with realistic sample data
- Every status/badge has exact text
- Disabled, error, and empty states described with conditions
- Navigation context included (where user came from, where actions go)

**Data consistency (verify before finalising)**
- All names character-for-character identical across all prompts
- All IDs in same format across all prompts
- All counts arithmetically consistent
- Timestamps chronological
- Status distributions realistic (not all success)

**DP Variation quality (only when user opted in)**
- Agent asked the user whether to generate variations before producing any
- If user said No or skipped → zero variation prompts exist (only base prompts)
- If user said Yes → each variation addresses a specific DP from the workflow
- Variations describe structural design changes, not style changes
- Variations describe the delta from base, not the entire screen
- Variations are concrete and specific (not "make it more transparent" but "add a confidence score column showing 94% with an expandable 'Why this recommendation?' section")

**Connection Guide**
- Every CTA from every screen is mapped
- Conditional navigation noted
- Error state destinations included

**Refero research quality**
- Refero MCP was authenticated and connected before research began
- At least 2 searches per screen archetype were executed via Refero tools
- Additional targeted searches were run for each DP
- `get_screen` or `get_flow` was used to deep-dive on at least the top 2-3 matches
- Inspiration Brief cites specific products and screens (not generic references)
- Every screen prompt shows evidence of Refero influence — at least one pattern, layout choice, or interaction model that came from the research
- DP variations reference real product solutions, not hypothetical inventions
- Style reference in the Product Brief is grounded in Refero-discovered products, not generic adjectives

**Wireframe Design System file quality**
- **Boundary verification (CRITICAL): scan every screen prompt — zero tokens, zero hex colors, zero font sizes, zero component specs from the Wireframe Design file appear in any screen prompt. The two outputs are strictly separate.**
- Wireframe Design file exists as Part 3 of the output — either Wireframe_Web_Design.md or Wireframe_Mobile_Design.md
- The original base Design.md is unchanged — only the copy was modified
- Filename matches the workflow's platform (Web → Wireframe_Web_Design.md, Mobile → Wireframe_Mobile_Design.md)
- Sections 1-8 carry base Design.md tokens without modification (colors, typography, spacing, borders, radius, shadows unchanged)
- Section 8-Extended contains workflow-specific layout patterns derived from Refero research, one entry per screen
- Sections 9/10/11 from base Design.md are NOT present — replaced with 9A/10A/11A
- Section 9A lists every component needed for this workflow, with states and Refero pattern sources
- Section 10A documents every interaction pattern this workflow needs (search, confirmation, error recovery, etc.)
- Section 11A documents the navigation structure specific to this flow (persistent nav, record nav, breadcrumbs, transitions)
- Section 12 (Accessibility) is carried from base Design.md
- The user was asked for layout context before the file was generated (even if they chose to skip)
- Product Brief references the Wireframe Design file by name
- Every design decision in screen prompts can be traced to a token, pattern, or rule in the Wireframe Design file

---

## 11. Gold Standard Examples

### Example 1: Enterprise SaaS — Device Provisioning Wizard (8 screens, Tool-agnostic, Web)

```
PRODUCT BRIEF
─────────────────────────────────────────────
HP WXP — enterprise device management platform for IT teams.
Platform: Web.
User: Adam Chen (IT Administrator) — automation-first, but needs 
evidence before trusting AI recommendations.
Style: Clean enterprise SaaS, similar to Datadog or HashiCorp. 
Functional, data-dense, professional. Design system is pre-loaded.

Navigation: Left sidebar with Dashboard, Fleet, Policies, Patches, 
Security, Assets, Reports, Settings. Top bar with search, 
notifications bell, and user avatar. Fleet is active for this flow.

Flow: Zero-touch provisioning — 8 screens. Import devices, get AI 
profile recommendations, review and assign, then monitor deployment.
─────────────────────────────────────────────


SCREEN 1 of 8: Fleet Dashboard
─────────────────────────────────────────────

Adam opens the Fleet Dashboard, his home base for managing all 
company devices. He's here to start a new device provisioning batch.

The sidebar shows Fleet as the active section. The dashboard displays 
a priorities banner at the top with three actionable items:
- "75 devices pending deployment" with a link to start provisioning
- "12 devices offline >48h" flagged as critical
- "4 compliance failures" needing review

Below that, a row of 6 key metrics: 1,847 total enrolled devices 
(+24 this week), 7 active alerts (2 critical), 94.2% compliance 
(target 98%), DEX score 76 (healthy), 88% patch level, and 12 
offline devices.

The lower section splits into an alerts table on the left showing 
the 5 most recent alerts with device ID, issue description, severity 
(Critical, High, Warning), and timestamp. On the right, a system 
activity feed showing recent events including "Deployment created 
DEPL-2024-0847."

Adam clicks "+ Add Devices" to begin the provisioning wizard.
─────────────────────────────────────────────


SCREEN 2 of 8: Import Device List
─────────────────────────────────────────────

Adam has clicked "+ Add Devices" from the dashboard and is now on 
step 1 of the provisioning wizard. A 4-step progress indicator at 
the top shows: Import → AI Profiles → Assign → Review. Step 1 is 
active.

The screen offers two ways to import devices. On the left, a file 
upload area where Adam can drag a CSV file or browse to select one, 
with a link to download a CSV template. Below that, an alternative: 
enter a purchase order number. Adam has typed "PO-2024-11892" and 
the system confirms: "PO-2024-11892 matched · HP Direct Fleet Store 
· 75 × HP EliteBook 840 G11."

On the right, the import preview shows results: 75 devices imported, 
71 valid, 4 with errors. A table lists device serial numbers and 
their validation status. Sample rows:
- 5CG4ABCD01 — Valid
- 5CG4ABCD02 — Valid
- 5CG4ABCD03 — Valid
- 5CG4QRST55 — Error: Unrecognized serial
- 5CG4MNOP33 — Error: Model mismatch
- 5CG4ABCD06 — Valid
A summary bar reads "71 valid · 4 errors · 0 duplicates."

The "Next: Get AI Profile Recommendations" button is at the bottom. 
It's disabled with tooltip "Import at least one device" when no 
valid devices exist. A Cancel button returns to the dashboard.
─────────────────────────────────────────────


SCREEN 3 of 8: AI Profile Recommendations
─────────────────────────────────────────────

Adam advances to step 2 of the wizard. The progress indicator shows 
step 1 (Import) complete with a checkmark, step 2 (AI Profiles) 
active.

The system has analyzed the 71 valid devices and identified 5 
department groups. The left panel shows each group with a role 
dropdown:
- Finance: 22 devices, role set to "Finance / Legal"
- Strategy: 18 devices, role set to "Executive"
- Engineering: 14 devices, role set to "Developer / Engineering"
- Remote: 11 devices, role set to "Remote Worker"
- TBD: 10 devices — flagged with "ACTION REQUIRED" — the role 
  dropdown is empty. "No HR match found in database."

The right panel shows AI-generated profile recommendations for each 
resolved group. Finance is expanded showing FIN-SEC-STRICT at 94% 
confidence, with three reasons: enhanced isolation for financial 
data, zero-trust network access by default, and real-time encryption 
monitoring. The other groups show collapsed rows with their matched 
profiles: Strategy → EXEC-PREMIUM (87%), Engineering → DEV-ELEVATED 
(91%), Remote → REMOTE-WORKER (89%).

An info banner at the bottom of the recommendations reads: "TBD 
group (10 devices) unresolved. AI cannot recommend profiles until 
a role is assigned."

The "Next" button is disabled with tooltip "Resolve TBD group first." 
Back returns to Import.

VARIATION — Build trust in AI recommendations
Screen 3: AI Profile Recommendations
─────────────────────────────────────────────

This variation addresses: HMW help Adam trust AI-generated profile 
recommendations when he's naturally skeptical of automation?

Instead of showing recommendations as a simple list with confidence 
percentages, this version adds a prominent "How we chose this" 
section for each recommendation. When Adam expands any group, he 
sees: (1) the recommended profile, (2) a confidence score with a 
visual bar, (3) a "Reasoning" section showing the 3-4 data signals 
the AI used (e.g., "22 devices matched Finance department in HR 
database", "Historical provisioning for Finance used FIN-SEC-STRICT 
in 89% of cases"), and (4) a "Next best alternative" showing the 
runner-up profile with a "Compare" button that opens a side-by-side 
comparison table.

Adam can also see a small "Override" button next to each 
recommendation, with reassurance text: "You can always change 
this in the next step."

All other content remains the same as the base prompt.
─────────────────────────────────────────────


SCREEN 4 of 8: Review Profile Recommendations
─────────────────────────────────────────────

Adam advances to step 3. Steps 1-2 show checkmarks, step 3 (Assign) 
is active.

This is a review gate — Adam must accept or override each AI 
recommendation before proceeding. A summary bar at the top shows 
"0 of 5 segments reviewed" with a progress indicator and an 
"Accept all recommendations" shortcut button.

The screen shows an accordion-style list of all 5 groups. Each row 
displays the group name, device count, recommended profile, match 
percentage, and a status (Pending/Accepted/Overridden).

One group (Engineering, 14 devices) is expanded, showing a 
comparison between the AI recommendation (DEV-ELEVATED — "Optimized 
for high-compute dev tasks" — with software chips: BitLocker, 
VS Code Insiders, Docker Desktop, Postman Enterprise, Git LFS) 
and the next-best alternative (GENERAL-STD — "Standard corporate 
profile for general productivity"). Adam can click "Accept 
recommendation" or "Override."

A footer note reads: "All decisions are logged to the audit trail."

The "Next: Assign Users" button is disabled until all 5 segments 
have been reviewed.

VARIATION — Make review faster without losing control
Screen 4: Review Profile Recommendations
─────────────────────────────────────────────

This variation addresses: HMW ensure recommendations are transparent 
and adjustable without slowing Adam down?

Instead of requiring Adam to expand and explicitly accept each group, 
this version shows all 5 groups pre-accepted with a visual indicator 
(green checkmark), but with a prominent "Review changes" summary 
showing what was auto-accepted. Each group has an "I disagree" 
button that expands the comparison view. This inverts the interaction 
model: trust by default, override on exception — which matches 
Adam's "automation-first" behavioral trait while still giving him 
full control.

The summary bar reads "5 of 5 auto-accepted — review any you 
disagree with."
─────────────────────────────────────────────


SCREEN 5 of 8: Assign Users to Devices
─────────────────────────────────────────────

Adam is on step 3. He needs to match users to specific devices. 
The system has auto-matched 61 of 71 devices using HR data. 10 
remain unresolved.

A status bar at the top shows a progress indicator: "61 of 71 
assigned" with an "Auto-match remaining" action button.

The main area shows an assignment table with columns: checkbox, 
device serial, assigned user (name and email), security profile, 
confidence level, and an action column (Accept / Change). Sample rows:
- 5CG4ABCD01 | Sara Mensah · sara.mensah@acme.com · Finance | FIN-SEC-STRICT | High | Accept · Change
- 5CG4ABCD05 | Liam O'Neill · Strategy | EXEC-PREMIUM | High | Accept · Change
- 5CG4ABCD10 | James Okafor · Engineering | DEV-ELEVATED | High | Accept · Change
- 5CG4ABCD61 | — | GENERAL-STD | Unresolved | Assign button
- 5CG4ABCD64 | — | GENERAL-STD | Unresolved | Assign button

Unresolved rows are visually distinct with a warning indicator.

A side panel shows "10 Devices Unresolved" with details: 
5CG4ABCD61 (No HR match — serial not found in user export), 
5CG4ABCD64 (Duplicate serial — in both Marketing and IT rosters), 
5CG4ABCD72 (Missing owner attribute in CSV). Bulk resolve options: 
assign to a department, defer resolution, or upload an updated HR 
roster.

The "Next: Review & Confirm" button advances to the final step.
─────────────────────────────────────────────


SCREEN 6 of 8: Review & Confirm Deployment
─────────────────────────────────────────────

Adam is on the final wizard step. All 4 progress steps are complete 
except step 4 (Review) which is active.

This is the final confirmation before deploying. An exception banner 
at the top warns: "4 items flagged — resolve before submitting."

A summary table shows all 71 devices with their assignment status. 
Flagged items (error serials 5CG4QRST55, 5CG4MNOP33) appear at the 
top with warning indicators. Clean assignments (Sara Mensah → 
5CG4ABCD01 → FIN-SEC-STRICT, Liam O'Neill → 5CG4ABCD05 → 
EXEC-PREMIUM, etc.) follow.

A configuration panel on the right offers: Deploy immediately toggle 
(on by default), send notification emails to all 71 users (checkbox), 
and an estimated completion time of 4-6 hours.

"Submit Deployment" is the primary action. Cancel returns to the 
dashboard. If any flagged items are unresolved, the submit button 
shows a confirmation dialog: "4 devices have issues. Deploy anyway 
and handle these separately?"
─────────────────────────────────────────────


SCREEN 7 of 8: Deployment Status Dashboard
─────────────────────────────────────────────

The wizard is complete. Adam is now monitoring the deployment in 
real-time. This is a monitoring screen, not a wizard step — no 
progress indicator.

A breadcrumb shows: Fleet / Deployments / DEPL-2024-0847.

A prominent progress card at the top shows: 94% complete with a 
progress bar, 67 devices enrolled, 0 pending, 4 failed. Estimated 
completion: 14:30. An "Active Deployment" indicator and a timestamp 
("Last updated 14:05") with a pause option.

Below, a filterable device table with tabs: All (71), Enrolled (67), 
Pending (0), Failed (4), Deferred (6). Default view shows failed 
devices first:
- 5CG4FAIL01 | james.okafor@acme.com | DEV-ELEVATED | Failed | 14:01 | "Profile conflict" | View details
- 5CG4FAIL02 | sara.lee@acme.com | SALES-WEST | Failed | 13:58 | "Incompatible OS" | View details
- 5CG4FAIL03 | mark.t@acme.com | CORP-GENERAL | Failed | 13:50 | "User declined" | View details
- 5CG4FAIL04 | admin.system@acme.com | INFRA-CORE | Failed | 13:40 | "Network unreachable" | Retry + View details

Then enrolled devices with their success timestamps.

Bottom bar: "Retry all failed (4)" secondary action, "Export status 
report", and "Complete deployment" primary (disabled while failures 
exist, tooltip: "4 devices still active").
─────────────────────────────────────────────


SCREEN 8 of 8: Deployment Complete
─────────────────────────────────────────────

All issues are resolved and Adam has marked the deployment complete. 
This is a confirmation and summary screen.

A centered success state: large checkmark, "Deployment complete" 
heading, with "DEPL-2024-0847 · Completed 14-Mar-2026 16:42 by 
Adam Chen" below it.

Three metric cards: 67 Enrolled, 4 Failed (resolved), 6 Deferred.

Details: "Asset inventory updated automatically" with a checkmark, 
and a link to "Download deployment report (PDF)."

Two actions: "View assignment records" (primary) and "Return to 
Fleet Dashboard" (secondary).
─────────────────────────────────────────────


CONNECTION GUIDE
─────────────────────────────────────────────
| Screen | Action | Goes To |
|--------|--------|---------|
| 1. Fleet Dashboard | '+ Add Devices' | → 2. Import |
| 2. Import | 'Next: Get AI Profile Recommendations' | → 3. AI Profiles |
| 2. Import | 'Cancel' | → 1. Fleet Dashboard |
| 3. AI Profiles | 'Next' | → 4. Review Profiles |
| 3. AI Profiles | 'Back' | → 2. Import |
| 4. Review Profiles | 'Next: Assign Users' | → 5. Assign Users |
| 4. Review Profiles | 'Back' | → 3. AI Profiles |
| 5. Assign Users | 'Next: Review & Confirm' | → 6. Review & Confirm |
| 5. Assign Users | 'Back' | → 4. Review Profiles |
| 6. Review & Confirm | 'Submit Deployment' | → 7. Deployment Status |
| 6. Review & Confirm | 'Cancel' | → 1. Fleet Dashboard |
| 7. Deployment Status | 'Complete deployment' | → 8. Deployment Complete |
| 8. Complete | 'View assignment records' | → (Assignment Records) |
| 8. Complete | 'Return to Fleet Dashboard' | → 1. Fleet Dashboard |
─────────────────────────────────────────────
```


### Example 2: Call Centre SaaS — Guided Topic Recommendation (8 screens, Tool-agnostic, Web)

This example uses the actual User Workflows output provided as input.

```
PRODUCT BRIEF
─────────────────────────────────────────────
CallFlow — call centre topic management platform for support teams.
Platform: Web.
User: Casey (Call Centre Agent) — handles high-volume calls, needs 
to find the right topic quickly during live conversations. 
Accuracy matters but speed matters more.
Style: Clean, efficient SaaS interface similar to Zendesk or 
Intercom. Minimal friction, fast-scanning layouts. 
Design system is pre-loaded.

Navigation: Left sidebar with Dashboard, Topics, Calls, Analytics, 
Knowledge Base, Settings. Top bar with search and user avatar.
Topics is active for this flow.

Flow: Guided Topic Recommendation — 8 screens total (5 core + 
1 popup + 2 error states). Agent finds the right call topic via 
system-guided recommendations.
─────────────────────────────────────────────


SCREEN 1 of 8: Dashboard
─────────────────────────────────────────────

Casey logs into CallFlow and sees the main dashboard, which is 
her home screen for all administrative functions.

The sidebar shows Dashboard as the active section. The main area 
shows today's call statistics: 47 calls handled, 12 in queue, 
average handle time 4:32, and first-call resolution at 78%.

A "Quick Actions" section provides shortcuts to the most common 
tasks: Start New Call, Browse Topics, View Recent Calls, and 
Check Knowledge Base.

Below that, a recent activity feed showing the last 5 call 
resolutions with caller name, topic used, and outcome.

Casey clicks "Browse Topics" to navigate to the topic list.
─────────────────────────────────────────────


SCREEN 2 of 8: Topic List
─────────────────────────────────────────────

Casey is on the topic list, which shows all available call 
topics she can assign to conversations.

The page header reads "Topics" with a total count (142 topics). 
Two prominent action buttons at the top: "Search topics" (a 
standard search/filter approach) and "Let the system find the 
right topic" (the guided path, highlighted as recommended).

Below, a filterable table of topics with columns: Topic Name, 
Category, Last Updated, Usage Count (last 30 days), and Status 
(Active/Archived). Sample rows:
- Billing Dispute | Billing | 2 days ago | 234 uses | Active
- Account Lockout | Security | 1 day ago | 189 uses | Active
- Refund Request | Billing | 5 days ago | 156 uses | Active
- Password Reset | Security | 3 days ago | 312 uses | Active
- Shipping Delay | Logistics | 1 day ago | 98 uses | Active

Filter dropdowns for Category and Status. A search bar for 
topic name.

Casey clicks "Let the system find the right topic" to try the 
guided approach.

VARIATION — Encourage use of guided search
Screen 2: Topic List
─────────────────────────────────────────────

This variation addresses: HMW encourage Casey to use guided 
search for faster topic identification?

Instead of showing two equal action buttons at the top, this 
version makes the guided path the default experience. When Casey 
arrives on this screen, a brief contextual banner appears: "You're 
on a live call about a billing issue — we've found 3 likely topics. 
View recommendations?" with "Yes, show me" as the primary action 
and "No, I'll search manually" as a subtle text link.

The topic table is still visible below but slightly de-emphasized. 
This steers Casey toward the faster guided path without removing 
her manual option.
─────────────────────────────────────────────


SCREEN 3 of 8: Guided Topic Finder
─────────────────────────────────────────────

Casey enters the guided topic finder. The system has analyzed her 
current call context (caller history, recent interactions, 
conversation keywords) and proactively suggests filters.

The screen shows a "smart context" card at the top: "Based on 
this call, we suggest:" followed by pre-applied filter chips — 
"Billing" category, "Active" status, "High usage" sort. Casey 
can tap any chip to remove it, or add her own filters.

Below the smart filters, a live-updating result count: "Showing 
12 of 142 topics matching your context."

The filter controls are still visible and interactive — Casey can 
switch from the suggested "Billing" category to "Security" if the 
AI's context analysis was wrong. A "Reset to AI suggestions" link 
lets her go back to the system recommendations.

At the bottom: "Generate recommendations" button that runs the 
final matching algorithm and takes Casey to the results.

VARIATION — Leverage system intelligence to reduce manual filtering
Screen 3: Guided Topic Finder
─────────────────────────────────────────────

This variation addresses: HMW leverage system intelligence to 
reduce manual filtering entirely?

Instead of showing filter controls with pre-applied suggestions, 
this version removes visible filters entirely. The system shows 
a natural language summary: "We analyzed this call and detected: 
billing concern, returning customer, previous dispute 30 days ago. 
Searching for the best matching topics..." with a brief loading 
animation, then immediately transitions to the recommended topics 
screen.

Casey sees a "Not quite right?" link that expands the manual 
filter controls if the auto-detection missed the mark. This is 
the highest-trust version of the guided experience.

VARIATION — Auto-detect call context
Screen 3: Guided Topic Finder
─────────────────────────────────────────────

This variation addresses: What if the system could auto-detect 
call context and pre-filter topics?

Instead of requiring Casey to review and confirm suggested 
filters, this version works like a real-time assistant. While 
Casey is on the call, a sidebar widget continuously shows 
"Listening for context..." and updates with detected keywords 
and categories as the conversation progresses. When confidence 
exceeds 80%, it proactively highlights: "Billing Dispute topic 
matches this call (92% confidence)." Casey can confirm with one 
click without ever visiting a separate filter screen.
─────────────────────────────────────────────


SCREEN 4 of 8: Recommended Topics
─────────────────────────────────────────────

The system has processed the context and presents its top 
recommendations. Casey needs to pick the right topic for 
this call.

The screen shows a ranked list of 5 recommended topics, each 
as a card with:
- Topic name and category badge
- Match score (e.g., "92% match" / "85% match" / "71% match")
- A brief explanation of why this topic was recommended 
  ("Caller has previous billing dispute, same issue category")
- Last used timestamp and usage frequency
- A "Select" button

The top recommendation (Billing Dispute, 92% match) is visually 
highlighted. Below the ranked list, a "None of these match — 
search all topics" link returns Casey to the full topic list.

Casey clicks "Select" on Billing Dispute to continue.

VARIATION — Make recommendations transparent and adjustable
Screen 4: Recommended Topics
─────────────────────────────────────────────

This variation addresses: HMW ensure recommendations are 
transparent and adjustable?

Instead of showing recommendations as a simple ranked list, 
this version shows each recommendation with an expandable 
"Why this topic?" section. When expanded, it shows the data 
signals: "92% match based on: caller's last 3 calls were 
billing-related (40% weight), current conversation contains 
keywords 'charge', 'dispute', 'refund' (35% weight), this 
topic resolves similar calls in 3.2 minutes average (25% 
weight)."

Each recommendation also has a "Not relevant" button that 
adjusts the ranking in real-time and improves future 
recommendations.
─────────────────────────────────────────────


SCREEN 5 of 8: Topic Details
─────────────────────────────────────────────

Casey has selected "Billing Dispute" and is now reviewing its 
details before confirming.

The screen shows comprehensive topic information:
- Topic name: Billing Dispute
- Category: Billing
- Description: "For calls where the customer disputes a charge, 
  requests investigation into a transaction, or escalates a 
  billing concern."
- Resolution scripts: 3 scripts available (Quick resolution, 
  Escalation path, Refund authorization)
- Average handle time: 6:45
- First-call resolution rate: 82%
- Related topics: Refund Request, Payment Failure, Charge 
  Investigation

A prominent "Confirm Selection" button opens the final 
confirmation popup. A "Back to recommendations" link returns 
to the previous screen.
─────────────────────────────────────────────


SCREEN 6 of 8: No Recommendations (Error State)
─────────────────────────────────────────────

The system couldn't generate any recommendations for the current 
call context. This might happen when the call topic is unusual 
or the metadata is insufficient.

The screen shows a centered empty state with an illustration and 
the message: "We couldn't find matching topics for this call." 
Below: "This sometimes happens with new call types or when call 
context isn't clear enough."

Two recovery actions: "Search all topics manually" (primary) and 
"Retry recommendations" (secondary, tries again with relaxed 
matching criteria). A help link offers: "Need help? Contact your 
team lead."

VARIATION — Reduce frustration when recommendations fail
Screen 6: No Recommendations
─────────────────────────────────────────────

This variation addresses: HMW avoid user frustration when 
recommendations fail?

Instead of a binary "no results found" message, this version 
shows partial results: "We couldn't find a strong match, but 
here are 3 topics that partially fit:" followed by lower-
confidence recommendations (e.g., 45%, 38%, 32% match scores). 
This gives Casey something to work with rather than a dead end. 
The "Search manually" option is still available but feels less 
like the only escape route.
─────────────────────────────────────────────


SCREEN 7 of 8: Database Error (Error State)
─────────────────────────────────────────────

The system experienced a database or connectivity error while 
loading topics or generating recommendations.

A full-screen error state with an apologetic message: "Something 
went wrong — we couldn't reach the topic database." Technical 
details are hidden behind a "Show details" expandable (error code, 
timestamp). 

Two actions: "Try again" (primary, retries the last action) and 
"Contact support" (secondary, opens a support channel with the 
error details pre-filled). A note: "Your call data has been 
saved — you won't lose progress."
─────────────────────────────────────────────


SCREEN 8 of 8: Confirmation Pop-Up (over Screen 5)
─────────────────────────────────────────────

This appears as a modal dialog over the Topic Details screen 
when Casey clicks "Confirm Selection."

The modal shows: "Confirm topic selection?" with a summary: 
"You're assigning Billing Dispute to this call. This will:" 
followed by a checklist: load the resolution scripts, update 
the call record, and notify the quality team.

Two buttons: "Confirm" (primary) and "Cancel" (returns to 
Topic Details). A checkbox option: "Don't ask me again for 
this session."
─────────────────────────────────────────────


CONNECTION GUIDE
─────────────────────────────────────────────
| Screen | Action | Goes To |
|--------|--------|---------|
| 1. Dashboard | 'Browse Topics' | → 2. Topic List |
| 2. Topic List | 'Let the system find the right topic' | → 3. Guided Finder |
| 2. Topic List | 'Search topics' | → (manual filter on same screen) |
| 3. Guided Finder | 'Generate recommendations' | → 4. Recommended Topics |
| 3. Guided Finder | (if system fails) | → 6. No Recommendations |
| 3. Guided Finder | (if database error) | → 7. Database Error |
| 4. Recommended Topics | 'Select' (any topic) | → 5. Topic Details |
| 4. Recommended Topics | 'None of these match' | → 2. Topic List |
| 5. Topic Details | 'Confirm Selection' | → 8. Confirmation Pop-Up |
| 5. Topic Details | 'Back to recommendations' | → 4. Recommended Topics |
| 6. No Recommendations | 'Search all topics manually' | → 2. Topic List |
| 6. No Recommendations | 'Retry recommendations' | → 3. Guided Finder |
| 7. Database Error | 'Try again' | → (retry last action) |
| 8. Confirmation Pop-Up | 'Confirm' | → 1. Dashboard (call updated) |
| 8. Confirmation Pop-Up | 'Cancel' | → 5. Topic Details |
─────────────────────────────────────────────
```


### Example 3: Healthcare — Patient Check-in (5 screens, Tool-agnostic, Mobile)

```
PRODUCT BRIEF
─────────────────────────────────────────────
MedConnect — patient self check-in and health management app.
Platform: Mobile.
User: Priya Sharma (Patient) — busy professional, dislikes 
paperwork and phone-based admin. Wants the fastest path through 
check-in.
Style: Warm, approachable healthcare app similar to Calm meets 
One Medical. Soft, reassuring, not clinical. 
Design system is pre-loaded.

Navigation: Bottom tabs — Home, Appointments, Records, Profile. 
Minimal top bar with app logo and notification bell.

Flow: Walk-in check-in — 5 screens. Confirm identity, verify 
insurance, optionally report symptoms, get checked in.
─────────────────────────────────────────────


SCREEN 1 of 5: Home
─────────────────────────────────────────────

Priya opens MedConnect and sees her home screen. The Home tab 
is active in the bottom navigation.

A prominent card shows today's appointment: "Dr. Anil Kapoor — 
Cardiology" at 10:15 AM, City Heart Hospital, Room 308. Two 
buttons: "Check in now" (primary, full-width) and "View details" 
(secondary).

Below, a 2x2 grid of quick actions: Book appointment, My records, 
Prescriptions, and Messages.

A "Recent" section shows: "Dr. Kapoor visit · 15-Jan-2026 · 
View summary →" and "Lab results · 08-Jan-2026 · View →".

Priya taps "Check in now" to begin.
─────────────────────────────────────────────


SCREEN 2 of 5: Identity Confirmation
─────────────────────────────────────────────

Priya has tapped "Check in now" and the app is confirming her 
identity. The top bar changes to show "← Check In" as a back 
link and "Step 1 of 3" on the right. A progress bar shows 33% 
complete. The Appointments tab is active.

The screen is simple and centered: a circular avatar with her 
initials "PS", her name "Priya Sharma", and her details: DOB 
22 Sep 1991, ID PAT-10234, City Heart Hospital.

Below: "Is this you?" with "Please confirm your identity to 
continue."

Two full-width buttons at the bottom: "Yes, that's me" (primary) 
and "This isn't me" (secondary, returns to home).
─────────────────────────────────────────────


SCREEN 3 of 5: Insurance Verification
─────────────────────────────────────────────

Priya confirmed her identity and is now on step 2 of 3. Progress 
bar shows 66%.

Her insurance information is displayed in a card: HealthGuard 
Gold, Policy HG-44291, Status: Active, with a "Verified 
automatically" note.

Below the card: "Insurance details incorrect?" as a text link. 
Tapping it expands an inline form with two fields (Provider name 
and Policy number) and Update/Cancel buttons. This is collapsed 
by default — most patients won't need it.

A "Continue" button at the bottom advances to the symptom screen.
─────────────────────────────────────────────


SCREEN 4 of 5: Symptom Input
─────────────────────────────────────────────

Step 3 of 3. Progress bar shows 100% (this is the final step 
before confirmation).

A friendly heading: "Help Dr. Kapoor prepare for your visit." 
A caption: "Optional — takes about 2 minutes."

A short form: 
- Main concern (text area, "What brings you in today?")
- Severity (three options: Mild, Moderate, Severe — none 
  pre-selected)
- Duration (dropdown: Today, 2-3 days, This week, Longer 
  than a week)
- Any medications taken? (Yes / No radio). If Yes is selected, 
  a text field appears: "e.g., Paracetamol 500mg"

Two actions: "Submit and check in" (primary) and "Skip and 
check in" (text link below — this entire form is optional).
─────────────────────────────────────────────


SCREEN 5 of 5: Check-In Confirmed
─────────────────────────────────────────────

Priya is checked in. The original top bar returns (app logo + 
notification bell). Appointments tab is active.

A centered success state: large checkmark icon, "You're 
checked in" heading, "Dr. Anil Kapoor · 10:15 AM today" below.

A wait info card: "8 minutes" in large text, "1 patient ahead 
of you", "We'll notify you when it's your turn."

A location card: pin icon, "Room 308 · Level 3", "City Heart 
Hospital", with a "Get directions" link.

Two buttons: "View appointment details" (secondary) and 
"Return to home" (text link).
─────────────────────────────────────────────


CONNECTION GUIDE
─────────────────────────────────────────────
| Screen | Action | Goes To |
|--------|--------|---------|
| 1. Home | 'Check in now' | → 2. Identity |
| 2. Identity | 'Yes, that's me' | → 3. Insurance |
| 2. Identity | 'This isn't me' | → 1. Home |
| 3. Insurance | 'Continue' | → 4. Symptoms |
| 4. Symptoms | 'Submit and check in' | → 5. Confirmed |
| 4. Symptoms | 'Skip and check in' | → 5. Confirmed |
| 5. Confirmed | 'Return to home' | → 1. Home |
─────────────────────────────────────────────
```
