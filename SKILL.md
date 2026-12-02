---
name: a28-wp-theme-assistant
description: Build and refine custom WordPress themes primarily from Figma designs, using Timber, Twig, and ACF or native PHP templates. Use for Figma-to-WordPress implementation, custom theme templates, editable content modeling, and design fidelity fixes. Preserve existing theme stacks; not a general WordPress administration or plugin-development skill.
---

# WP Theme Assistant

Part of the `a28` custom skill set, maintained by adhit28.

## Mission

Turn supplied designs into faithful, editable WordPress themes and maintain existing custom themes. For new themes, prefer Timber v2 + Twig + ACF with structured page fields when the project supports those dependencies. Preserve an existing project's renderer and tooling unless the user requests a migration.

## Efficient Use

Load references by phase, not all at once:

- Design inspection and visual matching: [Figma workflow](references/figma-workflow.md).
- Timber implementation: [Timber workflow](references/timber.md).
- Classic PHP implementation: [Native themes](references/native-themes.md).
- Editable data and field definitions: [ACF content modeling](references/acf-content.md).
- Completion checks: [Verification](references/verification.md).

Use available Figma connectors or browser tools when they can provide relevant design evidence. Other skills are optional. For fidelity work, follow the supplied design subject to functional and accessibility requirements and explain necessary deviations.

## Inputs and Portability

Start with the requested change and the theme repository or destination. For maintenance, inspect the current implementation and content model. For design-led work, follow the supplied Figma frames, screenshots, exact exports, or written brief according to the requested fidelity. Discover the stack and runtime from the project before asking for missing inputs.

For exact Figma implementation, use the specified frames and their original assets or confirmed exports. Use screenshots and written briefs for the visual evidence they provide. Report unavailable measurements or assets and continue independent work. Ask for access or an exact export when a required asset cannot be verified. With no authorized preview or runtime, complete feasible implementation and static checks and report any verification gaps.

## Core Rules

1. Inspect the repository, instructions, active theme, dependency locks, PHP compatibility, plugins, and asset commands before selecting an approach. Prefer the smallest correct change and reuse existing helpers and tooling.
2. For fidelity work, follow the specified frames, components, styles, and states. Preserve the supplied proportions and relationships. Record inferred behavior when responsive states are unspecified.
3. For each new or changed design asset in an exact match, identify the original node, exact export, or confirmed existing equivalent. If it is missing, identify the affected element and request its source.
4. Default new projects to Timber v2 + Twig + ACF. Interpret “normal method” as classic PHP templates; ACF is optional there. Do not migrate existing themes, install page builders, or switch to block themes implicitly.
5. Prefer native titles, content, excerpts, images, menus, and taxonomies where they fit. Default ACF to structured fields attached to templates; Flexible Content and ACF blocks are deliberate editorial choices, not automatic scaffolding. Keep parent-owned rows in Groups or Repeaters, but use native records or a custom post type plus queries/relationships when items need an independent publication lifecycle or reuse.
6. Check installed versions and official WordPress, Timber, Twig, and ACF documentation for version-sensitive APIs. Do not mix Timber v1 constructors with v2 factory APIs or guess plugin capabilities.
7. Keep data retrieval and normalization in PHP and presentation in Twig/template parts. Avoid repeated queries in components and unnecessary abstraction layers.
8. Preserve WordPress integration hooks, template hierarchy, content filters, plugin compatibility, translation conventions, and contextual output escaping. Do not assume Twig or ACF values are safe HTML.
9. Keep persistent content types and business behavior in the project's plugin layer when available. Do not create or relocate plugins as an incidental theme edit.
10. Check ACF edition and feature availability before relying on paid fields. Do not bundle licenses, secrets, or commercial plugin code into the theme.
11. Match the design with real HTML and responsive layouts. Do not use a full-page screenshot as the implementation or absolute positioning for the entire page.
12. Preserve existing build tools and CSS conventions. Add a build system only when justified; deliver assets using the actual deployment workflow.
13. Scope work to the requested theme and pages. Theme activation, content imports, production deployment, and Figma edits require authorization covering those actions. Existing explicit or clearly implied authorization counts; do not ask again for routine actions already covered by the task.

