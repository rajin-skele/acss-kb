[Skip to main content](https://docs.automaticcss.com/3.0/layout/flexbox-classes#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/layout/flexbox-classes)

- [4.x](https://docs.automaticcss.com/layout/flexbox-classes)
- [3.x](https://docs.automaticcss.com/3.0/layout/flexbox-classes)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Backgrounds](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Cards](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Colors](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Columns](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Dimension](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Elements](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Flexbox](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Forms](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Functions](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Fundamentals](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Grids](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Icons](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Layout](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

  - [Centering Classes](https://docs.automaticcss.com/3.0/layout/centering-classes)
  - [Flexbox Classes](https://docs.automaticcss.com/3.0/layout/flexbox-classes)
  - [Centering Classes](https://docs.automaticcss.com/3.0/layout/flip-classes)
- [Masks](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Mixins](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Overlays](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Spacing](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)
- [Typography](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/layout/flexbox-classes#)


- [Home page](https://docs.automaticcss.com/)
- Layout
- Flexbox Classes

Version: 3.x

On this page

# Flexbox Classes

ACSS users have a full range of utility classes for [Flexbox](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Flexbox) properties, along with shortcut [centering classes](https://docs.automaticcss.com/3.0/layout/centering-classes) that also use Flexbox.

If you’re not familiar with Flexbox, it’s going to be tough to use these classes effectively. I’d recommend watching this Flexbox video as a pre-requisite:

[PB101: L10 - Content Justification & Alignment with Flexbox - YouTube](https://www.youtube.com/watch?v=k46Cft746IM&embeds_referring_euri=https%3A%2F%2Fautomaticcss.com%2F)

How Flexbox Works

## Setting Display to Flex [​](https://docs.automaticcss.com/3.0/layout/flexbox-classes\#setting-display-to-flex "Direct link to Setting Display to Flex")

ACSS uses a shortcut approach to establishing a Flexbox layout. The classes that set the display property to flex also set the desired alignment, so only one utility class is required for the first step.

The syntax for these classes is `.flex--[direction]` and all breakpoint classes use the `.flex--[direction]-[breakpoint]` syntax.

`.flex--col`

`.flex--row`

`.flex--col-reverse`

`.flex--row-reverse`

## Available Alignment Options [​](https://docs.automaticcss.com/3.0/layout/flexbox-classes\#available-alignment-options "Direct link to Available Alignment Options")

Once `display` is set to `flex` and a direction is chosen, the rest of the classes manipulate alignment. They use the syntax `.[flex-property]--[value]`. If you already know the property names and values for Flexbox, you already know the names of the utilities in ACSS. There are no abbreviations to memorize (except for the “self” classes).

`.justify-content--`

Controls content justification using shorthand keywords: `start`, `end`, `center`, `between`, `around`, `stretch`.

`.align-content--`

Controls content alignment using shorthand keywords: `start`, `end`, `center`, `baseline`, `stretch`.

`.justify-items--`

Controls item justification using shorthand keywords: `start`, `end`, `center`, `stretch`.

`.align-items--`

Controls item alignment using shorthand keywords: `start`, `end`, `center`, `baseline`, `stretch`.

`.self--`

Controls the position of individual elements in a flex layout by assigning the class to the element itself using shorthand keywords: `start`, `end`, `center`, `stretch`.

All utilities are available at all breakpoints using the syntax `.[flex-property]--[value]-[breakpoint]`.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Centering Classes](https://docs.automaticcss.com/3.0/layout/centering-classes) [Next\\
\\
Centering Classes](https://docs.automaticcss.com/3.0/layout/flip-classes)

- [Setting Display to Flex](https://docs.automaticcss.com/3.0/layout/flexbox-classes#setting-display-to-flex)
- [Available Alignment Options](https://docs.automaticcss.com/3.0/layout/flexbox-classes#available-alignment-options)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.