[Skip to main content](https://docs.automaticcss.com/3.0/grids/masonry-layouts#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/grids/masonry-layouts)

- [4.x](https://docs.automaticcss.com/grids/masonry-layouts)
- [3.x](https://docs.automaticcss.com/3.0/grids/masonry-layouts)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Backgrounds](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Cards](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Colors](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Columns](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Dimension](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Elements](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Flexbox](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Forms](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Functions](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Fundamentals](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Grids](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

  - [Auto Alternating Grids](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids)
  - [Grid Variables](https://docs.automaticcss.com/3.0/grids/grid-variables)
  - [Auto Grid Mixin](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin)
  - [Auto Grids](https://docs.automaticcss.com/3.0/grids/auto-grids)
  - [Content Grid](https://docs.automaticcss.com/3.0/grids/content-grid)
  - [Grid Classes](https://docs.automaticcss.com/3.0/grids/grid-classes-standard)
  - [Masonry Layouts](https://docs.automaticcss.com/3.0/grids/masonry-layouts)
  - [Variable Grids](https://docs.automaticcss.com/3.0/grids/variable-grid)
- [Icons](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Layout](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Masks](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Mixins](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Overlays](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Spacing](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/grids/masonry-layouts#)


- [Home page](https://docs.automaticcss.com/)
- Grids
- Masonry Layouts

Version: 3.x

On this page

# Masonry Layouts

![Masonry Layout Example](https://docs.automaticcss.com/assets/images/masonry-layout-d7483d390fb0af9d82e1de889557db90.webp)

As of **Automatic.css 2.8**, users can create Masonry layouts in seconds using ACSS Masonry utilities.

It’s possible to create up to a 5-column masonry layout using the following utilities:

- `.masonry--1`
- `.masonry--2`
- `.masonry--3`
- `.masonry--4`
- `.masonry--5`

## Responsive Masonry Layouts [​](https://docs.automaticcss.com/3.0/grids/masonry-layouts\#responsive-masonry-layouts "Direct link to Responsive Masonry Layouts")

There are two ways to create responsive masonry layouts in ACSS:

### Method \#1: Automatically responsive masonry layouts [​](https://docs.automaticcss.com/3.0/grids/masonry-layouts\#method-1-automatically-responsive-masonry-layouts "Direct link to Method \#1: Automatically responsive masonry layouts")

Masonry layouts in CSS are created with [CSS Columns](https://docs.automaticcss.com/3.0/columns/css-columns), which ACSS fully supports. So, you can use existing `.col-width--[size]` utilities to make your masonry layouts automatically responsive.

### Method \#2: Manually responsive masonry layouts [​](https://docs.automaticcss.com/3.0/grids/masonry-layouts\#method-2-manually-responsive-masonry-layouts "Direct link to Method \#2: Manually responsive masonry layouts")

You can also control the responsiveness of masonry layouts manually using masonry breakpoint classes, which use the standard breakpoint class convention: `.masonry--[breakpoint]-[columns]`.

## Gaps in Masonry Layouts [​](https://docs.automaticcss.com/3.0/grids/masonry-layouts\#gaps-in-masonry-layouts "Direct link to Gaps in Masonry Layouts")

CSS Columns support column gaps but not row gaps. But, you’re using ACSS so this isn’t an issue for you. We’ve designed Masonry layouts to be compatible with [existing gap utilities](https://docs.automaticcss.com/3.0/spacing/spacing-variables). We’ve also added new gap utilities for controlling column-gap and row-gap separately.

## Ruled Masonry Layouts [​](https://docs.automaticcss.com/3.0/grids/masonry-layouts\#ruled-masonry-layouts "Direct link to Ruled Masonry Layouts")

Since masonry layouts use CSS columns, ruled columns are supported by default using our existing columns utilities. You can control rule style, rule color, and rule width. Read the [Columns documentation](https://docs.automaticcss.com/3.0/columns/css-columns) for more details.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Grid Classes](https://docs.automaticcss.com/3.0/grids/grid-classes-standard) [Next\\
\\
Variable Grids](https://docs.automaticcss.com/3.0/grids/variable-grid)

- [Responsive Masonry Layouts](https://docs.automaticcss.com/3.0/grids/masonry-layouts#responsive-masonry-layouts)
  - [Method #1: Automatically responsive masonry layouts](https://docs.automaticcss.com/3.0/grids/masonry-layouts#method-1-automatically-responsive-masonry-layouts)
  - [Method #2: Manually responsive masonry layouts](https://docs.automaticcss.com/3.0/grids/masonry-layouts#method-2-manually-responsive-masonry-layouts)
- [Gaps in Masonry Layouts](https://docs.automaticcss.com/3.0/grids/masonry-layouts#gaps-in-masonry-layouts)
- [Ruled Masonry Layouts](https://docs.automaticcss.com/3.0/grids/masonry-layouts#ruled-masonry-layouts)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.