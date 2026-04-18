# Outputs

This folder is where Claude writes local artifacts from wireframe generation runs. Each run gets its own subfolder named with a short kebab-case slug derived from the product + flow (e.g., `medconnect-checkin/`, `fleet-patch-management/`).

**The wireframes themselves live in Figma, not here.** Only two local artifacts are kept per run:

- `Wireframe_Web_Design.md` or `Wireframe_Mobile_Design.md` — the design system adapted for this specific workflow (Phase 3 of the play).
- `Run_Summary.md` — product, flow, platform, screen count, date, inputs used, Refero connection status, and the **Figma file URL**.

Internal working artifacts (Product Brief, Inspiration Brief, individual screen prompts) are not saved locally. They are intermediate inputs Claude uses when designing in Figma, not deliverables for the user.

This file is just a placeholder so the folder exists in the repo. You can delete it once real runs start appearing here.
