# Repository Agent Rules

For any task that changes how a page or component looks, feels, moves, or is interacted with, you MUST first read and apply `.agents/skills/ui-ux-pro-max/SKILL.md`. Follow its query contract and relevant references; do not substitute generic design intuition for the skill's searchable guidance.

The mandatory project-specific implementation rules are in `docs/UI-UX-DESIGN-RULES.md`. Read and obey that document before every UI/UX implementation. Every independently designed component requires three separate stylesheets under `assets/css/mobile/`, `assets/css/tablet/`, and `assets/css/desktop/`.

Do not make visual changes before completing the relevant audit and design-system search. Preserve existing PHP, booking, authentication, database, and admin behavior during visual-only work.
Before any visual implementation, record the exact UI UX Pro Max commands executed, the top relevant result and its RTL compatibility, and the resulting design decisions in the PR description or a design audit note. For a system-wide redesign, the generated `design-system/mahdiye-behnejad/MASTER.md` must exist and be reviewed before component CSS is changed. If the skill cannot be executed or returns no relevant result after one retry, stop and report the blocker; do not claim the design was skill-driven.
