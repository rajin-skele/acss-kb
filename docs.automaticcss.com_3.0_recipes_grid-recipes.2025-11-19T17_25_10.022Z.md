[Skip to main content](https://docs.automaticcss.com/3.0/recipes/grid-recipes#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/recipes/grid-recipes)

- [4.x](https://docs.automaticcss.com/recipes/grid-recipes)
- [3.x](https://docs.automaticcss.com/3.0/recipes/grid-recipes)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Backgrounds](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Cards](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Colors](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Columns](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Dimension](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Elements](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Flexbox](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Forms](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Functions](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Fundamentals](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Grids](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Icons](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Layout](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Masks](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Mixins](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Overlays](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

  - [Card Container Recipe](https://docs.automaticcss.com/3.0/recipes/card-container-recipe)
  - [Button Recipes](https://docs.automaticcss.com/3.0/recipes/button-recipes)
  - [Accessibility Recipes](https://docs.automaticcss.com/3.0/recipes/accessibility-recipes)
  - [Border Radius Recipes](https://docs.automaticcss.com/3.0/recipes/border-radius-recipes)
  - [Color Recipes](https://docs.automaticcss.com/3.0/recipes/color-recipes)
  - [Column Recipes](https://docs.automaticcss.com/3.0/recipes/column-recipes)
  - [Content Grid Recipe](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe)
  - [Custom Property Recipes](https://docs.automaticcss.com/3.0/recipes/custom-property-recipes)
  - [Divider Recipes](https://docs.automaticcss.com/3.0/recipes/divider-recipes)
  - [Flex Recipes](https://docs.automaticcss.com/3.0/recipes/flex-recipes)
  - [Gradient Fades](https://docs.automaticcss.com/3.0/recipes/gradient-fades)
  - [Grid Recipes](https://docs.automaticcss.com/3.0/recipes/grid-recipes)
  - [Ipsum Recipes](https://docs.automaticcss.com/3.0/recipes/ipsum-recipes)
  - [Javascript Recipes](https://docs.automaticcss.com/3.0/recipes/javascript-recipes)
  - [List Recipes](https://docs.automaticcss.com/3.0/recipes/list-recipes)
  - [Media Query Recipes](https://docs.automaticcss.com/3.0/recipes/media-query-recipes)
  - [Overlap Recipes](https://docs.automaticcss.com/3.0/recipes/overlap-recipes)
  - [Query Loop Recipes](https://docs.automaticcss.com/3.0/recipes/query-loop-recipes)
  - [Text Recipes](https://docs.automaticcss.com/3.0/recipes/text-recipes)
- [Setup](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Spacing](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/recipes/grid-recipes#)


- [Home page](https://docs.automaticcss.com/)
- [Recipes](https://docs.automaticcss.com/3.0/recipes)
- Grid Recipes

Version: 3.x

On this page

# Grid Recipes

## `@grid-{}` [​](https://docs.automaticcss.com/3.0/recipes/grid-recipes\#grid- "Direct link to grid-")

Expose the code for any standard grid utility in ACSS. This includes:

- `@grid-1`
- `@grid-2`
- `@grid-3`
- `@grid-4`
- `@grid-5`
- `@grid-6`
- `@grid-7`
- `@grid-8`
- `@grid-9`
- `@grid-10`
- `@grid-11`
- `@grid-12`
- `@grid-1-2`
- `@grid-1-3`
- `@grid-2-1`
- `@grid-2-3`
- `@grid-3-1`
- `@grid-3-2`

**Pro tip:** You can quickly declare different grids at different mobile breakpoints from the parent element by combining [breakpoint recipes](https://docs.automaticcss.com/3.0/recipes/media-query-recipes) with grid recipes.

## `@auto-grid` [​](https://docs.automaticcss.com/3.0/recipes/grid-recipes\#auto-grid "Direct link to auto-grid")

Expands code for creating an auto grid. The number of columns can be set with `--column-count` and the min item width can be set with `--min`.

## `@variable-grid` [​](https://docs.automaticcss.com/3.0/recipes/grid-recipes\#variable-grid "Direct link to variable-grid")

Expands code for creating a variable grid. The min item width can be set with `--min`.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Gradient Fades](https://docs.automaticcss.com/3.0/recipes/gradient-fades) [Next\\
\\
Ipsum Recipes](https://docs.automaticcss.com/3.0/recipes/ipsum-recipes)

- [`@grid-{}`](https://docs.automaticcss.com/3.0/recipes/grid-recipes#grid-)
- [`@auto-grid`](https://docs.automaticcss.com/3.0/recipes/grid-recipes#auto-grid)
- [`@variable-grid`](https://docs.automaticcss.com/3.0/recipes/grid-recipes#variable-grid)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.