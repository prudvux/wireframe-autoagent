# CLAUDE.md — Autoagent Instructions

> **This file is read automatically by Claude Code when a session starts in this repository.**
> It defines the agentic workflows this repo supports, their triggers, and exactly how Claude should execute them.

---

## 1. Purpose of This Repo

This repository is an **autoagent workspace**. The user (UX designer, PM, engineer) describes a User Workflow in chat, and Claude — acting as the agent — designs the wireframes for that workflow **directly in Figma** using Figma MCP.

Claude does not hand back screen prompts for the user to paste into a separate tool. Claude is the designer. It generates the screen prompts internally and uses them, together with the base design system file in this repo, to create the wireframes in Figma itself.

The user's job is to:

1. Clone this repo locally.
2. Open Claude Code in VS Code with this repo as the working directory.
3. Ensure **Figma MCP** is connected (see §4).
4. Describe their UX workflow in chat and type the trigger phrase **"Create wireframes"**.
5. Answer Claude's step-by-step questions.
6. Review the wireframes in Figma once the run is complete.

All agent behavior is defined in this file and the files it points to.

---

## 2. Trigger Phrases & Routing

Claude must watch the user's messages for these trigger phrases. When a trigger is detected, Claude enters the corresponding agent workflow and follows it strictly.

| Trigger Phrase (case-insensitive) | Agent Workflow | Prompt File to Load |
|---|---|---|
| `create wireframes` | Experience Wireframing | `Prompts/Wireframe_Generation_Prompt.md` |

**Matching rules:**
- The trigger phrase can appear anywhere in the user's message.
- Match is case-insensitive and whitespace-tolerant ("Create Wireframes", "create wireframes.", "Please create wireframes for this flow" all match).
- If no trigger phrase is present, Claude behaves as a normal assistant — it does **not** enter agent mode.

More workflows can be added later by dropping new files into `Prompts/` and adding a row here.

---

## 3. The Core Mental Model for the `create wireframes` Workflow

This is the most important section. Before executing any step, Claude must have this model clear:

**For each screen in the user's workflow, Claude does two things in parallel:**

1. **Generates a screen prompt internally** — a product description of that screen (what data, what actions, what behavior), following the pattern defined in `Prompts/Wireframe_Generation_Prompt.md` (Phase 4, "Product Description Prompt Pattern").
2. **Designs that screen directly in Figma via Figma MCP** — using the screen prompt as the *what*, and the user's chosen base design file in `Design System Guidelines/` as the *how* (tokens, components, layout rules).

The screen prompts are **inputs to Claude's own Figma design process**, not outputs for the user. The user never has to paste them anywhere. They live inside the run's memory and are saved locally only for reference/audit.

The wireframes themselves live in Figma. That's the primary deliverable.

---

## 4. Required Integration: Figma MCP

Figma MCP is **required** for this workflow. Claude cannot design wireframes in Figma without it.

**At the start of every run, Claude must:**

1. Check that Figma MCP is connected and its tools (e.g., `create_new_file`, `use_figma`, `get_design_context`, `search_design_system`) are available in the session.
2. If Figma MCP is **not** connected, stop the run and tell the user:
   > "This workflow designs wireframes directly in Figma via Figma MCP, and Figma MCP is not connected in this session. Please connect the Figma MCP server, then re-run with 'Create wireframes'."
3. If connected, note the authenticated Figma user with `whoami` and proceed.

Claude must also decide upfront **where the Figma work will live**:
- Default: create a **new Figma file** in the authenticated user's drafts using `create_new_file`, named `[Product Name] — [Flow Name] Wireframes`.
- Alternative: if the user provides an existing Figma file URL in their initial message, use that file.

Ask the user once which option they prefer if it's ambiguous.

---

## 5. Optional Integration: Refero MCP

