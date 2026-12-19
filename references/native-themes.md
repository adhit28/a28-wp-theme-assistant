# Native PHP themes

Build classic WordPress themes with PHP and WordPress APIs. Keep template markup in PHP. No Timber, Twig, Composer or plugin installation is required for core rendering. Retain any existing project tooling.

## Template hierarchy and layout

Follow the [WordPress classic template hierarchy](https://developer.wordpress.org/themes/classic-themes/basics/template-hierarchy/). Keep a valid theme stylesheet header and index fallback. Add templates for requested content types rather than generating every possible template. Distinguish `front-page.php` from the posts index `home.php`.

For a template issue, trace the affected URL to the WordPress query type, then the most specific existing template and its fallback. Inspect both parent and child when `style.css` declares a parent. A specific parent template can take precedence over a more generic child template. If the active renderer is a block theme, preserve it and use the project's block-theme workflow for the requested change.

For a new standalone theme, start with `style.css` and `index.php`. Add `functions.php` for setup, `header.php` and `footer.php` for the shared shell, and only the templates needed for the requested routes. Load the shell with `get_header()` and `get_footer()`. Follow existing directories first. Where none exist, use `template-parts/` for reusable markup, `inc/` for setup or helpers as they grow and `assets/` for theme assets.

## Queries and components

Use the main Loop, template tags and native pagination for the current request. Scope any secondary `WP_Query` to the needed records. After a secondary loop that calls `the_post()`, use [wp_reset_postdata()](https://developer.wordpress.org/reference/functions/wp_reset_postdata/) to restore the main post. Avoid querying separately in every card.

Pass explicit values through [get_template_part()](https://developer.wordpress.org/reference/functions/get_template_part/) where supported. For example, call `get_template_part( 'template-parts/card', null, array( 'title' => get_the_title() ) );` inside the Loop. In `template-parts/card.php`, read `$args['title']`, handle missing values and escape at output. Keep the part independent of the field provider.

## Setup and output

Register theme support and menu locations on `after_setup_theme` using `add_theme_support()` and `register_nav_menus()`. Render menus with `wp_nav_menu()`. Use `wp_enqueue_style()` and `wp_enqueue_script()` on `wp_enqueue_scripts` with correct URLs, dependencies, and the existing versioning/build convention. Include `wp_head()`, `wp_body_open()`, and `wp_footer()`, language attributes, body classes, and normal content filtering.

Escape late by output context: HTML text, attributes, URLs, and allowed rich HTML require different handling. Translate interface strings using the theme text domain. Use attachment APIs for responsive media, and WordPress permalink/menu APIs instead of hardcoded local URLs or content IDs.

Preserve child-theme overrides, block editor support and existing `theme.json` settings. Check that editor content passes through `the_content()` once where applicable.

## Editable content

- **WordPress core.** Start with titles, featured images, excerpts, editor blocks, menus and taxonomies. For additional per-post values, reuse existing keys or register typed metadata with `register_post_meta()` and read with `get_post_meta()`. Supply an editor control when needed. For global settings, follow existing theme modifications or the Settings API. Keep ACF calls and field definitions out of core-only work.
- **Custom saves.** Follow the [WordPress meta box guide](https://developer.wordpress.org/plugins/metadata/custom-meta-boxes/). Check capabilities for the target object and verify the nonce. Skip autosaves, revisions and unrelated submissions. Validate and sanitize by type, distinguish missing inputs from intentional clearing and retain valid zero values.
- **Native PHP with ACF.** Follow the shared ACF guide for field contracts and missing dependencies. Prepare field values in PHP and pass them to the same PHP template parts. Never create two competing sources for a field.
