# UI/UX Design Rules — Mahdiye Behnejad

These rules are mandatory for every visual design, UI implementation, redesign, responsive adjustment, and UX review in this repository.

## 1. Mandatory skill
- Use the vendored **UI UX Pro Max** skill before making any UI/UX decision or changing visual interface code.
- Skill entry point: `.agents/skills/ui-ux-pro-max/SKILL.md`.
- Follow its Query Contract: generate a design system for a new page or system-wide visual direction; use focused domain searches for isolated UX concerns; use stack guidance only after identifying the actual project stack.
- This project is plain PHP-rendered HTML/CSS with Bootstrap and Swiper. Do not pretend it is a Tailwind or Laravel application. Use the closest applicable HTML/CSS guidance and adapt it to the actual codebase.
- For the initial visual direction, run the skill's design-system search for a Persian RTL beauty salon / beauty services booking website and persist the approved design system under `design-system/mahdiye-behnejad/`. The current CLI rejects `--rtl` together with `--design-system`; therefore run separate `--domain style --rtl` and `--domain product --rtl` searches, then inspect each result's `rtl_level` before approving the design direction.
- Read relevant UX/accessibility guidance and verify recommendations against the actual implementation. Never invent search results or blindly copy a generic template.
- Keep upstream attribution and MIT license notice. Upstream source: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill

## 2. Mandatory three-file responsive CSS architecture
Every page section, component, or independently designed UI unit MUST have three separate stylesheet files:

- Mobile: `assets/css/mobile/<component>-mobile.css`
- Tablet: `assets/css/tablet/<component>-tablet.css`
- Desktop: `assets/css/desktop/<component>-desktop.css`

Examples: `hero-mobile.css`, `hero-tablet.css`, `hero-desktop.css`.

Rules:
1. Never combine mobile, tablet, and desktop component styles in one component stylesheet.
2. Never put component-specific responsive overrides in a shared catch-all stylesheet.
3. Each file must contain the actual layout and styling decisions for its viewport range, not empty placeholders.
4. Shared design tokens, font-face declarations, true global resets, and genuinely cross-device primitives may live in shared global files such as `assets/css/settings.css`. This exception must not be used to move component styles out of their three files.
5. Define one consistent breakpoint contract in the global stylesheet and use it across all three stylesheet groups.
6. Load the appropriate viewport stylesheet at the entry point or use a clearly documented media-query import strategy. Avoid duplicate rules and specificity wars.
7. Scope selectors to their component; avoid broad selectors that unintentionally affect unrelated pages.
8. Tablet is a first-class layout target, not merely a scaled mobile or desktop layout.
9. The canonical directory is `tablet`. The legacy misspelled `assets/css/tbalet/` directory is deprecated and must not receive new files. Migrate existing contents only during a dedicated, audited CSS migration.
10. If a component genuinely needs no viewport-specific difference, its corresponding file must explicitly document that decision with a concise comment and contain no unnecessary duplicate rules.

## 3. Required workflow
1. AUDIT: inspect relevant PHP partial/page, CSS imports, JavaScript behavior, assets, routes, and backend/data dependencies. Preserve existing behavior unless explicitly asked to change it.
2. DESIGN: invoke UI UX Pro Max; run the relevant design-system search and targeted UX/RTL/stack searches.
3. SPECIFY: define component structure, behavior at mobile/tablet/desktop, states, accessibility, and design tokens before coding.
4. IMPLEMENT: create/update all three independent CSS files for every changed component. Keep PHP/business logic out of scope unless required and audited.
5. VERIFY: inspect at minimum 375px mobile, 768px tablet, 1024px and 1440px desktop; check RTL, overflow, typography, contrast, keyboard focus, touch targets, reduced motion, and loading/empty/error states where relevant.
6. REGRESSION: verify affected navigation, forms, booking flow, authentication, galleries/swipers, and admin behavior.
7. REPORT: list changed files, skill searches used, checks performed, failures, and remaining risks. Never claim a test passed unless it was actually run.

## 4. Non-negotiable quality gates
- No horizontal overflow at supported viewport sizes.
- No inaccessible icon-only controls; provide accessible names.
- Visible keyboard focus and semantic HTML.
- Text contrast must meet WCAG AA for normal text.
- Touch targets should be at least 44×44 CSS pixels where practical.
- Respect `prefers-reduced-motion`.
- Avoid emoji as interface icons; use a consistent icon system or inline SVG.
- Preserve Persian content, RTL direction, and correct bidirectional handling of Latin strings.
- Do not use placeholder contact details, dead `#` links, or fabricated business information.
- Do not introduce a framework, CSS preprocessor, or dependency without explicit need and approval.
- Do not redesign or modify backend logic as part of a visual-only task.

## 5. Definition of done
A UI task is not complete until relevant skill guidance has been consulted, all three responsive stylesheet files exist and contain intentional viewport-specific implementation, visual/accessibility checks have been performed, and existing critical flows have been regression-checked.
