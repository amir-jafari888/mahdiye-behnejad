# Repository Agent Rules

For any task that changes how a page or component looks, feels, moves, or is interacted with, you MUST first read and apply `.agents/skills/ui-ux-pro-max/SKILL.md`. Follow its query contract and relevant references; do not substitute generic design intuition for the skill's searchable guidance.

The mandatory project-specific implementation rules are in `docs/UI-UX-DESIGN-RULES.md`. Read and obey that document before every UI/UX implementation. Every independently designed component requires three separate stylesheets under `assets/css/mobile/`, `assets/css/tablet/`, and `assets/css/desktop/`.

Do not make visual changes before completing the relevant audit and design-system search. Preserve existing PHP, booking, authentication, database, and admin behavior during visual-only work.