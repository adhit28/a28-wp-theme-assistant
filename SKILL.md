---
name: a28-wp-theme-assistant
description: Build and refine custom WordPress themes primarily from Figma designs, using Timber, Twig, and ACF or native PHP templates. Use for Figma-to-WordPress implementation, custom theme templates, editable content modeling, and design fidelity fixes. Preserve existing theme stacks; not a general WordPress administration or plugin-development skill.
---

# WP Theme Assistant

Part of the `a28` custom skill set, maintained by adhit28.

Build faithful, editable WordPress themes from supplied designs. Maintain existing themes using their renderer, editorial model and tooling. Read the references relevant to the current phase.

## Establish scope and stack

Inspect repository instructions, the actual theme directory, active theme, affected routes, runtime, compatibility, plugins, dependency locks and asset commands before selecting an approach or asking for inputs. Check the theme header and parent `Template` in `style.css`, bootstrap in `functions.php`, `composer.lock`, HTML templates and `theme.json`. Confirm which files render the route. Repositories can contain multiple themes and classic themes may use `theme.json`.

- **Focused repair.** Trace the affected template, helpers, styles and existing data. Reuse established values and conventions. Make the smallest correct change and verify affected behavior and fallbacks.
- **Component or template.** Map the design region to a reusable part, its data owner, field contract and responsive states. Check its other uses.
- **Content modeling.** Identify who edits each value, how it is stored, whether records are shared and what happens when fields are empty.
- **Full theme or redesign.** Establish shared tokens, content widths, gutters, spacing, typography and edge-to-edge sections. Build the shared shell before individual page templates.

Preserve the installed renderer and tooling unless a migration is requested. For new projects prefer Timber v2, Twig and ACF where compatible. Interpret “normal method” as classic PHP templates with optional ACF. Avoid implicit page builders, block-theme switches or migrations.

Stay within the requested theme and pages. Theme activation, content imports, production deployment and Figma edits require authorization covering those actions. Honor existing explicit or clearly implied authorization for routine work.

## Match the design

For design-led work, follow the [Figma workflow](references/figma-workflow.md). Use available connectors or authorized browser tools. Record the relevant revision, desktop and mobile frames and any approved exception from another variant. Preserve specified components, styles, states, proportions and relationships. Label responsive inferences where designs are missing.

For exact fidelity, trace each new or changed asset to its original node, exact export or confirmed existing equivalent. Use screenshots and written briefs within their evidence limits. Identify affected elements and unavailable measurements or assets. Request access or an exact export for missing required evidence while continuing independent work. Explain deviations needed for accessibility or functionality.

Implement live text, semantic HTML, responsive images and layouts. Avoid full-page screenshot implementations and page-wide absolute positioning. Use the existing build pipeline and CSS conventions. Add tooling only when justified. Give changed assets semantic names, verify file types and rendered dimensions, and keep source originals outside the deployed bundle where supported. Deliver assets through the actual deployment workflow.

## Preserve editorial ownership

Use native titles, content, excerpts, media, menus and taxonomies where appropriate. Preserve existing WordPress and ACF values and ownership for copy, images, links and repeated items. Use the design for layout, theme-owned decoration and fixed translated interface text. Seed mock editorial content only with approval.

For editable fields follow [ACF content modeling](references/acf-content.md). Define types, stable keys, locations, return formats, requiredness and empty behavior before connecting templates. Keep styling in the theme unless editors need controls. Prefer structured template fields. Use Groups or Repeaters for parent-owned rows and native records or custom post types with queries or relationships for independent publishing or reuse. Choose Flexible Content or ACF blocks only for deliberate editorial needs.

Verify the installed ACF edition supports requested features. Exclude licenses, secrets and commercial plugin code from the theme. Handle missing content with safe fallbacks, disabled actions or documented placeholders where appropriate. Preserve intentional geometry and valid zero values. Never invent URLs, claims, production copy or assets.

## Render with the existing stack

Use the [Timber workflow](references/timber.md) or [native theme workflow](references/native-themes.md) as applicable. Check installed versions and official WordPress, Timber, Twig and ACF documentation for version-sensitive APIs. Keep Timber v1 constructors separate from v2 factories. Verify plugin capabilities.

Fetch and normalize data in PHP. Present it in Twig or template parts. Avoid repeated component queries and unnecessary abstractions. Preserve integration hooks, template hierarchy, content filters, plugin compatibility, translations and keyboard access. Escape output for its context, including ACF and Twig values. Keep persistent content types and business behavior in the project’s plugin layer where available. Avoid incidental plugin creation or relocation.

For every new file, follow project instructions, tooling and nearby examples for naming and placement. Reuse folders and leave unrelated files in place.

Keep temporary exports, drafts and captures in a private task folder outside the project and web root. Reuse the project’s existing external report folder and layout across skills. Otherwise save requested HTML reports under the sibling `<project>-reports/wp-theme/YYYY-MM-DD/` with unique names. Exclude review files from commits, theme packages and deployments.

## Verify and hand off

Read [verification](references/verification.md) for completion checks. Exercise affected routes and template fallbacks. Scale checks to the changed surface.

- Match the supplied frames at their viewport sizes and states, then inspect intermediate widths and realistic long content. Verify container alignment, responsive geometry and asset loading.
- Check optional or missing content, field contracts and safe links. Verify editor save and preview when authorized and available.
- Exercise relevant interactions, keyboard focus, accessibility relationships, disabled or pending actions and error paths. Check runtime logs and browser errors where available.

Correct in-scope mismatches. When rendering is unavailable, complete feasible work and static checks. Report implemented pages, editorial controls, actual static, runtime, editor and visual checks, remaining gaps or deviations and build or deployment dependencies.
