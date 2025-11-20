[Skip to main content](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids)

- [4.x](https://docs.automaticcss.com/flexbox/flex-grids-flexbox-grids)
- [3.x](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Backgrounds](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Cards](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Colors](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Columns](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Dimension](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Elements](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Flexbox](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

  - [“Flex Grids” (Flexbox Grids)](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids)
  - [Flex Recipes](https://docs.automaticcss.com/3.0/flexbox/flex-recipes)
  - [Flexbox Classes](https://docs.automaticcss.com/3.0/flexbox/flexbox-classes)
- [Forms](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Functions](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Fundamentals](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Grids](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Icons](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Layout](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Masks](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Mixins](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Overlays](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Spacing](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#)


- [Home page](https://docs.automaticcss.com/)
- Flexbox
- “Flex Grids” (Flexbox Grids)

Version: 3.x

On this page

# “Flex Grids” (Flexbox Grids)

CSS Grid is a powerful layout system, but it has one weakness for some users. Grids with an unbalanced number of items must remain left-aligned at all times.

![](https://docs.automaticcss.com/assets/images/grid3-a786afdf26a4df5998947c01ac4a0011.webp)

Some users prefer unbalanced grid items to be centered at the bottom of the grid, like this:

The only programmatic solution is to use Flexbox. But, Flexbox isn’t designed to create grid layouts, so a lot of math is involved to get it right, especially when you want to use gap to space items out.

This is where Automatic.css “Flex Grid” comes in.

Flex Grid is a feature unique to Automatic.css that allows users to create grid layouts where unbalanced items can be centered or stretched.

All the complicated math and setup is done for you. You can even adjust the gap size without issue.

## How to use Flex Grid classes [​](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids\#how-to-use-flex-grid-classes "Direct link to How to use Flex Grid classes")

Flex grid classes work exactly like our regular [grid classes](https://docs.automaticcss.com/3.0/grids/grid-classes-standard).

1. Make sure Flex Grid is turned on in ACSS options.
2. Add the desired desktop Flex Grid count class to the parent container (e.g. `flex-grid--3`)
3. Change the column count at the desired breakpoints using breakpoint classes (e.g. `flex-grid--l-2`)
4. Adjust the gap using `gap--[size]` classes or `gap--[breakpoint]-[size]` classes.

Just add to the parent container and you’re all set. Your unbalanced items will be centered at the bottom of the grid by default.

The only difference is that Flex Grid only supports up to six columns, whereas our regular Grid system supports up to 12 columns.

## Stretching unbalanced items [​](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids\#stretching-unbalanced-items "Direct link to Stretching unbalanced items")

If you want the unbalanced items to stretch along the inline axis to fill up all the space in the grid, the children of the grid need to be instructed to grow to fill the available space. You can do this with the class `.flex--grow` (applied to the grid container, not the child).

## Are there variables for Flex Grid? [​](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids\#are-there-variables-for-flex-grid "Direct link to Are there variables for Flex Grid?")

Creating variables for Flex Grid isn’t possible. This is because Flex Grid isn’t established with a single value like Grid. Instead, it’s a collection of instructions, and collections of instructions can’t be assigned to a single variable.

Your only option for using Flex Grid is the utility classes.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Ribbons](https://docs.automaticcss.com/3.0/elements/ribbons) [Next\\
\\
Flex Recipes](https://docs.automaticcss.com/3.0/flexbox/flex-recipes)

- [How to use Flex Grid classes](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#how-to-use-flex-grid-classes)
- [Stretching unbalanced items](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#stretching-unbalanced-items)
- [Are there variables for Flex Grid?](https://docs.automaticcss.com/3.0/flexbox/flex-grids-flexbox-grids#are-there-variables-for-flex-grid)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.