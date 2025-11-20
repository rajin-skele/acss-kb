[Skip to main content](https://docs.automaticcss.com/recipes/color-recipes#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[4.x](https://docs.automaticcss.com/recipes/color-recipes)

- [4.x](https://docs.automaticcss.com/recipes/color-recipes)
- [3.x](https://docs.automaticcss.com/3.0/recipes/color-recipes)

Search````

- [Welcome](https://docs.automaticcss.com/)
- [Getting Started](https://docs.automaticcss.com/recipes/color-recipes#)

- [Accessibility](https://docs.automaticcss.com/recipes/color-recipes#)

- [Backgrounds](https://docs.automaticcss.com/recipes/color-recipes#)

- [Borders & Dividers](https://docs.automaticcss.com/recipes/color-recipes#)

- [Builder Configuration](https://docs.automaticcss.com/recipes/color-recipes#)

- [Buttons & Links](https://docs.automaticcss.com/recipes/color-recipes#)

- [Cards](https://docs.automaticcss.com/recipes/color-recipes#)

- [Colors](https://docs.automaticcss.com/recipes/color-recipes#)

- [Columns](https://docs.automaticcss.com/recipes/color-recipes#)

- [Dimension](https://docs.automaticcss.com/recipes/color-recipes#)

- [Display & Visibility](https://docs.automaticcss.com/recipes/color-recipes#)

- [Elements](https://docs.automaticcss.com/recipes/color-recipes#)

- [Flexbox](https://docs.automaticcss.com/recipes/color-recipes#)

- [Forms](https://docs.automaticcss.com/recipes/color-recipes#)

- [Functions](https://docs.automaticcss.com/recipes/color-recipes#)

- [Fundamentals](https://docs.automaticcss.com/recipes/color-recipes#)

- [Grids](https://docs.automaticcss.com/recipes/color-recipes#)

- [Icons](https://docs.automaticcss.com/recipes/color-recipes#)

- [Layout](https://docs.automaticcss.com/recipes/color-recipes#)

- [Masks](https://docs.automaticcss.com/recipes/color-recipes#)

- [Mixins](https://docs.automaticcss.com/recipes/color-recipes#)

- [Overlays](https://docs.automaticcss.com/recipes/color-recipes#)

- [Position & Z-index](https://docs.automaticcss.com/recipes/color-recipes#)

- [Recipes](https://docs.automaticcss.com/recipes)

  - [Card Container Recipe](https://docs.automaticcss.com/recipes/card-container-recipe)
  - [Button Recipes](https://docs.automaticcss.com/recipes/button-recipes)
  - [Accessibility Recipes](https://docs.automaticcss.com/recipes/accessibility-recipes)
  - [Border Radius Recipes](https://docs.automaticcss.com/recipes/border-radius-recipes)
  - [Color Recipes](https://docs.automaticcss.com/recipes/color-recipes)
  - [Column Recipes](https://docs.automaticcss.com/recipes/column-recipes)
  - [Content Grid Recipe](https://docs.automaticcss.com/recipes/content-grid-recipe)
  - [Custom Property Recipes](https://docs.automaticcss.com/recipes/custom-property-recipes)
  - [Divider Recipes](https://docs.automaticcss.com/recipes/divider-recipes)
  - [Flex Recipes](https://docs.automaticcss.com/recipes/flex-recipes)
  - [Gradient Fades](https://docs.automaticcss.com/recipes/gradient-fades)
  - [Grid Recipes](https://docs.automaticcss.com/recipes/grid-recipes)
  - [Ipsum Recipes](https://docs.automaticcss.com/recipes/ipsum-recipes)
  - [Javascript Recipes](https://docs.automaticcss.com/recipes/javascript-recipes)
  - [List Recipes](https://docs.automaticcss.com/recipes/list-recipes)
  - [Media Query Recipes](https://docs.automaticcss.com/recipes/media-query-recipes)
  - [Overlap Recipes](https://docs.automaticcss.com/recipes/overlap-recipes)
  - [Query Loop Recipes](https://docs.automaticcss.com/recipes/query-loop-recipes)
  - [Text Recipes](https://docs.automaticcss.com/recipes/text-recipes)
- [Shadow & Filters](https://docs.automaticcss.com/recipes/color-recipes#)

- [Spacing](https://docs.automaticcss.com/recipes/color-recipes#)

- [Textures & Overlays](https://docs.automaticcss.com/textures-overlays)
- [Typography](https://docs.automaticcss.com/recipes/color-recipes#)

- [Workflow enhancements](https://docs.automaticcss.com/recipes/color-recipes#)


- [Home page](https://docs.automaticcss.com/)
- [Recipes](https://docs.automaticcss.com/recipes)
- Color Recipes

Version: 4.x

# Color Recipes

Color recipes are shortcuts for exposing the full string behind a given color. For example, @primary-clr will expand to:

```css
hsl(var(--primary-h) var(--primary-s) var(--primary-l) / 1)
```

This allows you to manipulate any part of the HSL string on the fly with custom values or calcs. Also notice that the expansion includes the alpha channel, making it super easy to create custom transparencies.

All colors and shades are available using the syntax:

- Color: `@{color-name}-clr`
- Shade: `@{color-name}-{shade}-clr`

Last updated on **Nov 17, 2025**

[Previous\\
\\
Border Radius Recipes](https://docs.automaticcss.com/recipes/border-radius-recipes) [Next\\
\\
Column Recipes](https://docs.automaticcss.com/recipes/column-recipes)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.