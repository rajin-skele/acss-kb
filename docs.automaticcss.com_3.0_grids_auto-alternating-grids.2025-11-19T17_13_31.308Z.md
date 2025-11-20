[Skip to main content](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids)

- [4.x](https://docs.automaticcss.com/grids/auto-alternating-grids)
- [3.x](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Backgrounds](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Cards](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Colors](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Columns](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Dimension](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Elements](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Flexbox](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Forms](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Functions](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Fundamentals](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Grids](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

  - [Auto Alternating Grids](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids)
  - [Grid Variables](https://docs.automaticcss.com/3.0/grids/grid-variables)
  - [Auto Grid Mixin](https://docs.automaticcss.com/3.0/grids/auto-grid-mixin)
  - [Auto Grids](https://docs.automaticcss.com/3.0/grids/auto-grids)
  - [Content Grid](https://docs.automaticcss.com/3.0/grids/content-grid)
  - [Grid Classes](https://docs.automaticcss.com/3.0/grids/grid-classes-standard)
  - [Masonry Layouts](https://docs.automaticcss.com/3.0/grids/masonry-layouts)
  - [Variable Grids](https://docs.automaticcss.com/3.0/grids/variable-grid)
- [Icons](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Layout](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Masks](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Mixins](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Overlays](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Spacing](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#)


- [Home page](https://docs.automaticcss.com/)
- Grids
- Auto Alternating Grids

Version: 3.x

On this page

# Auto Alternating Grids

ACSS is one of the only frameworks to offer utilities for **automatically alternating, two-column grids.** This is a typical layout technique on the modern web where text is placed in a column next to an image or other media, and then in the next row, the two items switch positions. This pattern repeats back and forth.

![Alternating Grid Example](https://docs.automaticcss.com/assets/images/alternating-grid-scaled-85e8179d08402579c8d54bd7e7ee2dba.webp)

Alternating Grid Example

## How to create an auto-alternating grid [​](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids\#how-to-create-an-auto-alternating-grid "Direct link to How to create an auto-alternating grid")

1. Create a container for all your two-column grid “rows.”
2. Create your two-column layout using `.grid--` classes. You can use even grid like `.grid--2` or any of the uneven grid classes, such as `.grid--2-3`.
3. Duplicate the “row” as many times as needed.
4. Decide which breakpoint (and up) you want the grids to start alternating at (you typically don’t want them alternating their content on mobile devices.
5. Add a `.grid-alternate--` class that matches the smallest breakpoint you want them to start alternating at. This is a “min-width” media query, so it will affect your grid at the chosen breakpoint and UP (not down). For example, `.grid-alternate--l` will alternate your row content at the L breakpoint and up.
6. Don’t forget to use the other `.grid--` [media query classes](https://docs.automaticcss.com/3.0/grids/grid-classes-standard) to make your grid responsive.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Variables: The Real Power of ACSS](https://docs.automaticcss.com/3.0/fundamentals/variables) [Next\\
\\
Grid Variables](https://docs.automaticcss.com/3.0/grids/grid-variables)

- [How to create an auto-alternating grid](https://docs.automaticcss.com/3.0/grids/auto-alternating-grids#how-to-create-an-auto-alternating-grid)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.