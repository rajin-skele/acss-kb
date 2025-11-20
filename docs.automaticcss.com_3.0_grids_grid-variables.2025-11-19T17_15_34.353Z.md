[Skip to main content](https://docs.automaticcss.com/3.0/grids/grid-variables#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/grids/grid-variables)

- [4.x](https://docs.automaticcss.com/grids/grid-variables)
- [3.x](https://docs.automaticcss.com/3.0/grids/grid-variables)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Backgrounds](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Cards](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Colors](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Columns](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Dimension](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Elements](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Flexbox](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Forms](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Functions](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Fundamentals](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Grids](https://docs.automaticcss.com/3.0/grids/grid-variables#)

  - [Auto Alternating Grids](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids)
  - [Grid Variables](https://docs.automaticcss.com/3.0/grids/grid-variables)
  - [Auto Grid Mixin](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin)
  - [Auto Grids](https://docs.automaticcss.com/3.0/grids/auto-grids)
  - [Content Grid](https://docs.automaticcss.com/3.0/grids/content-grid)
  - [Grid Classes](https://docs.automaticcss.com/3.0/grids/grid-classes-standard)
  - [Masonry Layouts](https://docs.automaticcss.com/3.0/grids/masonry-layouts)
  - [Variable Grids](https://docs.automaticcss.com/3.0/grids/variable-grid)
- [Icons](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Layout](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Masks](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Mixins](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Overlays](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Spacing](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/grids/grid-variables#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/grids/grid-variables#)


- [Home page](https://docs.automaticcss.com/)
- Grids
- Grid Variables

Version: 3.x

On this page

# Grid Variables

ACSS users can create grids with [grid classes](https://docs.automaticcss.com/3.0/grids/grid-classes-standard), or with grid variables. Where grid classes are great for workflow speed, the variables are best for scalability and maintainability.

## Using Grid Variables [​](https://docs.automaticcss.com/3.0/grids/grid-variables\#using-grid-variables "Direct link to Using Grid Variables")

Sometimes, it’s best to avoid using utility classes to create grids. For example, if you need to create a grid of service cards that will be used on multiple pages and you want to maintain global control over the structure of all your service card grids, it’s best to create a BEM class for defining your grid structure.

Here’s an example:

```css
.service-grid {
   display: grid;   grid-template-columns: var(--grid-3);   gap: var(--grid-gap);
}
```

To make the grid responsive, you’ll want to define a new grid structure at a different breakpoint:

```css
@media (max-width: 991px) {
   .service-grid {
      grid-template-columns: var(--grid-2);
   }
}
```

Since you’ve already defined the grid with the display property, you don’t have to set the display property again. All you have to do is change the number of columns.

Note: If your page builder supports grid variables, you can use these variables directly in the builder inputs. Writing CSS isn’t required in this scenario.

All grids structures are available from 1 to 12 columns as well as our unbalanced grids:

`var(--grid-1) var(--grid-2) var(--grid-3) var(--grid-4) var(--grid-5) var(--grid-6) var(--grid-7) var(--grid-8) var(--grid-9) var(--grid-10) var(--grid-11) var(--grid-12) var(--grid-1-2) var(--grid-1-3) var(--grid-2-1) var(--grid-2-3) var(--grid-3-1) var(--grid-3-2)`

## Column/Row Spans & Advanced Grids [​](https://docs.automaticcss.com/3.0/grids/grid-variables\#columnrow-spans--advanced-grids "Direct link to Column/Row Spans & Advanced Grids")

You can absolutely achieve very advanced grids using grid variables as the starting point. You just need to know a little bit about column and row positioning and grid cell order. You can also use a page builder that has visual grid controls.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Auto Alternating Grids](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids) [Next\\
\\
Auto Grid Mixin](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin)

- [Using Grid Variables](https://docs.automaticcss.com/3.0/grids/grid-variables#using-grid-variables)
- [Column/Row Spans & Advanced Grids](https://docs.automaticcss.com/3.0/grids/grid-variables#columnrow-spans--advanced-grids)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.