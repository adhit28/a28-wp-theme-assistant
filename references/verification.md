# Theme verification

Scale checks to changed behavior and available runtime. Fix observed defects before handing off; clearly report checks blocked by missing WordPress, design access, or dependencies.

Use an available preview. Start a local server only when explicitly requested.

## Static and build checks

- Run PHP syntax checks on changed PHP files and existing relevant lint/build commands. Confirm asset manifests and any existing Composer bootstrap match deployment. Do not invent a test framework solely for a minor edit.

Recheck the changed route against its original render path and field ownership, accounting for any requested migration. For standalone Twig, verify the existing loader and view without assuming Timber.

- **Native PHP** — Trace the hierarchy to PHP parts. Check the diff for accidental Timber calls, Twig files or new rendering dependencies. Verify secondary loops leave the main post intact.
- **Timber** — Trace the PHP context through Timber to the Twig layout and includes. Validate changed Twig with installed tooling or rendering. Check for duplicate PHP markup or a second fallback renderer.
- **Core only** — Check that changed features require no plugin functions or field definitions. Use a plugin-free test environment when available. Leave the user's plugin settings untouched.
- **ACF** — Check changed definitions parse and have stable unique keys, intended locations and matching return formats. Exercise missing optional values without changing the renderer.

## WordPress behavior

- Exercise requested pages and relevant fallbacks: front page versus blog index, single/page, archives, search results/no results, pagination, and 404 where affected.
- For optional text, check missing, empty and whitespace-only values, a valid “0” and text containing HTML characters. Verify the resulting markup and escaping.
- Verify registered menus, links, calls to action, content filtering, plugin hooks, responsive images, and missing optional fields/media.
- When authorized in a local/test runtime, verify changed editor controls appear in the correct editor, save content, and preview the rendered result. Avoid production content edits as testing.
- Check PHP logs and browser console/network failures. Verify missing required dependencies fail with an actionable message rather than an undefined class/function fatal.

## Design and usability

- Compare rendered screenshots with the relevant Figma frames at matching sizes and content. Check typography, layout, spacing, crop, assets, and specified interaction states.
- Check narrow and wide widths, long headings, empty optional sections, keyboard navigation, focus visibility, semantic controls, and horizontal overflow.
- Use existing browser tools and project browser versions. For Puppeteer on macOS prefer the project's matching Headless Shell with `headless: 'shell'` unless a different browser is explicitly required. Do not set a global browser executable. If sandbox startup is blocked, request narrow test permission instead of repeated launches or weakening application security.

## Handoff

Name the renderer and field provider, cite the decisive file or call and distinguish code evidence from runtime confirmation. Summarize pages/components delivered, how editors change their content, tested behavior, remaining design deviations, and installation/build dependencies. State separately if editor save/preview or visual comparison could not be performed. Do not activate or deploy a theme outside the user's authorization.
