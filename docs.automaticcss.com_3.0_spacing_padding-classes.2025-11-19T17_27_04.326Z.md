[Skip to main content](https://docs.automaticcss.com/3.0/spacing/padding-classes#__docusaurus_skipToContent_fallback)

[![ACSS Logo](https://docs.automaticcss.com/img/acss-logo-dark.svg)\\
**AutomaticCSS**](https://docs.automaticcss.com/) [Documentation](https://docs.automaticcss.com/3.0/accessibility/clickable-parent) [Purchase](https://automaticcss.com/pricing)

[3.x](https://docs.automaticcss.com/3.0/spacing/padding-classes)

- [4.x](https://docs.automaticcss.com/spacing/padding-classes)
- [3.x](https://docs.automaticcss.com/3.0/spacing/padding-classes)

Search````

- [Welcome to Automatic.css](https://docs.automaticcss.com/3.0)
- [Accessibility](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Backgrounds](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Borders & Dividers](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Builder Configuration](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Buttons & Links](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Cards](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Colors](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Columns](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Dimension](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Display & Visibility](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Elements](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Flexbox](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Forms](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Functions](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Fundamentals](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Grids](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Icons](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Layout](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Masks](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Mixins](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Overlays](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Position & Z-index](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Recipes](https://docs.automaticcss.com/3.0/recipes)

- [Setup](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Shadow & Filters](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Spacing](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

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
- [Typography](https://docs.automaticcss.com/3.0/spacing/padding-classes#)

- [Workflow enhancements](https://docs.automaticcss.com/3.0/spacing/padding-classes#)


- [Home page](https://docs.automaticcss.com/)
- Spacing
- Padding Classes

Version: 3.x

On this page

# Padding Classes

Padding is space that is added to the inside of a box in the [box-model](https://www.w3schools.com/css/css_boxmodel.asp#:~:text=In%20CSS%2C%20the%20term%20%22box,padding%2C%20and%20the%20actual%20content.) of web design. In ACSS, padding classes add symmetrical, responsive spacing to the inside of a container.

## Using Padding Classes [​](https://docs.automaticcss.com/3.0/spacing/padding-classes\#using-padding-classes "Direct link to Using Padding Classes")

Sometimes boxes need padding and sometimes they don’t. Since there’s no way to predict which boxes need padding and which don’t, padding is not applied to divs and containers by default.

It’s up to you to decide where you need padding and when padding is required, you can easily add it with ACSS padding classes (but [BEM is often a better approach](https://youtu.be/FIctDYzsVbc?si=4GIKQHK7DUZAs2qm)).

The convention for adding padding classes is `.padding--{size}`, following the standard t-shirt sizing system (xs – xxl). You can also change a box’s padding at any breakpoint using the syntax, `.padding--{breakpoint}-{size}`.

## Why isn’t padding directional? [​](https://docs.automaticcss.com/3.0/spacing/padding-classes\#why-isnt-padding-directional "Direct link to Why isn’t padding directional?")

Some utility frameworks provide very granular padding classes so you can apply padding only to one side of an element/container. ACSS avoids this because these situations almost always call for [custom classes](https://youtu.be/tha_ynmZRaA) as a best practice.

Being a strict framework, ACSS doesn’t encourage using utility classes in situations where custom classes are far more appropriate. You should use Automatic’s [spacing variables](https://docs.automaticcss.com/3.0/spacing/spacing-variables) in conjunction with custom classes in these situations instead.

## Can I create custom padding classes? [​](https://docs.automaticcss.com/3.0/spacing/padding-classes\#can-i-create-custom-padding-classes "Direct link to Can I create custom padding classes?")

Yes, you can quickly and easily create custom padding classes using the [fluid() function](https://docs.automaticcss.com/3.0/functions/fluid-function). Or you can simply [use a `calc()`](https://docs.automaticcss.com/3.0/functions/calc).

Notice: Padding classes used to have an abbreviated syntax of `.pad--`. This was deprecated in favor of the non-abbreviated version. The old syntax is still available to be activated/deactivated from the “Deprecated” options panel in ACSS, but we recommend you stop using it. It should only be activated on old/existing websites that were already using it.

Last updated on **Nov 17, 2025**

[Previous\\
\\
Box Shadow Classes](https://docs.automaticcss.com/3.0/shadow-filters/box-shadow-classes) [Next\\
\\
Contextual Spacing](https://docs.automaticcss.com/3.0/spacing/contextual-spacing)

- [Using Padding Classes](https://docs.automaticcss.com/3.0/spacing/padding-classes#using-padding-classes)
- [Why isn’t padding directional?](https://docs.automaticcss.com/3.0/spacing/padding-classes#why-isnt-padding-directional)
- [Can I create custom padding classes?](https://docs.automaticcss.com/3.0/spacing/padding-classes#can-i-create-custom-padding-classes)

Copyright © 2025 Digital Gravy. AutomaticCSS™ is a Trademark of Digital Gravy.