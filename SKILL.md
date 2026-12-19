---
name: a28-wp-theme-assistant
description: Build and refine custom WordPress themes using native PHP templates or Timber and Twig, with optional ACF in either workflow. Use for new themes, Figma implementation, template repairs, editable content and design fidelity. Detect the active renderer and field providers from the project. Excludes general WordPress administration and standalone plugin development.
---

# WP Theme Assistant

For existing themes, trace the affected page before editing. For a new theme, start with the requested stack and the supplied design.

## Establish scope and stack

Read project instructions and check the target theme, runtime and build commands. Detect the stack from the project unless the user specifies it. Check explicit directions against existing dependencies.

1. **Theme.** Identify the active parent and child theme for the target site. Use read-only theme and plugin status from an available WordPress runtime or configured WP-CLI when possible. Inspect the project's configuration, `style.css` headers, `functions.php`, includes and template hierarchy. Check template filters and overrides. Classic themes can also contain `theme.json`.
2. **Renderer.** Trace the route to its output, following wrappers and aliases. Check theme and project Composer manifests, locks and bootstrap for `timber/timber` and `twig/twig`, including legacy plugin loading. Confirm Timber via a reachable render call such as `Timber::render()` and the resolved view. Follow Twig loaders, extends and includes. A direct Twig environment can render without Timber. PHP emitting markup via the Loop or template parts indicates native rendering. Ignore unrelated vendor, inactive theme, example and generated files.
3. **Fields.** Trace field reads separately. Match helpers such as `get_field()` or `have_rows()` to the relevant field group, location and owner. Inspect `acf-json/`, PHP registrations, custom load paths and available editor or runtime evidence, including bundled or must-use plugins. ACF groups may live only in the database. Generic metadata calls such as `get_post_meta()` and `post.meta()` can read values owned by ACF. Check the key and owner before drawing conclusions. For new fields, follow comparable components in the active theme.
4. **Evidence.** Distinguish installed, active and actually used dependencies. Record the decisive file or call for each choice and mark unverified runtime availability. Proceed on clear code evidence even offline. Ask only if unresolved evidence changes the implementation or risks existing content.

## Scope the change

- **Focused repair.** Trace the affected template, helpers, styles and existing data. Reuse established values and conventions. Make the smallest correct change and verify affected behavior and fallbacks.
- **Component or template.** Map the design region to a reusable part, its data owner, field contract and responsive states. Check its other uses.
- **Content modeling.** Identify who edits each value, how it is stored, whether records are shared and what happens when fields are empty.
- **Full theme or redesign.** Establish shared tokens, content widths, gutters, spacing, typography and edge-to-edge sections. Build the shared shell before individual page templates.

Stay within the requested theme and pages. Theme activation, content imports, production deployment and Figma edits require authorization covering those actions. Honor existing explicit or clearly implied authorization for routine work.

## Choose one renderer per affected route

Choose before writing templates. Follow only the selected renderer guide for implementation. Apply the same choice to examples, shared components, fixes and tests.

- **Existing theme.** Follow the affected route. For a new route, follow comparable routes in the active theme. Preserve existing integration boundaries in mixed repositories. For standalone Twig, block themes or other renderers, follow their existing workflow without importing either guide below.
- **New theme.** Honor the requested stack. “Timber” selects Timber with Twig. “Native”, “normal method”, “without Timber or Twig” and “PHP + ACF” select classic PHP templates. Default to classic PHP with WordPress core when unspecified. If only ACF is requested for a new theme, use PHP and ACF.
- **Conflicts.** If the request conflicts with the active renderer and migration intent is unclear, clarify the target before changing that route. For an explicit migration, trace the old contracts and implement the requested target only. Preserve stored data. Never create parallel implementations or switch renderers to work around missing dependencies.

| Selected workflow | Implementation |
| --- | --- |
| [Native PHP](references/native-themes.md) | Use the Loop, template tags and PHP template parts. Keep Timber classes, Twig views and new rendering dependencies out of this path. |
| [Timber and Twig](references/timber.md) | Use the installed Timber version for context and rendering. Keep presentation in Twig, including layouts and partials. Keep WordPress hooks and data preparation in PHP. Do not add PHP markup templates or a native fallback. |

