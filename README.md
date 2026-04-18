# Autoagent — Wireframe Generation

Turn a User Workflow description into wireframes **designed directly in Figma** by Claude — using Claude Code in VS Code as the agent and Figma MCP as the rendering backend.

You clone this repo, open Claude Code in VS Code, connect Figma MCP, describe your workflow, type **"Create wireframes"**, and Claude builds the wireframes for every screen in your flow directly inside Figma.

---

## How It Works

For each screen in your workflow, Claude does two things **in parallel**:

1. **Internally generates a screen prompt** — a product description of the screen (what data, what actions, what behavior), following the Experience Wireframing play in `Prompts/`.
2. **Designs that screen in Figma via Figma MCP** — using the screen prompt as the *what* and the base design system file (`Web_Wireframes_Design.md` or `Mobile_Wireframes_Design.md`) as the *how* (tokens, components, layout).

You never have to paste prompts into another tool. Claude is the designer. The wireframes live in Figma when it's done.

---

## Quickstart

### 1. Clone the repo

```bash
git clone <this-repo-url>
cd autoagent-wireframes
```

### 2. Connect Figma MCP

This workflow **requires Figma MCP**. In Claude Code, add the Figma MCP server (https://mcp.figma.com/mcp) and authenticate with your Figma account.

If Figma MCP isn't connected when you start a run, Claude will stop immediately and ask you to connect it first.

### 3. Open the repo in VS Code

```bash
code .
```

Open the Claude Code chat panel. Claude auto-reads `CLAUDE.md` — that's the file that tells Claude what this workspace does and how to behave.

### 4. Start a run

In chat, paste your UX workflow description and include the trigger phrase **"Create wireframes"**. Example:

> I have a workflow for a patient self check-in app. 5 screens: Home → Identity Confirmation → Insurance Verification → Symptoms → Check-In Confirmed. It's a mobile app called MedConnect for a user named Priya Sharma.
>
> **Create wireframes.**

Claude will:

1. Verify Figma MCP is connected.
2. Read the wireframe generation play from `Prompts/Wireframe_Generation_Prompt.md`.
3. Ask your inputs one question at a time (platform, persona, target tool, DP variations, Figma file destination, etc.).
4. Optionally research real product references via Refero MCP if connected (see below).
5. Read the correct base design file from `Design System Guidelines/` based on your platform.
6. Create a new Figma file (or use one you provide) and design every screen inside it.
7. Write the adapted design system file and a run summary into `Outputs/<your-run-slug>/`.

### 5. Review in Figma

Open the Figma file link Claude gives you at the end of the run. Each screen is a named frame; if you opted in to DP variations, those are separate frames per screen. A connection map (FigJam flow or text frame) shows how screens connect.

---

## Repo Structure

```
autoagent-wireframes/
├── CLAUDE.md                          # Agent instructions (read by Claude Code automatically)
├── README.md                          # This file
├── Prompts/
│   └── Wireframe_Generation_Prompt.md # The "Experience Wireframing" play
├── Design System Guidelines/
│   ├── Web_Wireframes_Design.md       # Base design system for web / tablet
│   └── Mobile_Wireframes_Design.md    # Base design system for mobile
└── Outputs/
    └── <run-slug>/                    # One folder per run
        ├── Wireframe_Web_Design.md    # (or Wireframe_Mobile_Design.md)
        └── Run_Summary.md             # Includes the Figma file URL
```

**What's in Figma vs. what's local:**

| Artifact | Lives in |
|---|---|
| The wireframes themselves (screens, frames, components) | Figma |
| Connection map / flow diagram | Figma (as a FigJam flow or text frame) |
| Adapted design system file for this specific workflow | `Outputs/<run-slug>/` |
| Run summary with Figma URL, inputs used, screen count | `Outputs/<run-slug>/Run_Summary.md` |

Internal working artifacts — the Product Brief, Inspiration Brief, individual screen prompts — are **not saved locally**. They're intermediate inputs Claude uses to design in Figma, not outputs for you to consume.

---

## Triggers

| Trigger phrase (case-insensitive) | What it runs |
|---|---|
| `create wireframes` | The Experience Wireframing play in `Prompts/Wireframe_Generation_Prompt.md` |

Add new triggers by dropping a new prompt file into `Prompts/` and adding a row to the trigger table in `CLAUDE.md`.

---

## Required: Figma MCP

Figma MCP is **mandatory** for this workflow — the agent uses it to create the Figma file and design every screen. Without it, the run stops immediately.

Set it up once:
1. In Claude Code settings, add MCP server: `https://mcp.figma.com/mcp`.
2. Authenticate with your Figma account.
3. Confirm the connection shows tools like `create_new_file`, `use_figma`, `get_design_context`, `search_design_system`.

---

## Optional: Refero MCP for richer design research

[Refero MCP](https://refero.design/mcp) gives the agent access to 128,000+ real product screens and 9,000+ user flows. When connected, Claude researches real shipped UX patterns for each screen archetype in your flow before designing in Figma, and cites specific products in the Inspiration Brief.

**Without Refero**, runs still work — Claude uses general design knowledge instead and describes patterns abstractly ("split-view list + detail, common in enterprise ticketing tools") rather than naming specific products.

To connect: add https://refero.design/mcp as an MCP server in Claude Code and authenticate.

---

## Inputs the agent will ask for

**Required** (run blocks until given):
- The workflow — screens with numbers, names, goals, descriptions, CTAs, Design Problems (DPs), Design Opportunities (DOs).
- Product context — name, domain, one-line description, primary user role.
- Platform — Web / Mobile / Tablet.

**Repo-specific question:**
- New Figma file or an existing file URL? (Default: new file in your Figma drafts.)

**Nice-to-have** (asked one at a time; skippable):
- Target AI prototyping tool style (default: tool-agnostic).
- Visual reference / style direction.
- User persona details.
- Ecosystem map / data entities.

**Yes/no choices** (asked explicitly):
- Generate 3 design variations per Design Problem? (default: No — base only.)
- Include sample data? (default: Yes.)
- Include navigation context? (default: Yes.)

---

## Design System Guidelines

The two files in `Design System Guidelines/` are **grayscale wireframe-fidelity** design systems. They define the tokens Claude applies in Figma — colors, typography, spacing, borders, radius, shadows, layout grid, accessibility. When you move to high-fidelity, replace the grayscale color values with your brand palette — the token names stay the same.

- `Web_Wireframes_Design.md` — desktop-first, responsive down to 375px.
- `Mobile_Wireframes_Design.md` — iOS + Android mobile.

Edit these files to encode your team's conventions (preferred component library, navigation patterns, accessibility baseline). Claude picks up changes on the next run.

---

## Adding new agent workflows

1. Drop a new prompt markdown file into `Prompts/` — e.g. `User_Workflow_Prompt.md`, `Persona_Prompt.md`.
2. In `CLAUDE.md`, add a row to the trigger table pointing your new trigger phrase at the new file.
3. (Optional) Add supporting reference files in a new top-level folder.
4. Commit, push. Collaborators pull and use the new trigger immediately.

---

## Tips for better results

- **Be specific about each screen.** More detail (data shown, CTAs, error/empty states) → better wireframes.
- **Describe Design Problems as "How Might We..." statements.** Enables targeted variations when you opt in.
- **Give a visual reference.** Even "clean SaaS like Linear" or "warm consumer app like Calm" significantly improves quality.
- **Iterate in place.** After the run, ask Claude to tweak specific screens in Figma. It still has the design file and run context.
- **Keep the design files up to date.** The design system files in `Design System Guidelines/` are the visual source of truth. Evolve them over time as your team's conventions evolve.

---

## License

Add your own license here.