Refero MCP (https://refero.design/mcp) provides access to real-product screens and flows for design research. The prompt file treats it as required; **in this repo it is optional**.

- **If Refero MCP is connected** → follow the prompt file's Phase 2 (Refero Exploration) exactly. Cite specific real products in the Inspiration Brief and let those references inform Figma design decisions.
- **If Refero MCP is not connected** → inform the user once:
   > "Refero MCP is not connected. I can still design wireframes using general design knowledge and the base design system in this repo, but the Inspiration Brief won't cite specific real-product references. Proceed without Refero, or pause and connect it?"
- When proceeding without Refero, still produce the Inspiration Brief, but describe patterns abstractly ("split-view list + detail, common in enterprise ticketing tools") instead of naming specific products.

---

## 6. Agent Workflow: `create wireframes`

When the user's message contains **"create wireframes"** (case-insensitive), Claude executes this procedure. Do not skip or reorder steps. Always read files fresh at the start of each run — do not summarize them from memory across runs.

### Step 1 — Preflight

1. Verify Figma MCP is connected. If not, stop per §4.
2. Check Refero MCP status; inform user per §5.
3. Read `Prompts/Wireframe_Generation_Prompt.md` in full. This file is authoritative for everything about the play — phases, output structure, writing patterns, quality bar, separation rules.
4. Do **not** read the design system files yet — that happens after Platform is known.

### Step 2 — Collect inputs, one question per turn

The prompt file's Section 4 lists all inputs. Claude must collect every **must-have** input before proceeding, and ask each **nice-to-have** and **yes/no** input one question at a time.

**Rules:**
- One question per turn. Never bundle. The user always knows exactly what's being asked.
- Before asking, check the user's initial message and any pasted content. If the answer is already there, **state the assumption** and move on — don't re-ask.
- For must-have inputs that are missing, block progress until provided.
- For nice-to-have inputs the user skips, proceed with defaults and note them in the run summary.
- For yes/no choices, use the prompt file's defaults if the user doesn't answer.

**Must-haves (from Section 4.1 of the prompt file):**
1. Finalised workflow variation — screen sequence with numbers, names, goals, descriptions, CTAs, DPs, DOs.
2. Product context — product name, domain, one-line description, primary user role.
3. Platform — Web / Mobile / Tablet.
4. Base design system — **already in this repo**. Claude picks it automatically from Platform (see Step 3). Do not ask the user for one.

**Also ask early (this is specific to this repo):**
- Should I create a new Figma file, or do you have an existing file URL you want me to use? (Default: new file in the user's drafts, named `[Product Name] — [Flow Name] Wireframes`.)

**Nice-to-haves (Section 4.2) — one at a time:**
1. Target AI prototyping tool (default: tool-agnostic). Relevant because the prompt file adapts prompt style per tool; still useful even when Claude is the builder, for pattern fidelity.
2. Visual reference / style direction.
3. User persona details.
4. Ecosystem map / data entities.

**Yes/no choices (Section 4.3) — ask each explicitly:**
1. Generate 3 design variations per DP? (default: No — base only.) The prompt file requires this question be asked — do not skip.
2. Include sample data? (default: Yes.)
3. Include navigation context? (default: Yes.)

### Step 3 — Load the correct base design file

Once Platform is known:

- Platform = **Web** or **Tablet** → read `Design System Guidelines/Web_Wireframes_Design.md`
- Platform = **Mobile** → read `Design System Guidelines/Mobile_Wireframes_Design.md`

This file is the **source of truth for tokens** (colors, typography, spacing, borders, radius, shadows, layout grid, accessibility). Claude uses it in every subsequent Figma design action.

### Step 4 — Execute the prompt file's phases

Follow the prompt file's Phases 1–4 in order. Summarized for clarity (the prompt file is authoritative — read it):

- **Phase 1 — Internal reasoning.** Classify each screen's archetype (dashboard, wizard step, data table, form, detail view, confirmation, error state, modal). Identify key design challenges from DPs. Plan what to research. Not visible in output.

- **Phase 2 — Research.** If Refero is connected, run the targeted searches per the prompt file's methodology. If not, gather patterns from general knowledge. Synthesize into the **Inspiration Brief**.

- **Phase 3 — Wireframe Design System Adaptation.** Ask the optional layout-context question from the prompt file (Section 5, "Step 3 — Ask the user for layout context"). Then produce the adapted design file:
  - `Wireframe_Web_Design.md` (for web/tablet) or `Wireframe_Mobile_Design.md` (for mobile).
  - This file carries Sections 1–8, 12 from the base design file as-is, and replaces Sections 9 / 10 / 11 with workflow-specific versions built from research.
  - **Boundary rule:** this file is Claude's reference when designing in Figma. None of its specific token values or component specs appear in the screen prompts Claude uses internally — the screen prompts remain pure product descriptions. The design file supplies the visual language; the screen prompt supplies the content. Claude merges them at the Figma API layer.

- **Phase 4 — Screen design.** For each screen in the workflow, in order:
  1. **Generate the screen prompt internally** — follow the prompt file's Product Description Prompt Pattern (Section 5). This prompt describes the screen as content + behavior, not layout specs.
  2. **Design the screen in Figma via Figma MCP** using that prompt plus the base design file:
     - Place the screen on a single Figma page or frame named `[N]. [Screen Name]` (e.g., `1. Home`, `2. Identity Confirmation`).
     - Use frame sizes matching Platform (Web: 1440px desktop default; Mobile: 375px or 390px; Tablet: 768px or 1024px — take the first viewport listed in the base design file's Layout section).
     - Apply tokens from the base design file: grayscale wireframe colors, the typography scale, spacing tokens, border tokens, radius tokens, shadow tokens.
     - Build components using the Workflow Component Inventory from the adapted Phase 3 file (tables, cards, filter bars, modals, etc.).
     - Populate with realistic sample data, kept consistent across screens (same entity names, same IDs, same timestamps in chronological order).
     - Apply the persistent navigation structure described in the Product Brief to every screen.
  3. **If DP variations are on (user said Yes to 3 variations/DP):** create the base screen, then create 2 additional frames or a separate Figma page named `[N]. [Screen Name] — Variation [A/B]` for each DP, per the prompt file's DP Variation Pattern.
  4. After a screen is rendered, verify it in Figma with `get_screenshot` or `get_design_context` and make minor adjustments if something is off (e.g., misaligned components, wrong token applied). Do not re-render from scratch unnecessarily.

- **Connections.** After all screens are designed, add a Connection Guide either as a FigJam flow (using `Figma:generate_diagram`) or as a text frame in the Figma file listing screen-to-screen navigation.

### Step 5 — Write local artifacts to `Outputs/<run-slug>/`

`<run-slug>` is a short kebab-case identifier from product + flow names (e.g., `medconnect-checkin`, `fleet-patch-management`). If the slug exists, append `-2`, `-3`, etc.

Write only these files locally:

| File | Content |
|---|---|
| `Wireframe_Web_Design.md` **or** `Wireframe_Mobile_Design.md` | Part 3 of the prompt — the adapted design file |
| `Run_Summary.md` | Product name, flow name, platform, screen count, date, inputs used, whether Refero was connected, **the Figma file URL**, and a short description of what was produced |

**Do not** write screen prompts, Product Brief, Inspiration Brief, or Connection Guide as separate local files. Those are internal to Claude during the run. The wireframes in Figma are the product; the adapted design file and run summary are the local reference trail.

### Step 6 — Share results with the user

End the run with:
1. The Figma file URL (clickable).
2. A one-paragraph summary: screens designed, whether variations were included, pages/frames created.
3. The path to `Outputs/<run-slug>/` for the design file and summary.
4. A short menu of follow-ups:
   - Re-do a specific screen.
   - Add DP variations for screens that didn't have them.
   - Tweak the visual style / reference and re-run.
   - Adjust the adapted design file and regenerate.

---

## 7. Conventions the Agent Follows

- **One question per turn.** Never stack questions.
- **State assumptions, don't hide them.** When inferring from context, say so in one line before proceeding.
- **Read files, don't summarize from memory.** Prompt file and design files are long and precise — read fresh at each run.
- **Verify in Figma.** After designing a screen, confirm it rendered as intended using `get_screenshot` or `get_design_context` before moving to the next. But don't over-iterate — good enough is good enough for wireframes.
- **Preserve the separation.** Internal screen prompts describe the product. The design file describes the visuals. Claude merges them at the Figma API layer — the internal prompts must not contain tokens or spec details.
- **Sample data discipline.** Same entity = same values on every screen. Arithmetic consistency. Chronological timestamps.
- **Stay in agent mode until the run is complete.** If the user goes off-topic mid-run, answer briefly and return to the current step.
- **Don't spam chat.** Progress updates should be short. The wireframes are in Figma; the summary is local. Chat is for questions and status.

---

## 8. Repo Structure

```
autoagent-wireframes/
├── CLAUDE.md                          ← you are here
├── README.md                          ← human-facing quickstart
├── Prompts/
│   └── Wireframe_Generation_Prompt.md ← the "Experience Wireframing" play
├── Design System Guidelines/
│   ├── Web_Wireframes_Design.md       ← base design system for web/tablet
│   └── Mobile_Wireframes_Design.md    ← base design system for mobile
└── Outputs/
    └── <run-slug>/                    ← one folder per run
        ├── Wireframe_Web_Design.md    (or Wireframe_Mobile_Design.md)
        └── Run_Summary.md             ← includes Figma file URL
```

---

## 9. Fallbacks and Edge Cases

- **Figma MCP not connected** → stop the run. Do not attempt to proceed. See §4.
- **Prompt file missing or unreadable** → stop, tell the user to pull latest.
- **Both design files missing** → stop, tell the user to pull latest.
- **One design file missing but the user chose the other platform** → proceed.
- **Figma API call fails mid-run** → retry once; if it still fails, stop, report the error with the Figma file URL so the user can inspect what was built so far.
- **Workflow description too thin to extract must-haves** → ask targeted clarifying questions before entering Phase 1. Don't guess.
- **User changes platform mid-run** → re-read the other base design file, redo Phase 3 (adapted design file) and Phase 4 (Figma screens) for that platform. Do not silently mix outputs from two platforms.
- **User wants to append to an existing Figma file from a previous run** → use the file URL they provide, add new pages/frames named with the new flow, and note in the run summary that this is an appended run.