## Match the design

For design-led work, follow the [Figma workflow](references/figma-workflow.md). Use available connectors or authorized browser tools. Record the relevant revision, desktop and mobile frames and any approved exception from another variant. Preserve specified components, styles, states, proportions and relationships. Label responsive inferences where designs are missing.

For exact fidelity, trace each new or changed asset to its original node, exact export or confirmed existing equivalent. Use screenshots and written briefs within their evidence limits. Identify affected elements and unavailable measurements or assets. Request access or an exact export for missing required evidence while continuing independent work. Explain deviations needed for accessibility or functionality.

Implement live text, semantic HTML, responsive images and layouts. Avoid full-page screenshot implementations and page-wide absolute positioning. Use the existing build pipeline and CSS conventions. Add tooling only when justified. Give changed assets semantic names, verify file types and rendered dimensions, and keep source originals outside the deployed bundle where supported. Deliver assets through the actual deployment workflow.

## Preserve editorial ownership

Use native titles, content, excerpts, media, menus and taxonomies where appropriate. Preserve existing WordPress and ACF values and ownership for copy, images, links and repeated items. Use the design for layout, theme-owned decoration and fixed translated interface text. Seed mock editorial content only with approval.

Choose fields independently of rendering. Use WordPress core for “no plugins” or “core only”. Preserve existing field ownership and flag any conflicting dependency before replacing it. Use [ACF content modeling](references/acf-content.md) only when ACF is requested or established for the relevant content or comparable new fields. For ACF, define types, stable keys, locations, return formats, requiredness and empty behavior before connecting templates. Keep styling in the theme unless editors need controls. Prefer structured template fields. Use Groups or Repeaters for parent-owned rows and native records or custom post types with queries or relationships for independent publishing or reuse. Choose Flexible Content or ACF blocks only for deliberate editorial needs.

For ACF work, verify the installed edition supports requested features. Keep license keys, secrets and commercial plugin code out of the theme. Preserve required copyright and license notices. Handle missing content with safe fallbacks, disabled actions or documented placeholders where appropriate. Preserve intentional geometry and valid zero values. Never invent URLs, claims, production copy or assets.

## Shared implementation rules

Preserve project tooling. Check installed versions and official documentation for version-sensitive APIs in the selected stack. Verify any required plugin capabilities.

Fetch and normalize data in PHP. Render through the selected workflow. Avoid repeated component queries and unnecessary abstractions. Preserve integration hooks, template hierarchy, content filters, plugin compatibility, translations and keyboard access. Escape output for its context, including ACF and Twig values. Keep persistent content types and business behavior in the project’s plugin layer where available. Avoid incidental plugin creation or relocation.

For every new file, follow project instructions, tooling and nearby examples for naming and placement. Reuse folders and leave unrelated files in place.

Keep temporary exports, drafts and captures outside the project and web root in a private task folder. Redact private content, credentials and machine paths from shared examples and evidence. Reuse the project’s existing external report folder and layout across skills. Otherwise save requested HTML reports under the sibling `<project>-reports/wp-theme/YYYY-MM-DD/` with unique names. Exclude review files from commits, theme packages and deployments.

## Verify and hand off

Read [verification](references/verification.md) for completion checks. Exercise affected routes and template fallbacks. Scale checks to the changed surface.

- Match the supplied frames at their viewport sizes and states, then inspect intermediate widths and realistic long content. Verify container alignment, responsive geometry and asset loading.
- Check optional or missing content, field contracts and safe links. Verify editor save and preview when authorized and available.
- Exercise relevant interactions, keyboard focus, accessibility relationships, disabled or pending actions and error paths. Check runtime logs and browser errors where available.

Correct in-scope mismatches. When rendering is unavailable, complete feasible work and static checks. Briefly identify the renderer and field provider with supporting evidence. Report implemented pages, editorial controls, actual static, runtime, editor and visual checks, remaining gaps or deviations and build or deployment dependencies.
