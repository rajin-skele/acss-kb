[Skip to main content](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup)

- [4.x](https://docs.automaticcss.com/)
- [3.x](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Backgrounds](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Cards](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Colors](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Columns](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Dimension](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Elements](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Flexbox](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Forms](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Functions](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Fundamentals](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Grids](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Icons](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Layout](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Masks](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Mixins](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Overlays](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Spacing](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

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
- [Typography](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#)


- [Home page](https://docs.automaticcss.com/)
- Spacing
- Section Spacing Setup

Version: 3.x

On this page

# Section Spacing Setup

Sections, and the default spacing they provide, are a critical aspect of modern web design.

Automatic.css controls section spacing by default while giving you the ability to adjust it as needed per the design.

## Anatomy of a Section [​](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup\#anatomy-of-a-section "Direct link to Anatomy of a Section")

There’s [a great article on section structure in web design](https://geary.co/section-structure/) that you should read if you really want to understand the importance of sections. ACSS follows this basic section structure by default.

## Section Spacing Defaults [​](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup\#section-spacing-defaults "Direct link to Section Spacing Defaults")

Block padding (top and bottom) and inline padding (left and right) are both controlled via the dashboard:

![Section Spacing in ACSS](https://docs.automaticcss.com/assets/images/section-spacing-82782992c99bfa11ee5757956e4c5e28.webp)

Section Spacing in ACSS

Section spacing uses the **[Base Spacing](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup)** values from the [regular spacing system](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup) and multiplies them to make them bigger and more appropriate for sections. The amount it’s multiplied by is set via the **Base Spacing Multiplier** input.

You can choose whatever values you want for the multiplier. The first number is how much it’s multiplied on mobile and the second number is how much it’s multiplied on desktop. The multiplication is actually fluid between those two numbers, so there are no breakpoints involved.

The “ **Gutter**” inputs let you set the inline padding (left and right) via a responsive clamp function, and the “ **Block Padding**” input is where you set the block padding (top and bottom) via a section spacing variable.

Note: The “Block Padding” input accepts two values. If only one value is given, it’ll be used for both the top and bottom value. If two values are given, the first value is used for the top and the second value is used for the bottom (it’s not recommended you touch this unless you know exactly what you’re doing and why you’re doing it).

All of the inputs in this section map directly to the “M” (medium) section spacing value. Other section spacing sizes are generated using the [Spacing Scale](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup) from the regular spacing system.

## What Section Spacing Affects [​](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup\#what-section-spacing-affects "Direct link to What Section Spacing Affects")

Section spacing in ACSS affects the following:

- Default section elements (spacing is set on top level section elements by default).
- [Section Spacing Variables](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables)
- Section Classes

Last updated on **Nov 17, 2025**

[Previous\\
\\
Section Padding Classes](https://docs.automaticcss.com/3.0/spacing/section-padding-classes) [Next\\
\\
Section Spacing Variables](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables)

- [Anatomy of a Section](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#anatomy-of-a-section)
- [Section Spacing Defaults](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#section-spacing-defaults)
- [What Section Spacing Affects](https://docs.automaticcss.com/3.0/spacing/section-spacing-setup#what-section-spacing-affects)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.