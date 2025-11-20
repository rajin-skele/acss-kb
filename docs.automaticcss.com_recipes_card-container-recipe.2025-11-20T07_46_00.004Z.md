[Skip to main content](https://docs.automaticcss.com/recipes/card-container-recipe#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[4.x](https://docs.automaticcss.com/recipes/card-container-recipe)

- [4.x](https://docs.automaticcss.com/recipes/card-container-recipe)
- [3.x](https://docs.automaticcss.com/3.0/recipes/card-container-recipe)

Search````

- [Welcome](https://docs.automaticcss.com/)
- [Getting Started](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Accessibility](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Backgrounds](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Borders & Dividers](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Builder Configuration](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Buttons & Links](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Cards](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Colors](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Columns](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Dimension](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Display & Visibility](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Elements](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Flexbox](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Forms](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Functions](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Fundamentals](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Grids](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Icons](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Layout](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Masks](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Mixins](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Overlays](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Position & Z-index](https://docs.automaticcss.com/recipes/card-container-recipe#)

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
- [Shadow & Filters](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Spacing](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Textures & Overlays](https://docs.automaticcss.com/textures-overlays)
- [Typography](https://docs.automaticcss.com/recipes/card-container-recipe#)

- [Workflow enhancements](https://docs.automaticcss.com/recipes/card-container-recipe#)


- [Home page](https://docs.automaticcss.com/)
- [Recipes](https://docs.automaticcss.com/recipes)
- Card Container Recipe

Version: 4.x

On this page

# Card Container Recipe

The Card Container recipe is used for adding container queries to card styling by the ACSS [Card Framework](https://docs.automaticcss.com/cards/card-framework).

You can deploy it by typing `@card-container;` in the custom CSS area.

To use the recipe, you must do two things:

1. Define the size parameters in the parenthesis. You can use any standard media query size syntax as well as the new [range syntax](https://css-tricks.com/the-new-css-media-query-range-syntax/).
2. Add your custom CSS.

Pro Tip: Instead of redeclaring properties like padding, font-size, etc. just declare new values for the custom properties that are used throughout the card framework.

## Nesting Styles [​](https://docs.automaticcss.com/recipes/card-container-recipe\#nesting-styles "Direct link to Nesting Styles")

Native CSS now supports nesting, which you can leverage to keep all your container query CSS inside a single query (unless you’re designing for multiple size contexts).

## Example [​](https://docs.automaticcss.com/recipes/card-container-recipe\#example "Direct link to Example")

```css
%root% {
  @container card ( inline-size >= 767px ) {
    display: grid;
    grid-template-columns: var(--grid-2-3);
    --card-media-aspect-ratio: 4/3;
    --card-heading-size: var(--h2);
  }
}
```

The above code changes the card to a 2-3 grid, changes the aspect ratio of the card media, and changes the card heading size to the H2 size when the card is in a container that’s greater-than or equal-to 767px.

If you prefer to use a Mixin for this, you can use the [Card Container Mixin](https://docs.automaticcss.com/mixins/card-container-mixin).

Last updated on **Nov 17, 2025**

[Previous\\
\\
Introduction to Recipes](https://docs.automaticcss.com/recipes) [Next\\
\\
Button Recipes](https://docs.automaticcss.com/recipes/button-recipes)

- [Nesting Styles](https://docs.automaticcss.com/recipes/card-container-recipe#nesting-styles)
- [Example](https://docs.automaticcss.com/recipes/card-container-recipe#example)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.