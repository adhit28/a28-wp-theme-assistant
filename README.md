# A28 WP Theme Assistant

Build and maintain WordPress themes from Figma frames, screenshots or a written brief. For existing themes, describe the change you want. The skill follows the page from its WordPress template to the markup and checks where editors manage the content.

## How it chooses a template

| What the page uses | Where changes go |
| --- | --- |
| Classic WordPress | PHP templates and template parts |
| Timber | PHP for context, Twig for layouts and components |
| Standalone Twig | The theme’s own loader and Twig views |
| Block theme | Existing block templates and parts |

The page determines the workflow. A PHP file may hand off to Timber, and a project can include Twig for an unrelated plugin. ACF is a separate choice. The skill checks field definitions and usage before changing how a value is read or saved.

New themes default to classic PHP and WordPress core. Request Timber, ACF or both when you need them. For a migration, specify the target stack.

## Installation

Copy `a28-wp-theme-assistant/` into `$CODEX_HOME/skills/` (usually `~/.codex/skills/`). Keep `SKILL.md`, `references/` and `agents/` together. Back up local customizations before replacing an existing copy. Reload the Codex session if the skill does not appear.

Other tools that support `SKILL.md` can use the same directory. Follow the tool’s own installation and invocation conventions. Only Codex needs `agents/openai.yaml` for the display name and starter prompt.

## Examples

Open the theme project and give the skill a page and a change to make.

```text
Use $a28-wp-theme-assistant to hide the homepage subtitle when the
editor clears it. Keep the existing field and check the mobile layout.
```

```text
Use $a28-wp-theme-assistant to build a new native PHP theme from
these Figma frames. Use ACF for the optional hero image and link.
```

```text
Use $a28-wp-theme-assistant to build a new Timber theme with Twig
and ACF. Share the hero between the homepage and the about page.
```

```text
Use $a28-wp-theme-assistant to compare the homepage with these
desktop and mobile frames. Report differences without editing files.
```

## Verification

Direct Figma inspection requires access to the relevant frames. Exports also work. Supply mobile designs when available so the layout can be checked against them.

The skill can trace code without a running site. Rendering and editor checks require a compatible WordPress environment with the theme’s dependencies. New Timber projects need Composer support. ACF features depend on the installed edition. The skill reports which checks ran and which still need a working preview or editor access.

## License

[MIT](LICENSE). This license covers the skill package. Third-party software and supplied design assets retain their own terms. This is an independent community skill, not an official WordPress, Timber, ACF, Figma, or OpenAI product.
