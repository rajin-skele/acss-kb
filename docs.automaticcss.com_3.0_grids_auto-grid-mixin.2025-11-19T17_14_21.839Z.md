[Skip to main content](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin)

- [4.x](https://docs.automaticcss.com/grids/auto-grid-mixin)
- [3.x](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Backgrounds](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Cards](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Colors](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Columns](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Dimension](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Elements](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Flexbox](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Forms](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Functions](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Fundamentals](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Grids](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

  - [Auto Alternating Grids](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids)
  - [Grid Variables](https://docs.automaticcss.com/3.0/grids/grid-variables)
  - [Auto Grid Mixin](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin)
  - [Auto Grids](https://docs.automaticcss.com/3.0/grids/auto-grids)
  - [Content Grid](https://docs.automaticcss.com/3.0/grids/content-grid)
  - [Grid Classes](https://docs.automaticcss.com/3.0/grids/grid-classes-standard)
  - [Masonry Layouts](https://docs.automaticcss.com/3.0/grids/masonry-layouts)
  - [Variable Grids](https://docs.automaticcss.com/3.0/grids/variable-grid)
- [Icons](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Layout](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Masks](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Mixins](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Overlays](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Spacing](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#)


- [Home page](https://docs.automaticcss.com/)
- Grids
- Auto Grid Mixin

Version: 3.x

On this page

# Auto Grid Mixin

**Note:** Functions and mixins are designed for use in the Custom SCSS area of the Automatic.css dashboard. They will not work in the builder inputs or builder CSS.

The `auto-grid()` mixin is useful for assigning auto grid (automatically responsive grid) structures to custom classes or containers.

Here’s the full mixin with all available arguments:

`auto-grid($column-count, $min, $flow, $force-even-column-count);`

The only required argument is $column-count, so it’s super easy to use. To get started, use the mixin with any selector like this:

```css
.my-grid {
    @include auto-grid(4);
}
```

The number in parenthesis is the number of desired columns.

## Additional Arguments [​](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin\#additional-arguments "Direct link to Additional Arguments")

The auto grid mixin has additional options, passed as arguments in the parenthesis. Here’s an explanation of each argument:

- `$column-count` – The number of initial grid columns
- `$min` – The minimum inline dimension of each item before stacking occurs (if you change this value, it could change the number of initial columns)
- `$flow` – The column flow (`auto-fit` or `auto-fill`)
- `$force-even-column-count` – Determines whether equal columns are forced during the stacking context to eliminate the possibility of orphans. Only useful for grids with an initial even column count. Values are `true` or `false`.

## Passing Arguments [​](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin\#passing-arguments "Direct link to Passing Arguments")

You can pass arguments in any order as long as you call them by name. Here’s a sample use:

```css
.my-grid {
    @include auto-grid(4, $flow: auto-fill, $force-even-column-count: true);
}
```

Since `$column-count` is the first argument, you can put the value without naming the argument. The others should be named explicitly.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Grid Variables](https://docs.automaticcss.com/3.0/grids/grid-variables) [Next\\
\\
Auto Grids](https://docs.automaticcss.com/3.0/grids/auto-grids)

- [Additional Arguments](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#additional-arguments)
- [Passing Arguments](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin#passing-arguments)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.