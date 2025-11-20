[Skip to main content](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe)

- [4.x](https://docs.automaticcss.com/recipes/content-grid-recipe)
- [3.x](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Backgrounds](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Cards](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Colors](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Columns](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Dimension](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Elements](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Flexbox](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Forms](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Functions](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Fundamentals](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Grids](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Icons](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Layout](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Masks](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Mixins](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Overlays](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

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
- [Setup](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Spacing](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/recipes/content-grid-recipe#)


- [Home page](https://docs.automaticcss.com/)
- [Recipes](https://docs.automaticcss.com/3.0/recipes)
- Content Grid Recipe

Version: 3.x

# Content Grid Recipe

You can deploy a [content grid layout](https://docs.automaticcss.com/3.0/grids/content-grid) to any box with the `@content-grid;` recipe.

```css
@content-grid;
```

This recipe automatically outputs the `%root%` selector so you can deploy it directly in the CSS box without any preparation.

Once deployed, you can assign things to different zones using the `grid-column` property:

```scss
.my-awesome-grid > :is(figure, picture, img) {
    grid-column: feature;
}
```

The above example assigns all figure elements, picture elements, and images to the “feature” zone.

You can also still use all the content grid `.feature--` utility classes, assuming you have them turned on.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Column Recipes](https://docs.automaticcss.com/3.0/recipes/column-recipes) [Next\\
\\
Custom Property Recipes](https://docs.automaticcss.com/3.0/recipes/custom-property-recipes)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.