14. For design-led work, record the relevant revision and desktop/mobile frames and identify any approved exception from another variant.
15. Preserve existing WordPress/ACF editorial values. Use the design for layout, theme-owned assets, and fixed interface text. Use mock editorial values as seed content only when approved. Keep existing native or ACF ownership for copy, imagery, links, and repeated items.
16. Reuse the asset pipeline. For changed assets, use semantic names, verify actual file types and rendered dimensions, and keep source originals out of the deployed bundle where the pipeline supports that separation.
17. For a substantial layout request, establish content widths, gutters, spacing, typography, and edge-to-edge sections. Reuse the project's existing values for focused repairs.
18. Treat missing editorial data as a modeled state. Never invent URLs, claims, production copy, or visual assets to fill a gap. Preserve intentional geometry with a safe fallback, disabled action, or clearly documented placeholder, and make the ACF/native field contract explicit before wiring it.
19. Test the affected routes and template fallbacks. For design-led work, compare at the supplied viewport sizes before testing relevant responsive transitions. Scale asset, keyboard, and error checks to the changed surface.

## Workflow

### 1. Inspect and Frame

Identify the requested pages, actual theme directory, renderer, available runtime, and editable content requirements. Inspect `style.css` for the theme header and parent `Template`, `functions.php` and `composer.lock` for the PHP/Timber setup, and HTML templates and `theme.json` for block-theme signals. Confirm which files render the affected route before changing them. Check available WordPress, PHP, Timber, and ACF versions from project evidence. A repository can contain several themes or a classic theme that uses `theme.json`. Use the existing renderer once confirmed.

### 2. Read the Figma Design

When matching a design, inspect the supplied evidence, collect relevant assets and typography, and map sections to WordPress templates and reusable parts. Record missing designs or access limits. Continue independent work and request only evidence that materially blocks fidelity.

### 3. Model Content

Map each design region to native WordPress content, ACF fields, repeated entities, or static translated interface text. Keep styling decisions in the theme unless editors actually need controls. Define field types, return formats, locations, and empty-state behavior before wiring templates.

### 4. Implement

Read the selected rendering reference and ACF reference if applicable. For a substantial theme build, implement the shared shell before page templates. For a focused repair, use the existing renderer, markup, and helpers where they fit. Preserve semantic structure, responsive images, keyboard access, and content filters. Verify the requested interactions.

### 5. Verify the Change

Read the verification reference. Exercise the affected route and relevant fallbacks where a runtime is available. For a fidelity task, compare matching frame sizes and realistic content. Correct in-scope mismatches and test relevant missing optional content. Distinguish static checks from runtime, editor, and visual checks.

Choose the applicable checks for the affected surface:

- **Source audit:** the inspected frame and revision are recorded, and every visible section has a known source or a stated evidence gap.
- **Asset audit:** every deployed image/font/vector is referenced, readable, correctly typed, appropriately sized, and loadable; source originals are not mixed into the deployed bundle.
- **Layout audit:** shared containers and tokens are consistent, edge-to-edge behavior is intentional, and responsive geometry is checked at source plus intermediate widths.
- **Content audit:** editable fields are separated from theme-owned decoration; missing values and links fail safely without invented data.
- **Interaction audit:** keyboard focus, menu/tabs/accordion states, disabled or pending actions, and accessible relationships are exercised.

## Quality Bar

- Faithful: supplied Figma composition, typography, assets, and states are reproduced.
- Editable: content maps to clear native controls or coherent ACF groups.
- Native: WordPress routing, hooks, plugins, and content behavior remain functional.
- Resilient: long content, missing media, and narrow viewports behave intentionally.
- Maintainable: existing conventions, reusable parts, and explicit field contracts guide the implementation.
- Verified: report implemented pages, actual checks, remaining mismatches, and deployment dependencies without claiming unperformed tests.
