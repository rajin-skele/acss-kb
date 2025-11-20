[Skip to main content](https://docs.automaticcss.com/3.0/spacing/gap-utilities#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/spacing/gap-utilities)

- [4.x](https://docs.automaticcss.com/spacing/gap-utilities)
- [3.x](https://docs.automaticcss.com/3.0/spacing/gap-utilities)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Backgrounds](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Cards](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Colors](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Columns](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Dimension](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Elements](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Flexbox](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Forms](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Functions](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Fundamentals](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Grids](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Icons](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Layout](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Masks](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Mixins](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Overlays](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Spacing](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

  - [Padding Classes](https://docs.automaticcss.com/3.0/spacing/padding-classes)
  - [Contextual Spacing](https://docs.automaticcss.com/3.0/spacing/contextual-spacing)
  - [Gap Utilities](https://docs.automaticcss.com/3.0/spacing/gap-utilities)
  - [Header Padding Classes](https://docs.automaticcss.com/3.0/spacing/header-padding-classes)
  - [Margin Classes](https://docs.automaticcss.com/3.0/spacing/margin-classes)
  - [Section Padding Classes](https://docs.automaticcss.com/3.0/spacing/section-padding-classes)
  - [Section Spacing Setup](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup)
  - [Section Spacing Variables](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables)
  - [Smart Spacing](https://docs.automaticcss.com/3.0/spacing/smart-spacing)
  - [Spacing Variables](https://docs.automaticcss.com/3.0/spacing/spacing-variables)
  - [Standard Spacing Setup](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup)
- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/spacing/gap-utilities#)


- [Home page](https://docs.automaticcss.com/)
- Spacing
- Gap Utilities

Version: 3.x

On this page

# Gap Utilities

Gap can be used with [Grid](https://docs.automaticcss.com/3.0/grids/grid-classes-standard), [Flex-Grid](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids), [Content Grid](https://docs.automaticcss.com/3.0/grids/content-grid), [Variable Grid](https://docs.automaticcss.com/3.0/grids/variable-grid), Flexbox, [Columns](https://docs.automaticcss.com/3.0/columns/css-columns), and [Masonry](https://docs.automaticcss.com/3.0/columns/masonry-layouts) utilities.

Remember the fundamentals of the box model:

- **Margin**: Space outside an element.
- **Padding**: Space inside an element.
- **Gap**: Space between elements in flexbox or grid.

## Row Gap Classes [​](https://docs.automaticcss.com/3.0/spacing/gap-utilities\#row-gap-classes "Direct link to Row Gap Classes")

Row Gap classes add spacing to rows in a Flexbox or Grid layout.

Use the syntax: `.row-gap--[size]`.

You can change the row gap at breakpoints by using the following syntax: `.row-gap--[breakpoint]-[size]`.

## Column Gap Classes [​](https://docs.automaticcss.com/3.0/spacing/gap-utilities\#column-gap-classes "Direct link to Column Gap Classes")

Column Gap classes add spacing to columns in a Flexbox or Grid layout.

Use the syntax: `.col-gap--[size]`.

You can change the row gap at breakpoints by using the following syntax: `.col-gap--[breakpoint]-[size]`.

## Gap Classes (Column + Row) [​](https://docs.automaticcss.com/3.0/spacing/gap-utilities\#gap-classes-column--row "Direct link to Gap Classes (Column + Row)")

If you want to set both column and row gap simultaneously with a single utility, you use the syntax: `.gap--[size]`. These also have breakpoint variations using the syntax `.gap--[breakpoint]-[size]`.

## Adding Gap With Variables [​](https://docs.automaticcss.com/3.0/spacing/gap-utilities\#adding-gap-with-variables "Direct link to Adding Gap With Variables")

Remember that when using variables, there’s no such thing as margin or padding or gap. This is because the code you’re writing or the input field you’re using is already assigning the property. All variables do is act as placeholders for values.

For this reason, there are only [spacing variables](https://docs.automaticcss.com/3.0/spacing/spacing-variables). You can use these in any gap input or in CSS using the gap property:

```css
.card {
    display: flex;
    flex-direction: column;
    gap: var(--space-m);
}
```

Remember, the gap property only works with Flexbox and Grid. Also remember that you have [contextual spacing utilities](https://docs.automaticcss.com/3.0/spacing/contextual-spacing) that should be used in most common scenarios.

## Can I create custom spacing utilities for gap? [​](https://docs.automaticcss.com/3.0/spacing/gap-utilities\#can-i-create-custom-spacing-utilities-for-gap "Direct link to Can I create custom spacing utilities for gap?")

Yes, you can quickly and easily create custom gap uitilities using the [fluid() function](https://docs.automaticcss.com/3.0/functions/fluid-function). Or you can simply [use a `calc()`](https://docs.automaticcss.com/3.0/functions/calc).

Last updated on **Nov 17, 2025**

[Previous\\
\\
Contextual Spacing](https://docs.automaticcss.com/3.0/spacing/contextual-spacing) [Next\\
\\
Header Padding Classes](https://docs.automaticcss.com/3.0/spacing/header-padding-classes)

- [Row Gap Classes](https://docs.automaticcss.com/3.0/spacing/gap-utilities#row-gap-classes)
- [Column Gap Classes](https://docs.automaticcss.com/3.0/spacing/gap-utilities#column-gap-classes)
- [Gap Classes (Column + Row)](https://docs.automaticcss.com/3.0/spacing/gap-utilities#gap-classes-column--row)
- [Adding Gap With Variables](https://docs.automaticcss.com/3.0/spacing/gap-utilities#adding-gap-with-variables)
- [Can I create custom spacing utilities for gap?](https://docs.automaticcss.com/3.0/spacing/gap-utilities#can-i-create-custom-spacing-utilities-for-gap)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.