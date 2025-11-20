[Skip to main content](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup)

- [4.x](https://docs.automaticcss.com/spacing/standard-spacing-setup)
- [3.x](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Backgrounds](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Cards](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Colors](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Columns](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Dimension](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Elements](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Flexbox](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Forms](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Functions](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Fundamentals](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Grids](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Icons](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Layout](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Masks](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Mixins](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Overlays](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Spacing](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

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
- [Typography](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#)


- [Home page](https://docs.automaticcss.com/)
- Spacing
- Standard Spacing Setup

Version: 3.x

On this page

# Standard Spacing Setup

ACSS provides fluid responsive, scale-based spacing out of the box and all the spacing is user-adjustable.

To get started, navigate to the Spacing area of the dashboard:

![](https://docs.automaticcss.com/assets/images/acss-spacing-tab-3b33100db87d76dafb747a8645e993e0.webp)

ACSS Dashboard

## Standard Spacing Values [​](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup\#standard-spacing-values "Direct link to Standard Spacing Values")

Standard Spacing

Standard Spacing asks for a **Base Spacing** value and a **Spacing Scale** value.

**Base Spacing** is the spacing value that controls all spacing across the website. It’s directly mapped to all “M” (medium) spacing values and affects section spacing values as well.

The desktop value will be the exact value of your base spacing at [content width](https://docs.automaticcss.com/3.0/dimension/content-width) and beyond, the mobile value will be the exact value at your website’s minimum width, and the degree of difference between these values will control how aggressively spacing scales from desktop to mobile.

**Spacing Scale** is the math scale used to generate additional sizes above and below “M.” Sizes above “M” are multiplied by the scale value and sizes below “M” are divided by the scale value.

The desktop value controls how much variance there is between sizes near content-width and the mobile value controls the degree of variance between sizes toward the minimum website width. This allows you to scale spacing sizes more aggressively on desktop and more conservatively on mobile.

**Tip:** If you want to make _all_ spacing bigger or smaller, adjust the base value. If you only want to change the degree of spacing between different spacing sizes, adjust the scale. If you want to tweak both, tweak both.

## What Standard Spacing Affects [​](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup\#what-standard-spacing-affects "Direct link to What Standard Spacing Affects")

Standard spacing affects the following:

- [Spacing Variables](https://docs.automaticcss.com/3.0/spacing/spacing-variables)
- [Section Spacing Variables](https://docs.automaticcss.com/3.0/spacing/section-spacing-variables)
- [Padding Classes](https://docs.automaticcss.com/3.0/spacing/padding-classes)
- [Margin Classes](https://docs.automaticcss.com/3.0/spacing/margin-classes)
- [Gap Classes](https://docs.automaticcss.com/3.0/spacing/gap-utilities)
- [Contextual Spacing Utilities](https://docs.automaticcss.com/3.0/spacing/contextual-spacing)
- [Header Classes](https://docs.automaticcss.com/3.0/spacing/header-padding-classes)

You can adjust standard spacing at any time, even after a website is completely built.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Spacing Variables](https://docs.automaticcss.com/3.0/spacing/spacing-variables) [Next\\
\\
Textures & Overlays](https://docs.automaticcss.com/3.0/textures-overlays)

- [Standard Spacing Values](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#standard-spacing-values)
- [What Standard Spacing Affects](https://docs.automaticcss.com/3.0/spacing/standard-spacing-setup#what-standard-spacing-affects)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.