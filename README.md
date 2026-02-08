<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./plainsight-labs-logo-dark.svg" />
    <img src="./plainsight-labs-logo.svg" alt="PlainSight Labs" width="160" />
  </picture>
</p>

# hugo-theme-invariant

A neutral Hugo theme optimized for canonical specifications, standards, laws, and invariant definitions. This theme is a substrate for documents and references, not a product or narrative surface.

## Purpose

- Reading and validating canonical documents
- Referencing clauses, definitions, and invariants
- Navigating within a corpus via TOC and breadcrumbs

## Install

1. Add the theme as a git submodule:

```bash
git submodule add <repo-url> themes/hugo-theme-invariant
```

2. Reference it in your site config:

```toml
theme = "hugo-theme-invariant"
```

## Run Example Site

```bash
cd exampleSite
hugo server
```

## Mathematical formulas (REQUIRED) -- Locked Policy

- The theme MUST support mathematical notation suitable for invariants, formal laws, and specifications.
- Default math engine is KaTeX. KaTeX is the canonical choice for this theme.
- Math rendering MUST support standard delimiters:
  - Inline: `$ ... $`
  - Block: `$$ ... $$`

### Engine selection contract (site-level, deterministic)

- Provide a site param to control math:
  - `params.math.enabled = true|false` (default: false)
  - `params.math.engine = "katex"|"mathjax"` (default: "katex")
- The theme MUST:
  - Load math assets ONLY when `params.math.enabled` is true.
  - Use KaTeX when `params.math.engine` is unset or set to `"katex"`.
  - Allow a site instance to override to MathJax by setting `params.math.engine = "mathjax"`.

### Dependency constraints

- Do NOT use CDNs. Vendor math assets locally within the theme:
  - KaTeX assets under `static/vendor/katex/` (CSS + JS + fonts)
  - (Optional) MathJax assets under `static/vendor/mathjax/` ONLY if you implement the engine switch; otherwise omit MathJax entirely.
- Core site rendering and navigation must work without JavaScript.
- If JavaScript is required for math rendering:
  - It must be isolated to math support only.
  - No JS frameworks.
  - No other JS dependencies introduced.

### Implementation requirements

- Add a partial such as `layouts/partials/math.html` that:
  - Includes the appropriate CSS/JS for the selected engine
  - Initializes KaTeX auto-render when KaTeX is enabled
  - Initializes MathJax only when MathJax is selected (if implemented)
- Ensure math inherits theme colors via tokens:
  - KaTeX and MathJax output must respect text color in both light and dark mode.
  - Display math must be readable, centered (or left-aligned if you choose), and not oversized.
- ExampleSite MUST include at least one page demonstrating:
  - inline math with `$...$`
  - block math with `$$...$$`
  - and confirms it renders in both light and dark modes (via token swap).

Notes:
- KaTeX is the default. MathJax is an escape hatch for site instances with unusually complex LaTeX requirements.
- The theme must remain boring and correct: do not over-engineer; keep the math switch minimal and deterministic.

## Enable Math

In your site config:

```toml
[params]
  [params.math]
    enabled = true
    engine = "katex"
```

KaTeX assets are bundled locally in `static/vendor/katex/`. MathJax requires local assets under `static/vendor/mathjax/` if selected. Replace the placeholder MathJax files in that directory with the official MathJax distribution when needed.

## Override Tokens (CSS Variables)

All design decisions are expressed in `:root` tokens in `assets/css/main.css`. Override them from your site by adding a custom stylesheet and loading it after the theme stylesheet.

Example override file `assets/css/overrides.css`:

```css
:root {
  --color-bg: #ffffff;
  --color-fg: #111111;
  --color-accent: #223a57;
  --font-sans: "Noto Sans", "Helvetica Neue", Helvetica, Arial, sans-serif;
}
```

Then reference it from your site config:

```toml
[params]
  customCSS = ["css/overrides.css"]
```

## Override Partials

Partials live in `layouts/partials/`. To override, copy a partial into your site with the same relative path, for example:

- `layouts/partials/header.html`
- `layouts/partials/footer.html`
- `layouts/partials/head.html`
- `layouts/partials/toc.html`
- `layouts/partials/breadcrumbs.html`

Hugo will prefer the site-level version over the theme version.

## Branding

This theme ships with no logos, taglines, or brand-specific defaults. Branding belongs at the site layer through overrides.

## Licensing

This repository is MIT licensed for code and documentation, with an explicit asset exception for
`plainsight-labs-logo.svg` and `plainsight-labs-logo-dark.svg`, which are copyrighted and not covered
by the MIT license. See `LICENSE` for details.
